# Bài 5: Phân tích lỗi `UnsupportedClassVersionError` trên CI của notification-service

## 0. Tóm tắt sự cố

Sau khi push code lên `notification-service`, pipeline CI fail ở bước build với lỗi:

```
UnsupportedClassVersionError: class file has been compiled by a more recent version of the Java
Runtime (class file version 65.0), this version of the Java Runtime only recognizes class file
versions up to 61.0
```

**Kết luận ngắn:** mã nguồn được biên dịch cho **Java 21** (class file 65.0), nhưng JVM đang chạy trong
bước build của CI là **Java 17** (chỉ hiểu tới class file 61.0). Nguyên nhân gốc là **phiên bản Java
trên CI không đồng nhất với phiên bản Java mà dự án được phát triển và biên dịch** (`actions/setup-java`
đang cấu hình `java-version: '17'` trong khi dự án dùng Java 21).

Lỗi này đã được **tái hiện thật** trên GitHub Actions của repo này:

| Workflow | Mô tả | Kết quả |
|---|---|---|
| [`reproduce-error.yml`](.github/workflows/reproduce-error.yml) — [run #49258014403](https://github.com/sonle-dev/notification-service-ci/actions/runs/49258014403) | Compile bằng JDK 21, rồi chạy JAR bằng Java 17 | ❌ đúng nguyên văn lỗi `class file version 65.0 ... up to 61.0` |
| [`ci.yml`](.github/workflows/ci.yml) — [run #49257998561](https://github.com/sonle-dev/notification-service-ci/actions/runs/49257998561) | Cấu hình đã sửa: CI dùng Java 21 từ file `.java-version` | ✅ build, test, chạy JAR thành công trên Java 21 |

Log trích từ lần tái hiện:

```
# Job compile-with-java-21
Class file major version:
  major version: 65

# Job run-with-java-17
openjdk version "17.0.21.1" 2026-11-17
Exception in thread "main" java.lang.UnsupportedClassVersionError:
  com/quickbite/notification/NotificationServiceApplication has been compiled by a more recent
  version of the Java Runtime (class file version 65.0), this version of the Java Runtime only
  recognizes class file versions up to 61.0
```

---

## 1. Phân tích nguyên nhân

### 1.1. Lỗi xảy ra trong bối cảnh nào của pipeline CI?

`UnsupportedClassVersionError` là lỗi **lúc chạy (runtime)**, không phải lỗi biên dịch. Nó được JVM
ném ra khi **nạp (load) một file `.class`** có phiên bản định dạng mới hơn mức JVM đó hỗ trợ.

Trong một pipeline CI, nó xuất hiện khi có **hai "phía" dùng hai phiên bản Java khác nhau**:

| Phía tạo ra bytecode (compile-time) | Phía chạy bytecode (runtime) |
|---|---|
| Developer build local bằng JDK 21, hoặc `javac --release 21`, hoặc Gradle toolchain 21 | JVM do `actions/setup-java` cài trên runner (`java-version: '17'`) |
| Thư viện / Gradle plugin / artifact được build sẵn cho Java 21 | Gradle daemon, test runner, `java -jar` trên CI chạy bằng Java 17 |

Các tình huống cụ thể trong CI:

- **Chạy `java -jar` / smoke test** một JAR build bằng JDK 21 trên runner chỉ có Java 17
  (đúng kịch bản tái hiện ở trên).
- **Bước build Gradle**: Gradle chạy bằng JVM của `JAVA_HOME` (Java 17). Khi Gradle phải nạp các lớp
  đã được biên dịch cho Java 21 — ví dụ một plugin/dependency yêu cầu Java 21, hoặc các class đã có
  sẵn trong thư mục `build/` / cache được tạo ra bởi JDK 21 — JVM 17 sẽ từ chối nạp và báo lỗi này.
- **Bước test**: test được compile với target 21 nhưng worker chạy test là JVM 17.
- **Job tách rời**: job A build bằng JDK 21 và upload artifact, job B download về và chạy bằng Java 17.

### 1.2. Vai trò của "class file version" (65.0, 61.0, ...)

Mỗi file `.class` có trong header một cặp số **major.minor version** cho biết nó được biên dịch theo
định dạng của phiên bản Java nào. JVM chỉ chạy được các class có **major version ≤ major version
lớn nhất mà nó hỗ trợ**. Vì vậy hai con số trong thông báo lỗi chính là chìa khoá chẩn đoán:

- `class file version 65.0` → **phiên bản Java đã dùng để biên dịch** class đó.
- `only recognizes class file versions up to 61.0` → **phiên bản Java đang chạy** (runtime).

Bảng ánh xạ (trích Java Virtual Machine Specification, *Table 4.1-A*):

| Java SE | Class file major version |
|---|---|
| 8 | 52 |
| 11 (LTS) | 55 |
| 17 (LTS) | **61** |
| 21 (LTS) | **65** |
| 25 (LTS) | 69 |

Từ Java 5 trở đi có quy luật: **major version = phiên bản Java + 44** (65 − 44 = 21; 61 − 44 = 17).

Áp vào sự cố: `65.0` ⇒ biên dịch bằng **Java 21**; `61.0` ⇒ đang chạy bằng **Java 17**.
Chỉ đọc log là đủ biết chính xác hai phiên bản đang lệch nhau, không cần đoán.

**Nguồn tra cứu chính thức:**
- JVM Specification, chương 4 *The class File Format*, mục 4.1 (bảng 4.1-A):
  <https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-4.html#jvms-4.1>
- Có thể tự kiểm chứng trên một class bất kỳ:
  `javap -v MyClass.class | grep "major version"` (workflow tái hiện đã in ra `major version: 65`).

### 1.3. Vì sao lỗi không xuất hiện trên máy developer nhưng lại xuất hiện trên GitHub Actions?

Khác biệt cốt lõi: **môi trường Java của hai nơi được xác định bởi hai nguồn khác nhau.**

| | Máy developer | GitHub Actions runner |
|---|---|---|
| JDK được chọn bởi | JDK cài trên máy / `JAVA_HOME` / IDE (IntelliJ Project SDK) | Bước `actions/setup-java` trong `ci.yml` (hoặc JDK mặc định của image runner nếu không setup) |
| Phiên bản thực tế | **Java 21** | **Java 17** (`java-version: '17'`) |
| Compile & run | Cùng một JDK 21 ⇒ class 65 chạy trên JVM 21 ⇒ **không lỗi** | Class 65 (từ dự án/thư viện Java 21) chạy trên JVM 17 ⇒ **lỗi** |

Trên máy developer, cùng một JDK 21 vừa biên dịch vừa chạy nên compile-time và runtime luôn khớp.
Trên CI, runner là một máy ảo **sạch**, phiên bản Java **chỉ** do file YAML quyết định. Khi file YAML
bị viết cứng `17` (copy từ service khác, hoặc chưa cập nhật khi dự án nâng lên Java 21) thì runtime
trên CI tụt xuống 17, trong khi mã nguồn/thư viện yêu cầu 21 ⇒ lệch phiên bản.

Nói cách khác: **"chạy được trên máy em" không chứng minh được gì về CI**, vì hai môi trường không
dùng chung một nguồn sự thật (single source of truth) về phiên bản Java.

---

## 2. Đề xuất giải pháp

### 2.1. Vị trí cần sửa trong `ci.yml`

Vị trí cần rà soát là **bước `actions/setup-java`** — cụ thể là tham số `java-version`, vì nó quyết
định JDK mà mọi bước phía sau (`./gradlew build`, `test`, `java -jar`) sử dụng.

**Trước (gây lỗi):**

```yaml
- name: Setup Java
  uses: actions/setup-java@v4
  with:
    java-version: '17'        # ❌ runtime 17 (chỉ hiểu tới class file 61)
    distribution: 'temurin'

- name: Build with Gradle
  run: ./gradlew build        # ❌ nạp class 65.0 (Java 21) -> UnsupportedClassVersionError
```

**Sau — cách 1 (sửa tối thiểu):** nâng JDK trên CI lên đúng phiên bản dự án dùng.

```yaml
- name: Setup Java 21
  uses: actions/setup-java@v4
  with:
    java-version: '21'        # ✅ runtime 21 hiểu được class file 65
    distribution: 'temurin'
```

**Sau — cách 2 (khuyến nghị, đang dùng trong repo này):** CI đọc phiên bản Java từ cùng một file
mà developer dùng local, không viết cứng con số trong YAML.

```yaml
# .java-version (commit vào repo, nội dung: 21)

- name: Setup Java (from .java-version)
  uses: actions/setup-java@v4
  with:
    java-version-file: '.java-version'   # ✅ cùng nguồn sự thật với máy dev
    distribution: 'temurin'
    cache: 'gradle'

- name: Build and test
  run: |
    chmod +x ./gradlew
    ./gradlew build

- name: Smoke test - run the JAR on the same JDK
  run: java -jar build/libs/notification-service-0.0.1-SNAPSHOT.jar
```

**Vì sao thay đổi này khắc phục được lỗi:** sau khi sửa, JDK trên CI là 21 ⇒ JVM hỗ trợ class file
tới 65 ⇒ các class do Java 21 sinh ra được nạp bình thường. Compile-time và runtime trên CI giờ trùng
nhau và trùng với máy developer. Kết quả thực tế: [run #49257998561](https://github.com/sonle-dev/notification-service-ci/actions/runs/49257998561)
build + test + chạy JAR thành công, log in ra `notification-service started on Java 21.0.13.1`.

> Lưu ý: hướng ngược lại (hạ mã nguồn xuống Java 17 bằng `--release 17`) chỉ hợp lý nếu môi trường
> production bắt buộc phải là Java 17. Với thông tin hiện tại (dự án được phát triển bằng Java 21),
> sửa CI lên 21 là đúng hướng.

### 2.2. Nguyên tắc chung để tránh tái diễn

1. **Một nguồn sự thật duy nhất cho phiên bản Java.** Khai báo phiên bản ở một chỗ trong repo và để
   mọi môi trường đọc từ đó:
   - `.java-version` → dùng cho `actions/setup-java` (`java-version-file`), SDKMAN/jEnv/IDE local.
   - Gradle toolchain trong `build.gradle` để Gradle luôn biên dịch đúng phiên bản bất kể `JAVA_HOME`:
     ```groovy
     java {
         toolchain {
             languageVersion = JavaLanguageVersion.of(21)
         }
     }
     ```
2. **Không viết cứng phiên bản Java rải rác** trong nhiều workflow/Dockerfile. Nếu buộc phải viết,
   khi nâng cấp Java phải rà soát đồng thời: `build.gradle`, `.java-version`, mọi `ci.yml`,
   `Dockerfile` (base image runtime, ví dụ `eclipse-temurin:21-jre`) và môi trường deploy.
3. **Runtime ≥ compile target ở mọi khâu.** JDK dùng để chạy (CI, Docker image, server production)
   phải có phiên bản **lớn hơn hoặc bằng** phiên bản dùng để biên dịch.
4. **Cố định cả distribution** (`temurin`) để local, CI và Docker dùng cùng một bản phân phối.
5. **Thêm bước kiểm tra/smoke test trên CI**: in `java -version` và chạy thử JAR ngay trong pipeline,
   để phát hiện lệch phiên bản trước khi artifact đi tới môi trường khác.
6. **Đọc hai con số trong log trước khi sửa**: `class file version X` (compile) và `up to Y`
   (runtime), trừ 44 là ra ngay phiên bản Java hai phía — đó là cách chẩn đoán dựa trên bằng chứng
   thay vì đoán mò.

---

## 3. Cấu trúc repo

```
.java-version                          # nguồn sự thật: 21
build.gradle                           # Gradle toolchain Java 21
.github/workflows/ci.yml               # pipeline đã sửa (Java 21 từ .java-version)
.github/workflows/reproduce-error.yml  # tái hiện lỗi (compile 21 -> run 17), chỉ chạy thủ công
src/...                                # notification-service (Spring Boot)
ANALYSIS.md                            # bài phân tích này
```
