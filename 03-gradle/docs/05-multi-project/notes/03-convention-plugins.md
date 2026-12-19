# 3. Convention plugin

## Mục lục

1. [Cấu hình lặp lại](#31-cấu-hình-lặp-lại)
2. [Cách cũ: allprojects và subprojects](#32-cách-cũ-allprojects-và-subprojects)
3. [Convention plugin là gì](#33-convention-plugin-là-gì)
4. [build-logic](#34-build-logic)
5. [buildSrc](#35-buildsrc)
6. [Version catalog trong convention plugin](#36-version-catalog-trong-convention-plugin)
7. [Câu hỏi ôn tập](#37-câu-hỏi-ôn-tập)

---

## 3.1 Cấu hình lặp lại

Mỗi project Java trong build thường lặp lại cùng một khối:

```kotlin
plugins { java }
group = "com.shop"
version = "1.0.0"
java { toolchain { languageVersion = JavaLanguageVersion.of(17) } }
tasks.withType<JavaCompile>().configureEach { options.encoding = "UTF-8" }
dependencies {
    testImplementation(platform("org.junit:junit-bom:6.0.1"))
    testImplementation("org.junit.jupiter:junit-jupiter")
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
}
tasks.test { useJUnitPlatform() }
```

Mười project là mười bản sao. Đổi phiên bản Java phải sửa mười file. Maven giải quyết bằng POM cha. Gradle giải quyết bằng **convention plugin**.

---

## 3.2 Cách cũ: allprojects và subprojects

Dự án cũ thường viết trong `build.gradle.kts` gốc:

```kotlin
subprojects {
    apply(plugin = "java")
    repositories { mavenCentral() }
    tasks.withType<Test>().configureEach { useJUnitPlatform() }
}
```

Gradle **khuyên tránh** cách này:

| Vấn đề | Giải thích |
|---|---|
| Áp cho mọi project | Project không phải Java cũng bị áp plugin `java` |
| Ràng buộc chặt | Project con phụ thuộc ngầm vào build gốc, khó hiểu khi đọc riêng |
| Không có accessor | Plugin áp bằng `apply` không sinh accessor có kiểu như `tasks.test` |
| Cản tối ưu | Ngăn cấu hình riêng rẽ và song song các project |

Gặp trong dự án cũ thì đọc hiểu được, dự án mới thì dùng convention plugin.

---

## 3.3 Convention plugin là gì

**Convention plugin** là plugin tự viết chứa cấu hình dùng chung. Mỗi project **tự chọn** áp dụng plugin nào:

```kotlin
// shop-common/build.gradle.kts
plugins {
    id("shop.java-conventions")
    `java-library`
}

// shop-api/build.gradle.kts
plugins {
    id("shop.java-conventions")
    application
}
```

Cách viết đơn giản nhất là **precompiled script plugin**: một file `.gradle.kts` bình thường, tên file chính là `id` của plugin.

```text
shop.java-conventions.gradle.kts   ->   id("shop.java-conventions")
```

Có thể tạo nhiều plugin và ghép tùy ý: `shop.java-conventions`, `shop.spring-conventions` áp dụng `shop.java-conventions` rồi thêm Spring Boot, `shop.publish-conventions`.

---

## 3.4 build-logic

Cách khuyên dùng: một **included build** tên `build-logic`.

```text
shop/
├── settings.gradle.kts
└── build-logic/
    ├── settings.gradle.kts
    ├── build.gradle.kts
    └── src/main/kotlin/
        └── shop.java-conventions.gradle.kts
```

```kotlin
// shop/settings.gradle.kts
pluginManagement {
    includeBuild("build-logic")
}
```

```kotlin
// build-logic/settings.gradle.kts
dependencyResolutionManagement {
    repositories { gradlePluginPortal() }
}
rootProject.name = "build-logic"
```

```kotlin
// build-logic/build.gradle.kts
plugins {
    `kotlin-dsl`
}
```

```kotlin
// build-logic/src/main/kotlin/shop.java-conventions.gradle.kts
plugins { java }

group = "com.shop"
version = "1.0.0"

java {
    toolchain { languageVersion = JavaLanguageVersion.of(17) }
}

tasks.withType<JavaCompile>().configureEach {
    options.encoding = "UTF-8"
}

dependencies {
    testImplementation(platform("org.junit:junit-bom:6.0.1"))
    testImplementation("org.junit.jupiter:junit-jupiter")
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
}

tasks.test { useJUnitPlatform() }
```

Kết quả thật của lần build đầu, `build-logic` được biên dịch trước:

```text
> Task :build-logic:generatePrecompiledScriptPluginAccessors
> Task :build-logic:compileKotlin
> Task :build-logic:jar
> Task :shop-common:compileJava
...
BUILD SUCCESSFUL in 2m 52s
```

Lần đầu chậm vì biên dịch Kotlin. Các lần sau `build-logic` là `UP-TO-DATE`.

---

## 3.5 buildSrc

`buildSrc` là thư mục đặc biệt, Gradle **tự** nhận làm included build mà không cần `includeBuild`:

```text
shop/
└── buildSrc/
    ├── build.gradle.kts            plugins { `kotlin-dsl` } và repositories
    └── src/main/kotlin/
        └── shop.java-conventions.gradle.kts
```

Thử nghiệm: đổi tên `build-logic` thành `buildSrc`, bỏ `includeBuild` trong settings, thêm `repositories { gradlePluginPortal() }` vào `buildSrc/build.gradle.kts`. Kết quả thật `gradle :shop-api:run` vẫn in `1000 VND`.

| | `buildSrc` | `build-logic` |
|---|---|---|
| Cấu hình | Tự nhận | `includeBuild` trong `pluginManagement` |
| Đổi một file | Mọi project cấu hình lại | Chỉ project dùng plugin bị ảnh hưởng nhiều hơn |
| Tái sử dụng cho build khác | Khó | Dễ, là build độc lập |
| Gradle khuyên | Dự án nhỏ | Dự án mới, dự án lớn |

---

## 3.6 Version catalog trong convention plugin

Dùng `libs` trong precompiled script plugin, kết quả thật:

```text
e: .../build-logic/src/main/kotlin/shop.java-conventions.gradle.kts:7:33 Unresolved reference 'libs'.
```

Accessor `libs` có kiểu chỉ sinh cho build script của project, **không** sinh cho plugin trong `build-logic`. Hai cách xử lý:

- Ghi phiên bản trực tiếp trong convention plugin, như ví dụ trên.
- Đọc catalog qua API không có kiểu:

```kotlin
val libs = extensions.getByType<VersionCatalogsExtension>().named("libs")

dependencies {
    testImplementation(platform(libs.findLibrary("junit-bom").get()))
}
```

Kết quả thật: test vẫn chạy, cây `testCompileClasspath` có `org.junit:junit-bom:6.0.1`. Cách thứ hai cần thêm catalog vào `build-logic/settings.gradle.kts`:

```kotlin
dependencyResolutionManagement {
    versionCatalogs {
        create("libs") { from(files("../gradle/libs.versions.toml")) }
    }
}
```

---

## 3.7 Câu hỏi ôn tập

1. Cấu hình lặp lại giữa các project gây ra vấn đề gì?
2. Vì sao Gradle khuyên tránh `allprojects` và `subprojects`?
3. Convention plugin là gì? Precompiled script plugin lấy `id` từ đâu?
4. Tạo `build-logic` cần những file nào? Nối vào build chính thế nào?
5. `buildSrc` và `build-logic` khác nhau thế nào? Khi nào dùng cái nào?
6. Vì sao không dùng được `libs` trong convention plugin? Hai cách xử lý?
7. So convention plugin với POM cha của Maven.
