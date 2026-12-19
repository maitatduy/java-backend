# 4. Đóng gói và Spring Boot

## Mục lục

1. [Task jar](#41-task-jar)
2. [Manifest](#42-manifest)
3. [Sources jar và javadoc jar](#43-sources-jar-và-javadoc-jar)
4. [Plugin Spring Boot](#44-plugin-spring-boot)
5. [bootJar](#45-bootjar)
6. [Plain jar](#46-plain-jar)
7. [bootRun và các task khác](#47-bootrun-và-các-task-khác)
8. [Câu hỏi ôn tập](#48-câu-hỏi-ôn-tập)

---

## 4.1 Task jar

Task `jar` gói `build/classes/java/main` và `build/resources/main` thành `build/libs/<tên>-<version>.jar`.

```kotlin
tasks.jar {
    archiveBaseName = "shop"
    archiveVersion = "1.0.0"
    archiveClassifier = ""
}
```

Jar thường **không** chứa thư viện phụ thuộc. Chạy `java -jar` cần cách khác: gói phân phối của plugin `application`, fat jar của Spring Boot, hoặc plugin Shadow của cộng đồng.

---

## 4.2 Manifest

```kotlin
tasks.jar {
    manifest {
        attributes(
            "Main-Class" to "demo.App",
            "Implementation-Version" to "1.0.0",
        )
    }
}
```

Kết quả thật, `META-INF/MANIFEST.MF`:

```text
Manifest-Version: 1.0
Main-Class: demo.App
Implementation-Version: 1.0.0
```

Với `Main-Class`, chạy được `java -jar build/libs/j1.jar`, kết quả thật `java 17.0.20.1`. Chỉ chạy được vì dự án không có thư viện nào.

---

## 4.3 Sources jar và javadoc jar

```kotlin
java {
    withSourcesJar()
    withJavadocJar()
}
```

Kết quả thật, `build/libs`:

```text
j1-javadoc.jar
j1-sources.jar
j1.jar
```

Cần khi phát hành thư viện để IDE của người dùng hiện mã nguồn và tài liệu, Maven Central bắt buộc cả hai, phần 07.

Task `javadoc` in cảnh báo với class thiếu chú thích, ví dụ thật `warning: no comment`. Cảnh báo không làm build lỗi.

---

## 4.4 Plugin Spring Boot

Build script do Spring Initializr sinh, chọn Gradle Kotlin:

```kotlin
plugins {
    java
    id("org.springframework.boot") version "3.5.0"
    id("io.spring.dependency-management") version "1.1.7"
}

group = "com.backend"
version = "0.0.1-SNAPSHOT"

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(17)
    }
}

repositories {
    mavenCentral()
}

dependencies {
    implementation("org.springframework.boot:spring-boot-starter")
    testImplementation("org.springframework.boot:spring-boot-starter-test")
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
}

tasks.withType<Test> {
    useJUnitPlatform()
}
```

| Plugin | Việc |
|---|---|
| `org.springframework.boot` | Thêm `bootJar`, `bootRun`, `bootBuildImage`, tìm class `main` |
| `io.spring.dependency-management` | Đọc BOM `spring-boot-dependencies`, cho phép không ghi phiên bản starter |

Phiên bản lấy từ BOM. Kết quả thật với `dependencyInsight`:

```text
org.springframework:spring-core:6.2.7 (selected by rule)
```

`selected by rule` nghĩa là phiên bản do plugin dependency-management đặt, hành vi giống `dependencyManagement` của Maven: BOM thắng, kể cả khi thấp hơn bản bắc cầu.

---

## 4.5 bootJar

Kết quả thật của `gradle build`, trích:

```text
> Task :resolveMainClassName
> Task :bootJar
> Task :jar
> Task :assemble
```

Hai file trong `build/libs`, kết quả thật:

```text
11063247  sb-0.0.1-SNAPSHOT.jar          bootJar, chứa mọi thư viện
     927  sb-0.0.1-SNAPSHOT-plain.jar    jar thường
```

Cấu trúc `bootJar`:

```text
BOOT-INF/classes/                      class của dự án
BOOT-INF/lib/                          jar thư viện
org/springframework/boot/loader/...    trình nạp của Spring Boot
META-INF/MANIFEST.MF
```

Manifest, kết quả thật:

```text
Main-Class: org.springframework.boot.loader.launch.JarLauncher
Start-Class: demo.App
```

`java -jar build/libs/sb-0.0.1-SNAPSHOT.jar` khởi động ứng dụng, kết quả thật có dòng `Started App in 2.677 seconds`.

So với Maven: `bootJar` là task riêng, không ghi đè jar thường như `spring-boot:repackage`.

---

## 4.6 Plain jar

File `-plain.jar` là jar thường không chạy được độc lập. Phần lớn dự án không cần, tắt bằng:

```kotlin
tasks.jar {
    enabled = false
}
```

Kết quả thật sau `gradle clean build`: chỉ còn `sb-0.0.1-SNAPSHOT.jar`, và `gradle jar` in `> Task :jar SKIPPED`.

Nhớ chạy `clean`: không có `clean`, file `-plain.jar` cũ vẫn nằm trong `build/libs`.

---

## 4.7 bootRun và các task khác

```text
gradle tasks
bootBuildImage - Builds an OCI image of the application using the output of the bootJar task
bootJar - Assembles an executable jar archive containing the main classes and their dependencies.
bootRun - Runs this project as a Spring Boot application.
bootTestRun - Runs this project as a Spring Boot application using the test runtime classpath.
```

| Task | Dùng khi |
|---|---|
| `bootRun` | Chạy ứng dụng khi phát triển, như `mvn spring-boot:run` |
| `bootJar` | Tạo fat jar để triển khai |
| `bootBuildImage` | Tạo image Docker, cần Docker đang chạy |
| `bootTestRun` | Chạy với classpath test, ví dụ dùng Testcontainers khi phát triển |

Truyền tham số và profile cho `bootRun`:

```text
gradle bootRun --args='--spring.profiles.active=dev --server.port=8081'
```

---

## 4.8 Câu hỏi ôn tập

1. Jar thường có chứa thư viện phụ thuộc không? Có những cách nào để chạy được bằng `java -jar`?
2. Thêm `Main-Class` vào manifest thế nào?
3. `withSourcesJar`, `withJavadocJar` tạo ra gì? Khi nào cần?
4. Hai plugin trong build Spring Boot do Initializr sinh làm gì?
5. `selected by rule` trong `dependencyInsight` nghĩa là gì?
6. Cấu trúc bên trong `bootJar`? `Main-Class` và `Start-Class` khác nhau thế nào?
7. File `-plain.jar` là gì? Tắt thế nào?
8. `bootRun`, `bootBuildImage`, `bootTestRun` dùng khi nào?
