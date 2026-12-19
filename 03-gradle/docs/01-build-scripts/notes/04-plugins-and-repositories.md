# 4. Plugin và repository

## Mục lục

1. [Plugin làm gì](#41-plugin-làm-gì)
2. [Plugin core và plugin cộng đồng](#42-plugin-core-và-plugin-cộng-đồng)
3. [Gradle tìm plugin ở đâu](#43-gradle-tìm-plugin-ở-đâu)
4. [pluginManagement](#44-pluginmanagement)
5. [Khai báo repository](#45-khai-báo-repository)
6. [mavenLocal](#46-mavenlocal)
7. [Câu hỏi ôn tập](#47-câu-hỏi-ôn-tập)

---

## 4.1 Plugin làm gì

Gradle không có sẵn khái niệm Java. Mọi thứ đến từ **plugin**. Khi áp dụng, plugin có thể:

- Thêm **task**: `java` thêm `compileJava`, `test`, `jar`.
- Thêm **configuration** phụ thuộc: `implementation`, `testImplementation`.
- Thêm **extension** để cấu hình: khối `java { }`, `application { }`.
- Đặt **quy ước**: mã nguồn ở `src/main/java`, kết quả ở `build/classes`.

Thử nghiệm: build script trống, `gradle tasks` chỉ có các task trợ giúp như `help`, `init`, `wrapper`. Thêm `plugins { java }` thì xuất hiện thêm `build`, `jar`, `test`, `javadoc`.

---

## 4.2 Plugin core và plugin cộng đồng

**Plugin core** đi kèm Gradle, không cần phiên bản:

```kotlin
plugins {
    java                    // cú pháp ngắn cho plugin core
    `java-library`          // tên có dấu gạch ngang phải đặt trong dấu backtick
    application
    `maven-publish`
}
```

| Plugin core | Dùng cho |
|---|---|
| `java` | Dự án Java cơ bản |
| `java-library` | Thư viện, thêm `api`, phần 03 |
| `application` | Ứng dụng có `main`, task `run`, gói phân phối |
| `java-platform` | Tạo BOM |
| `maven-publish` | Phát hành lên kho Maven |
| `jacoco` | Đo độ phủ test |

**Plugin cộng đồng** phải ghi `id` và `version`:

```kotlin
plugins {
    java
    id("org.springframework.boot") version "3.5.0"
    id("io.spring.dependency-management") version "1.1.7"
}
```

Thiếu `version`, kết quả thật:

```text
Plugin [id: 'org.springframework.boot'] was not found in any of the following sources:

- Gradle Core Plugins (plugin is not in 'org.gradle' namespace)
- Included Builds (No included builds contain this plugin)
```

Sai `version`:

```text
Plugin [id: 'org.springframework.boot', version: '9.9.9'] was not found in any of the following sources:
...
- Plugin Repositories (could not resolve plugin artifact 'org.springframework.boot:org.springframework.boot.gradle.plugin:9.9.9')
```

Tìm plugin cộng đồng ở `https://plugins.gradle.org`.

---

## 4.3 Gradle tìm plugin ở đâu

Theo thông báo lỗi trên, Gradle tìm plugin theo thứ tự:

1. **Gradle Core Plugins**: plugin đi kèm.
2. **Included Builds**: plugin tự viết trong build, phần 05.
3. **Plugin Repositories**: mặc định là Gradle Plugin Portal.

Plugin cũng là một thư viện Java. `id("org.springframework.boot") version "3.5.0"` được đổi thành tọa độ `org.springframework.boot:org.springframework.boot.gradle.plugin:3.5.0` để tải.

Xem plugin đã tải cho build script:

```text
gradle buildEnvironment
```

Kết quả thật, trích:

```text
\--- org.springframework.boot:spring-boot-gradle-plugin:3.5.0
```

---

## 4.4 pluginManagement

Đặt trong `settings.gradle.kts`, cấu hình **nơi tải** và **phiên bản** plugin cho cả build:

```kotlin
pluginManagement {
    repositories {
        gradlePluginPortal()
        maven("https://nexus.company.com/repository/gradle-plugins/")
    }
    plugins {
        id("org.springframework.boot") version "3.5.0"
    }
}
```

Sau đó các project khai báo plugin **không cần** ghi phiên bản:

```kotlin
plugins {
    id("org.springframework.boot")
}
```

Tương tự `pluginManagement` của Maven. Cách hiện đại hơn là đặt phiên bản plugin trong version catalog, phần 03.

---

## 4.5 Khai báo repository

```kotlin
repositories {
    mavenCentral()
    google()                                            // thư viện Android
    maven("https://repo.spring.io/milestone")           // kho tùy chọn
    maven {
        url = uri("https://nexus.company.com/repository/maven-releases/")
        credentials {
            username = providers.gradleProperty("nexusUser").get()
            password = providers.gradleProperty("nexusPassword").get()
        }
    }
}
```

Khác Maven:

- Maven **mặc định** có Maven Central qua Super POM. Gradle **không có** repository nào mặc định: quên `repositories` là mọi thư viện đều không tìm thấy. Kết quả thật:

```text
> Could not resolve all files for configuration ':compileClasspath'.
   > Cannot resolve external dependency com.google.guava:guava:33.7.2-jre because no repositories are defined.
```

- Gradle hỏi các kho **theo thứ tự khai báo**, dừng ở kho đầu tiên có thư viện.

Lọc nội dung, chỉ lấy thư viện công ty từ kho công ty, giúp nhanh hơn và an toàn hơn:

```kotlin
maven("https://nexus.company.com/repository/maven-releases/") {
    content {
        includeGroupByRegex("com\\.company\\..*")
    }
}
```

Với dự án nhiều project, khai báo repository **một lần** trong `settings.gradle.kts`, phần 05.

---

## 4.6 mavenLocal

`mavenLocal()` cho Gradle đọc `~/.m2/repository`, hữu ích khi cần dùng thư viện vừa `mvn install` ở máy mình.

Thử nghiệm với thư viện `demo.lib:a:1.0` chỉ có trong `~/.m2`, kết quả thật:

```text
Có mavenLocal():
\--- demo.lib:a:1.0
     \--- demo.lib:log:1.0

Không có mavenLocal():
\--- demo.lib:a:1.0 FAILED
```

Cảnh báo: chỉ dùng `mavenLocal()` khi phát triển, đặt **cuối** danh sách hoặc kèm lọc nội dung. Gradle khuyên tránh dùng thường xuyên vì `~/.m2` có thể chứa file tải dở hoặc bản tự build, khiến build trên máy bạn khác máy CI.

---

## 4.7 Câu hỏi ôn tập

1. Plugin thêm những gì vào project? Thử nghiệm nào chứng minh điều đó?
2. Plugin core và plugin cộng đồng khai báo khác nhau thế nào? Vì sao `java-library` phải đặt trong backtick?
3. Thiếu phiên bản plugin cộng đồng thì thông báo lỗi liệt kê những nguồn nào?
4. `id("org.springframework.boot") version "3.5.0"` được đổi thành tọa độ nào để tải?
5. `pluginManagement` dùng để làm gì? Đặt ở file nào?
6. Repository mặc định của Gradle khác Maven thế nào?
7. Lọc nội dung repository mang lại lợi ích gì?
8. `mavenLocal()` dùng khi nào? Vì sao không nên dùng thường xuyên?
