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

```text
03-gradle/practice/
├── 00-introduction/
├── 01-build-scripts/
├── 02-tasks/
├── 03-dependencies/
└── 04-java-and-testing/
    ├── theory/
    │   ├── calc-app/                application, toolchain, source set phụ
    │   │   ├── settings.gradle.kts
    │   │   ├── build.gradle.kts
    │   │   └── src/
    │   │       ├── main/java/demo/
    │   │       ├── test/java/demo/
    │   │       └── integrationTest/java/demo/
    │   └── boot-app/                plugin Spring Boot, bootJar, bootRun
    └── exercises/
        ├── ex01-three-plugins/
        ├── ex02-generated-sources/
        ├── ex03-toolchain/
        ├── ex04-test-logging/
        ├── ex05-test-filters/
        ├── ex06-integration-suite/
        ├── ex07-manifest/
        ├── ex08-distribution/
        ├── ex09-spring-boot/
        └── ex10-find-bug/
```

---

## 5.2 Nội dung từng dự án

| Dự án | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `calc-app` | Ghi chú 1, 2, 3 | Test pass, fail, skip, tag, test tích hợp, gói phân phối |
| `boot-app` | Ghi chú 4 | `bootJar` có `BOOT-INF`, không còn `-plain.jar`, `bootRun` với profile |

Build của `calc-app`, đã chạy thử:

```kotlin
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
    mainClass = "demo.App"
}

dependencies {
    testImplementation(platform("org.junit:junit-bom:6.0.1"))
    testImplementation("org.junit.jupiter:junit-jupiter")
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
}

tasks.test {
    useJUnitPlatform {
        excludeTags("slow")
    }
    testLogging {
        events("passed", "skipped", "failed")
        exceptionFormat = org.gradle.api.tasks.testing.logging.TestExceptionFormat.FULL
    }
}

testing {
    suites {
        register<JvmTestSuite>("integrationTest") {
            useJUnitJupiter("6.0.1")
            dependencies { implementation(project()) }
            targets { all { testTask.configure { shouldRunAfter(tasks.test) } } }
        }
    }
}

tasks.named("check") {
    dependsOn(testing.suites.named("integrationTest"))
}
```

---

## 5.3 Lỗi thường gặp

| Thông báo | Nguyên nhân | Cách sửa |
|---|---|---|
| `the test task did not discover any tests to execute` | Thiếu `useJUnitPlatform()` | Thêm vào `tasks.test` |
| `No tests found for given includes` | Mẫu `--tests` sai tên | Ghi đủ package, kiểm tra tên method |
| Chỉ thấy `AssertionFailedError at CalcTest.java:6` | Định dạng lỗi rút gọn | `exceptionFormat = FULL` hoặc mở báo cáo HTML |
| `Cannot find a Java installation on your machine matching: {languageVersion=21...}` | Không có JDK đúng, chưa bật tự tải | Cài JDK hoặc thêm plugin Foojay vào settings |
| `no main manifest attribute, in ...jar` | Jar thường thiếu `Main-Class` | Thêm manifest, hoặc dùng `bootJar`, `installDist` |
| `NoClassDefFoundError` khi `java -jar` | Jar thường không chứa thư viện | Dùng gói phân phối hoặc `bootJar` |
| Có cả `-plain.jar` và jar Spring Boot | Task `jar` vẫn bật | `tasks.jar { enabled = false }` rồi `clean` |
| Test tích hợp không chạy khi `gradle build` | Chưa nối vào `check` | `tasks.named("check") { dependsOn(...) }` |
| Ký tự tiếng Việt trong mã nguồn bị lỗi | Mã hóa mặc định của hệ điều hành | `options.encoding = "UTF-8"` |
| Test lỗi chạy lại mọi lần dù không sửa gì | Hành vi đúng: test lỗi không bao giờ `UP-TO-DATE` | Sửa test |

---

## 5.4 Thử nhanh với dòng lệnh

```text
gradle javaToolchains
gradle run --args="a b"
gradle test --tests 'demo.CalcTest'
gradle test --tests 'demo.CalcTest.add'
gradle test --rerun
gradle integrationTest
gradle installDist
gradle distZip
gradle bootJar
gradle bootRun --args='--spring.profiles.active=dev'
```

---

## 5.5 Bài tập

1. **Ba plugin**: tạo ba build tối thiểu dùng `java`, `java-library`, `application`. So sánh `gradle tasks --all` và danh sách configuration trong `gradle dependencies` của mỗi build.

2. **Mã nguồn sinh tự động**: viết task sinh file `src/generated/java/demo/BuildInfo.java` chứa phiên bản project. Nối thư mục vào source set `main` bằng output của task, chứng minh `compileJava` tự chạy task sinh mã.

3. **Toolchain**: chạy chương trình in `java.version` với `JAVA_HOME` là JDK 17 và toolchain 17. Đổi toolchain sang một phiên bản không có trên máy, đọc lỗi. Nếu được phép tải, thêm plugin Foojay và xem `gradle javaToolchains`.

4. **Log test**: viết lớp `Calc` có bốn test: pass, fail, `@Disabled`, ném exception. Cấu hình `testLogging` sao cho thấy thông báo lỗi đầy đủ. Mở báo cáo HTML và chụp màn hình.

5. **Lọc test**: gắn `@Tag("slow")` cho hai test. Tạo task `fastTest` kiểu `Test` chỉ chạy test không có tag `slow`, và cấu hình `test` chạy mọi test. Dùng `--tests` chạy một method.

6. **Test tích hợp**: thêm JVM Test Suite `integrationTest` có thư viện riêng là AssertJ. Chứng minh thư viện này không có trong `testCompileClasspath` và `gradle build` chạy cả hai loại test theo đúng thứ tự.

7. **Manifest**: đặt `Main-Class`, `Implementation-Title`, `Implementation-Version` lấy từ `project.version`. Đọc lại phiên bản lúc chạy bằng `App.class.getPackage().getImplementationVersion()`.

8. **Gói phân phối**: thêm Guava vào ứng dụng, chạy `installDist`, kiểm tra `build/install/<tên>/lib` có Guava, và chạy `bin/<tên>` với tham số.

9. **Spring Boot**: tạo dự án bằng Spring Initializr chọn Gradle Kotlin và starter Web. Tắt `-plain.jar`, đổi tên `bootJar` thành `app.jar`, chạy `bootRun` với cổng 8081 và profile `dev`.

10. **Tìm bug**: build sau có năm vấn đề, hãy tìm và sửa:

```kotlin
plugins {
    java
    id("org.springframework.boot") version "3.5.0"
}

java {
    toolchain { languageVersion = JavaLanguageVersion.of(17) }
}

dependencies {
    implementation("org.springframework.boot:spring-boot-starter-web")
    testImplementation("org.springframework.boot:spring-boot-starter-test")
}

tasks.jar {
    manifest { attributes("Main-Class" to "com.backend.App") }
}
```

Biết rằng build báo không tìm thấy phiên bản cho các starter, test không được phát hiện, thiếu thư viện launcher của JUnit, không tải được thư viện nào, và người dùng định chạy `java -jar` với file `-plain.jar`.

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Plugin `java`, `java-library`, `application`, các task và source set.
- Toolchain, hai JDK trong một lần build, tự tải JDK.
- Cấu hình JUnit, log test, báo cáo, `--tests`, tag, test tích hợp.
- Jar, manifest, sources jar, gói phân phối.
- Plugin Spring Boot, `bootJar`, plain jar, `bootRun`.
