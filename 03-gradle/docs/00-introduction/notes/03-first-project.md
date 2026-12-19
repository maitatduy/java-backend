# 3. Dự án đầu tiên

## Mục lục

1. [Tạo dự án bằng gradle init](#31-tạo-dự-án-bằng-gradle-init)
2. [Cấu trúc thư mục](#32-cấu-trúc-thư-mục)
3. [settings.gradle.kts](#33-settingsgradlekts)
4. [build.gradle.kts](#34-buildgradlekts)
5. [Build và chạy](#35-build-và-chạy)
6. [Đọc log build](#36-đọc-log-build)
7. [Thư mục build](#37-thư-mục-build)
8. [Câu hỏi ôn tập](#38-câu-hỏi-ôn-tập)

---

## 3.1 Tạo dự án bằng gradle init

```text
gradle init --type java-application --dsl kotlin --test-framework junit-jupiter \
    --project-name hello --package com.backend --java-version 17 --no-split-project
```

| Tham số | Ý nghĩa |
|---|---|
| `--type` | `java-application`, `java-library`, `basic`, `pom` để chuyển từ Maven |
| `--dsl` | `kotlin` hoặc `groovy` |
| `--test-framework` | `junit-jupiter`, `junit`, `testng` |
| `--package` | Package gốc của mã nguồn |
| `--java-version` | Phiên bản Java cho toolchain |
| `--no-split-project` | Một project ứng dụng, không tách thư viện |

Chạy `gradle init` không tham số thì Gradle hỏi từng câu.

---

## 3.2 Cấu trúc thư mục

Kết quả thật:

```text
hello/
├── settings.gradle.kts            khai báo các project trong build
├── gradle.properties              cấu hình Gradle cho build này
├── gradle/
│   ├── libs.versions.toml         version catalog: phiên bản thư viện
│   └── wrapper/
│       ├── gradle-wrapper.jar
│       └── gradle-wrapper.properties
├── gradlew, gradlew.bat           wrapper
├── .gitignore, .gitattributes
└── app/
    ├── build.gradle.kts           cấu hình project app
    └── src/
        ├── main/java/com/backend/App.java
        └── test/java/com/backend/AppTest.java
```

`gradle init` tạo một **build** gồm project gốc và một **subproject** tên `app`. Mã nguồn nằm trong `app/src`, theo cấu trúc giống Maven.

Thuật ngữ:

| Thuật ngữ | Nghĩa |
|---|---|
| **Build** | Toàn bộ những gì chạy trong một lần gõ lệnh, xác định bởi `settings.gradle.kts` |
| **Project** | Một đơn vị trong build, có `build.gradle.kts` riêng, tương đương module Maven |
| **Root project** | Project ở thư mục gốc |

---

## 3.3 settings.gradle.kts

```kotlin
plugins {
    // tự tải JDK khi máy chưa có phiên bản toolchain yêu cầu
    id("org.gradle.toolchains.foojay-resolver-convention") version "1.0.0"
}

rootProject.name = "hello"
include("app")
```

- `rootProject.name`: tên build. Không đặt thì lấy tên thư mục.
- `include("app")`: thêm thư mục `app` làm subproject.

Gradle tìm `settings.gradle.kts` **đầu tiên** để biết build gồm những project nào. Đây là điểm khác Maven: Maven đọc `pom.xml`, Gradle đọc settings trước.

---

## 3.4 build.gradle.kts

File `app/build.gradle.kts` sinh ra, đã bỏ chú thích:

```kotlin
plugins {
    application
}

repositories {
    mavenCentral()
}

dependencies {
    testImplementation(libs.junit.jupiter)
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
    implementation(libs.guava)
}

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(17)
    }
}

application {
    mainClass = "com.backend.App"
}

tasks.named<Test>("test") {
    useJUnitPlatform()
}
```

| Khối | Ý nghĩa | Tương đương Maven |
|---|---|---|
| `plugins` | Plugin `application` thêm task biên dịch, test, đóng gói, `run` | `packaging`, các plugin mặc định |
| `repositories` | Tải thư viện từ Maven Central | Super POM |
| `dependencies` | Thư viện, `implementation` cho code chính, `testImplementation` cho test | `dependencies` với scope |
| `java.toolchain` | Biên dịch bằng JDK 17 | `maven.compiler.release` |
| `application` | Class `main` cho task `run` | `exec-maven-plugin` |
| `tasks.named<Test>` | Dùng JUnit Platform để chạy test | surefire |

`libs.guava` lấy tọa độ từ `gradle/libs.versions.toml`:

```toml
[versions]
guava = "33.7.2-jre"
junit-jupiter = "6.0.1"

[libraries]
guava = { module = "com.google.guava:guava", version.ref = "guava" }
junit-jupiter = { module = "org.junit.jupiter:junit-jupiter", version.ref = "junit-jupiter" }
```

Version catalog học kỹ ở phần 03.

---

## 3.5 Build và chạy

```text
gradle build        biên dịch, test, đóng gói
gradle run          chạy class main
gradle test         chỉ chạy test
gradle clean        xóa thư mục build
gradle tasks        liệt kê task
```

Kết quả thật của `gradle run`:

```text
> Task :app:run
Hello World!

BUILD SUCCESSFUL in 3s
2 actionable tasks: 1 executed, 1 up-to-date
```

Tên task đầy đủ có dạng `:app:run`: dấu `:` phân cách project. Gõ `gradle run` ở thư mục gốc thì Gradle chạy task `run` của **mọi** project có task đó, ở đây chỉ có `app`.

---

## 3.6 Đọc log build

Kết quả thật của lần `gradle build` đầu tiên:

```text
> Task :app:processResources NO-SOURCE
> Task :app:processTestResources NO-SOURCE
> Task :app:compileJava
> Task :app:classes
> Task :app:jar
> Task :app:startScripts
> Task :app:distTar
> Task :app:compileTestJava
> Task :app:testClasses
> Task :app:distZip
> Task :app:assemble
> Task :app:test
> Task :app:check
> Task :app:build

BUILD SUCCESSFUL in 5m 25s
7 actionable tasks: 7 executed
```

Chạy lại ngay lần thứ hai:

```text
> Task :app:compileJava UP-TO-DATE
...
> Task :app:build UP-TO-DATE

BUILD SUCCESSFUL in 3s
7 actionable tasks: 7 up-to-date
```

Trạng thái sau tên task:

| Trạng thái | Nghĩa |
|---|---|
| Không ghi gì | Task đã chạy thật |
| `UP-TO-DATE` | Đầu vào, đầu ra không đổi, bỏ qua |
| `NO-SOURCE` | Không có file đầu vào, ví dụ chưa có `src/main/resources` |
| `FROM-CACHE` | Lấy kết quả từ build cache |
| `SKIPPED` | Bị bỏ qua do điều kiện `onlyIf`, `enabled = false`, hoặc đang chạy `--dry-run` |

Lần đầu chậm vì tải Gradle, khởi động daemon, tải thư viện. Từ lần thứ hai chỉ còn vài giây.

`--console=plain` cho log dạng văn bản thường như trên, hợp với CI và khi cần chép log.

---

## 3.7 Thư mục build

Kết quả thật sau `gradle build`:

```text
app/build/
├── classes/java/main/          .class của code chính
├── classes/java/test/          .class của test
├── libs/app.jar                jar của project
├── distributions/
│   ├── app.zip                 gói phân phối: jar, thư viện, script khởi động
│   └── app.tar
├── scripts/app, app.bat        script khởi động
├── reports/tests/test/index.html    báo cáo test dạng HTML
└── test-results/test/          kết quả test dạng XML
```

So với Maven: `build` thay `target`, `build/libs` thay `target/*.jar`, `build/reports/tests` thay `target/surefire-reports`.

Plugin `application` tạo thêm `distributions/app.zip`: giải nén ra là chạy được bằng `bin/app`, đã gồm mọi thư viện trong `lib/`.

---

## 3.8 Câu hỏi ôn tập

1. Tạo dự án ứng dụng Java bằng `gradle init` với những tham số nào?
2. Build, project, root project, subproject khác nhau thế nào?
3. `settings.gradle.kts` chứa gì? Vì sao Gradle đọc nó trước?
4. Giải thích từng khối trong `build.gradle.kts` sinh ra và khối tương đương ở Maven.
5. Tên task `:app:run` nghĩa là gì?
6. Các trạng thái `UP-TO-DATE`, `NO-SOURCE`, `FROM-CACHE` nghĩa là gì?
7. Thư mục `build` chứa những gì? So sánh với `target` của Maven.
