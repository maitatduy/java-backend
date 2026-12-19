# 1. Các file của một build

## Mục lục

1. [Tổng quan các file](#11-tổng-quan-các-file)
2. [settings.gradle.kts](#12-settingsgradlekts)
3. [build.gradle.kts](#13-buildgradlekts)
4. [Script là cấu hình cho một đối tượng](#14-script-là-cấu-hình-cho-một-đối-tượng)
5. [gradle.properties](#15-gradleproperties)
6. [Init script](#16-init-script)
7. [Build một project và nhiều project](#17-build-một-project-và-nhiều-project)
8. [Câu hỏi ôn tập](#18-câu-hỏi-ôn-tập)

---

## 1.1 Tổng quan các file

| File | Vị trí | Số lượng | Vai trò |
|---|---|---|---|
| `settings.gradle.kts` | Thư mục gốc | Một mỗi build | Tên build, các project, nơi tải plugin |
| `build.gradle.kts` | Mỗi project | Một mỗi project, có thể không có | Plugin, phụ thuộc, task của project |
| `gradle.properties` | Thư mục gốc và `~/.gradle` | Tùy chọn | Cấu hình Gradle và property dạng chuỗi |
| `gradle/libs.versions.toml` | Thư mục `gradle` | Tùy chọn | Version catalog, phần 03 |
| Init script | `~/.gradle/init.d/` | Tùy chọn | Cấu hình áp dụng cho mọi build trên máy |

Khác Maven chỉ có một `pom.xml` mỗi module, Gradle tách vai trò ra nhiều file.

---

## 1.2 settings.gradle.kts

File chạy ở giai đoạn **initialization**:

```kotlin
pluginManagement {
    repositories {
        gradlePluginPortal()
        mavenCentral()
    }
}

plugins {
    id("org.gradle.toolchains.foojay-resolver-convention") version "1.0.0"
}

rootProject.name = "shop"

include("shop-common", "shop-api")
```

| Khối | Ý nghĩa |
|---|---|
| `pluginManagement` | Nơi tải plugin, phiên bản plugin dùng chung, ghi chú 4 |
| `plugins` | Plugin áp dụng cho chính settings, ví dụ tự tải JDK |
| `rootProject.name` | Tên build, nên đặt rõ thay vì phụ thuộc tên thư mục |
| `include` | Danh sách subproject, học kỹ ở phần 05 |
| `dependencyResolutionManagement` | Repository dùng chung cho mọi project, phần 05 |

Thư mục chỉ có `build.gradle.kts` mà không có `settings.gradle.kts` vẫn build được, nhưng tên build lấy theo tên thư mục. Thư mục không có cả hai file thì Gradle báo `does not contain a Gradle build`. Thói quen tốt: **luôn** tạo `settings.gradle.kts` và đặt `rootProject.name`.

---

## 1.3 build.gradle.kts

File chạy ở giai đoạn **configuration**, một file cho mỗi project:

```kotlin
plugins {
    java
}

group = "com.backend"
version = "1.0.0"

repositories {
    mavenCentral()
}

dependencies {
    implementation("com.google.guava:guava:33.7.2-jre")
    testImplementation("org.junit.jupiter:junit-jupiter:6.0.1")
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
}

tasks.test {
    useJUnitPlatform()
}
```

Thứ tự thường gặp, theo quy ước:

1. `plugins`, **bắt buộc** đứng đầu file.
2. Tọa độ `group`, `version`.
3. `repositories`.
4. `dependencies`.
5. Cấu hình của plugin: `java`, `application`.
6. Cấu hình task.

Khối `plugins` phải đứng trước mọi lệnh khác vì Gradle cần biết plugin trước để sinh ra các hàm như `implementation`, `java`, `application` cho phần còn lại của script.

---

## 1.4 Script là cấu hình cho một đối tượng

Mỗi file là code chạy trên một **đối tượng** của Gradle:

| File | Đối tượng | Ví dụ gọi |
|---|---|---|
| `settings.gradle.kts` | `Settings` | `rootProject.name`, `include(...)` |
| `build.gradle.kts` | `Project` | `group`, `version`, `dependencies { }`, `tasks` |
| Init script | `Gradle` | `allprojects { }` |

Khi viết `version = "1.0.0"` trong `build.gradle.kts`, thật ra là `project.version = "1.0.0"`. Khi viết `dependencies { ... }`, là gọi hàm `project.dependencies(...)`.

Trong IntelliJ, Ctrl và click vào `dependencies` sẽ mở mã nguồn của Gradle: cách tốt nhất để biết một khối nhận gì.

Xem mọi property của project:

```text
gradle properties
```

Kết quả thật, trích:

```text
buildDir: ...\gt\p1\build
group: com.backend
name: p1
version: 1.0.0
```

---

## 1.5 gradle.properties

File văn bản dạng `key=value`, có hai loại nội dung:

```properties
# cấu hình chính Gradle
org.gradle.jvmargs=-Xmx2g -Dfile.encoding=UTF-8
org.gradle.parallel=true
org.gradle.caching=true
org.gradle.configuration-cache=true
org.gradle.console=plain

# property của project, đọc được trong build script
appEnv=dev
```

| Vị trí | Phạm vi |
|---|---|
| `gradle.properties` ở thư mục gốc | Build này, commit vào Git |
| `~/.gradle/gradle.properties` | Mọi build trên máy, **không** commit, nơi đặt mật khẩu |

Thuộc tính `org.gradle.*` hay dùng:

| Thuộc tính | Tác dụng |
|---|---|
| `org.gradle.jvmargs` | Bộ nhớ cho daemon, tăng khi build lớn báo thiếu bộ nhớ |
| `org.gradle.parallel` | Build song song các project |
| `org.gradle.caching` | Bật build cache |
| `org.gradle.configuration-cache` | Bật configuration cache, `gradle init` bật sẵn |
| `org.gradle.console` | `plain`, `rich`, `auto` |
| `org.gradle.daemon` | `false` để tắt daemon |

---

## 1.6 Init script

Init script chạy **trước** mọi build trên máy. Đặt file `.init.gradle.kts` trong `~/.gradle/init.d/`:

```kotlin
// ~/.gradle/init.d/company-mirror.init.gradle.kts
allprojects {
    repositories {
        maven("https://nexus.company.com/repository/maven-public/")
    }
}
```

Dùng cho cấu hình của **máy** hoặc **công ty**, tương tự `settings.xml` của Maven: mirror nội bộ, proxy. Không dùng để thay cấu hình dự án, vì người khác clone về sẽ không có file này.

Chạy một init script cho riêng một lần build: `gradle build --init-script ci.init.gradle.kts`.

---

## 1.7 Build một project và nhiều project

| Kiểu | Cấu trúc | Khi nào |
|---|---|---|
| Một project | `settings.gradle.kts` và `build.gradle.kts` cùng ở thư mục gốc, mã nguồn ở `src` | Dự án nhỏ, bài tập, thư viện đơn |
| Nhiều project | Gốc có `settings.gradle.kts`, mỗi thư mục con có `build.gradle.kts` riêng | Dự án thật, kể cả mẫu của `gradle init` |

```text
một project                    nhiều project
p1/                            hello/
├── settings.gradle.kts        ├── settings.gradle.kts    include("app")
├── build.gradle.kts           └── app/
└── src/main/java/                 ├── build.gradle.kts
                                   └── src/main/java/
```

`gradle init` tạo kiểu nhiều project ngay cả khi chỉ có `app`, để sau này thêm project không phải dời thư mục.

---

## 1.8 Câu hỏi ôn tập

1. Kể các file của một build Gradle và vai trò của từng file.
2. `settings.gradle.kts` có những khối nào? Chạy ở giai đoạn nào?
3. Vì sao khối `plugins` phải đứng đầu `build.gradle.kts`?
4. `version = "1.0.0"` trong build script thật ra là gán cho đối tượng nào?
5. `gradle.properties` ở thư mục gốc và ở `~/.gradle` khác nhau thế nào? Đặt mật khẩu ở đâu?
6. Kể năm thuộc tính `org.gradle.*` và tác dụng.
7. Init script là gì? Tương đương với gì của Maven?
8. Build một project và nhiều project khác nhau thế nào về cấu trúc?
