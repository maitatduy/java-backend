# 5. Thực hành

## Mục lục

1. [Cấu trúc thư mục gợi ý](#51-cấu-trúc-thư-mục-gợi-ý)
2. [Nội dung từng dự án](#52-nội-dung-từng-dự-án)
3. [Lỗi thường gặp](#53-lỗi-thường-gặp)
4. [Thử nhanh với dòng lệnh](#54-thử-nhanh-với-dòng-lệnh)
5. [Bài tập](#55-bài-tập)
6. [Tự kiểm tra](#56-tự-kiểm-tra)

---

## 5.1 Cấu trúc thư mục gợi ý

Mỗi phần của module Gradle thực hành bằng các **build Gradle nhỏ độc lập**, mỗi build có `settings.gradle.kts` và wrapper riêng. Đặt trong thư mục `practice`, chia hai nhóm:

- `theory` chứa build gõ lại lý thuyết.
- `exercises` chứa lời giải bài tập ở mục 5.5, mỗi bài một build.

```text
03-gradle/practice/
└── 00-introduction/
    ├── theory/
    │   ├── hello-init/              sinh bằng gradle init
    │   │   ├── settings.gradle.kts
    │   │   ├── gradlew, gradle/
    │   │   └── app/
    │   ├── hello-minimal/           tự viết tay, chỉ một project
    │   │   ├── settings.gradle.kts
    │   │   ├── build.gradle.kts
    │   │   └── src/main/java/com/backend/App.java
    │   └── build-phases/            println ở cấu hình và doLast
    └── exercises/
        ├── ex01-install-check/
        ├── ex02-init-variants/
        ├── ex03-minimal-build/
        ├── ex04-read-build-log/
        ├── ex05-up-to-date/
        ├── ex06-wrapper-upgrade/
        ├── ex07-daemon/
        ├── ex08-build-phases/
        ├── ex09-distribution/
        └── ex10-find-bug/
```

---

## 5.2 Nội dung từng dự án

| Dự án | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `hello-init` | Ghi chú 3 | Đọc hiểu từng file do `gradle init` sinh ra |
| `hello-minimal` | Ghi chú 3 | Build tối thiểu tự viết, không dùng `init` |
| `build-phases` | Ghi chú 4 | Thứ tự in của giai đoạn cấu hình và thực thi |

Build tối thiểu, chỉ một project ở thư mục gốc:

```kotlin
// settings.gradle.kts
rootProject.name = "hello-minimal"
```

```kotlin
// build.gradle.kts
plugins {
    application
}

repositories {
    mavenCentral()
}

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(17)
    }
}

application {
    mainClass = "com.backend.App"
}
```

---

## 5.3 Lỗi thường gặp

| Thông báo | Nguyên nhân | Cách sửa |
|---|---|---|
| `'gradle' is not recognized`, `command not found` | Chưa thêm `bin` vào `PATH` | Sửa `PATH`, mở terminal mới, hoặc dùng `gradlew` |
| `./gradlew: Permission denied` | Mất quyền chạy trên Linux, macOS | `chmod +x gradlew` |
| `JAVA_HOME is set to an invalid directory` | `JAVA_HOME` sai | Trỏ đúng thư mục JDK |
| `Task 'biuld' not found ... Some candidates are: 'build'` | Gõ sai tên task | Sửa theo gợi ý |
| `Task 'c' is ambiguous` | Viết tắt trùng nhiều task | Viết dài hơn |
| `Directory ... does not contain a Gradle build` | Chạy ở thư mục không có cả `settings.gradle.kts` lẫn `build.gradle.kts` | `cd` đúng thư mục hoặc `-p` |
| Lần đầu build rất lâu | Tải Gradle, thư viện, khởi động daemon | Bình thường, lần sau nhanh |
| Build chậm dù không đổi gì | Việc nặng đặt ở giai đoạn cấu hình | Chuyển vào `doLast` |
| Lỗi lạ sau khi đổi JDK | Daemon cũ còn chạy | `./gradlew --stop` |
| `Could not resolve ...` khi build lần đầu | Thiếu `repositories` hoặc mất mạng | Thêm `mavenCentral()`, kiểm tra mạng |

---

## 5.4 Thử nhanh với dòng lệnh

```text
gradle --version
gradle init --type java-application --dsl kotlin
./gradlew tasks
./gradlew build --console=plain
./gradlew build --console=plain          lần hai, quan sát UP-TO-DATE
./gradlew run
./gradlew build -x test
./gradlew build --dry-run
./gradlew cJ
./gradlew --status
./gradlew --stop
./gradlew wrapper --gradle-version 9.9.4
```

---

## 5.5 Bài tập

1. **Kiểm tra cài đặt**: cài Gradle, chạy `gradle --version`. Ghi lại phiên bản Gradle, Kotlin, `Launcher JVM`, `Daemon JVM` và giải thích từng dòng.

2. **Các kiểu init**: tạo ba dự án bằng `gradle init` với `--type` là `java-application`, `java-library`, `basic`. So sánh file sinh ra và danh sách `gradle tasks` của mỗi dự án.

3. **Build tối thiểu**: không dùng `init`, tự viết `settings.gradle.kts` và `build.gradle.kts` như mục 5.2 cho class `App` in ra tên hệ điều hành. Chạy bằng `gradle run`.

4. **Đọc log build**: chạy `gradle build --console=plain` trên dự án ở bài 1. Vẽ đồ thị task từ log, đánh dấu task `NO-SOURCE` và giải thích vì sao.

5. **UP-TO-DATE**: chạy `build` hai lần, rồi sửa một dòng trong `App.java` và chạy lại. Ghi lại task nào chạy lại, task nào vẫn `UP-TO-DATE`. Làm lại khi chỉ sửa file test.

6. **Wrapper**: tạo wrapper cho bản Gradle cũ hơn một phiên bản, chạy `./gradlew --version`, rồi nâng cấp lên bản mới nhất. Xem lại thư mục `~/.gradle/wrapper/dists`.

7. **Daemon**: đo thời gian `./gradlew help` lần đầu sau `--stop`, lần hai, và với `--no-daemon`. Giải thích chênh lệch.

8. **Ba giai đoạn**: thêm `println` vào `settings.gradle.kts`, ngoài khối task và trong `doLast` của một task mới. Chạy `gradle tasks`, `gradle help`, gọi task mới. Lập bảng dòng nào in ra ở lệnh nào.

9. **Gói phân phối**: với dự án ứng dụng, chạy `gradle distZip`, giải nén `build/distributions/app.zip` và chạy `bin/app` mà không cần Gradle.

10. **Tìm bug**: build sau có năm vấn đề, hãy tìm và sửa:

```kotlin
// settings.gradle.kts
rootProject.name = "shop"
include("api")
```

```kotlin
// app/build.gradle.kts
plugins {
    application
}

dependencies {
    implementation("com.google.guava:guava:33.7.2-jre")
}

val content = java.net.URI("https://example.com/config.txt").toURL().readText()

application {
    mainClass = "App"
}
```

Biết rằng mã nguồn nằm ở `app/src/main/java/com/backend/App.java`, thư mục dự án không có `gradlew` và nhóm phát triển dùng ba phiên bản Gradle khác nhau.

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Gradle là gì, task là gì, Kotlin DSL, so sánh với Maven.
- Cài đặt, `JAVA_HOME`, `PATH`, `gradle --version`, thư mục `~/.gradle`.
- `gradle init`, vai trò của `settings.gradle.kts`, `build.gradle.kts`, `libs.versions.toml`.
- Đọc log build, các trạng thái `UP-TO-DATE`, `NO-SOURCE`, `FROM-CACHE`, `SKIPPED`.
- Wrapper, daemon, ba giai đoạn build, cấu hình lười của task.
