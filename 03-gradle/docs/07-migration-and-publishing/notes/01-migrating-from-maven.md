# 1. Chuyển từ Maven sang Gradle

## Mục lục

1. [gradle init --type pom](#11-gradle-init---type-pom)
2. [Những gì được sinh ra](#12-những-gì-được-sinh-ra)
3. [Scope Maven thành configuration Gradle](#13-scope-maven-thành-configuration-gradle)
4. [Những gì bị chuyển sai hoặc bị mất](#14-những-gì-bị-chuyển-sai-hoặc-bị-mất)
5. [Sửa từng chỗ](#15-sửa-từng-chỗ)
6. [Quy trình chuyển đổi an toàn](#16-quy-trình-chuyển-đổi-an-toàn)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 gradle init --type pom

Chạy trong thư mục có `pom.xml` gốc:

```text
gradle init --type pom --dsl kotlin
```

Kết quả thật với dự án Maven `shop` gồm `shop-common` và `shop-api`:

```text
> Task :init
Maven to Gradle conversion is an incubating feature.
BUILD SUCCESSFUL in 10s
```

Tính năng vẫn **incubating**: kết quả là điểm khởi đầu, không phải bản cuối. Phải đọc lại từng file.

---

## 1.2 Những gì được sinh ra

```text
shop/
├── buildSrc/
│   ├── build.gradle.kts
│   └── src/main/kotlin/buildlogic.java-conventions.gradle.kts
├── gradle/
│   ├── libs.versions.toml
│   └── wrapper/
├── gradle.properties            org.gradle.configuration-cache=true
├── gradlew, gradlew.bat
├── settings.gradle.kts
├── shop-api/build.gradle.kts
└── shop-common/build.gradle.kts
```

| Maven | Gradle sinh ra |
|---|---|
| `<modules>` của pom cha | `include(":shop-common")`, `include(":shop-api")` |
| Cấu hình chung ở pom cha | Convention plugin `buildlogic.java-conventions` trong `buildSrc` |
| `<artifactId>` pom cha | `rootProject.name = "shop-parent"` |
| Phụ thuộc giữa module | `api(project(":shop-common"))` |
| `project.build.sourceEncoding` | `options.encoding = "UTF-8"` cho `JavaCompile`, `Javadoc` |
| Phụ thuộc ngoài | Mục trong `libs.versions.toml` |

Convention plugin sinh ra, kết quả thật:

```kotlin
plugins {
    `java-library`
    `maven-publish`
}
repositories {
    mavenLocal()
    maven { url = uri("https://repo.maven.apache.org/maven2/") }
}
group = "com.shop"
version = "1.0.0-SNAPSHOT"
java.sourceCompatibility = JavaVersion.VERSION_1_8
```

---

## 1.3 Scope Maven thành configuration Gradle

Thử với một pom có đủ bốn scope, kết quả thật:

```kotlin
dependencies {
    api(libs.demo.lib.a)                    // compile
    compileOnly(libs.demo.lib.b)            // provided
    runtimeOnly(libs.demo.lib.c)            // runtime
    testImplementation(libs.demo.lib.log)   // test
}
```

| Scope Maven | Gradle init sinh | Nên đổi thành |
|---|---|---|
| `compile`, mặc định | `api` | `implementation`, trừ khi kiểu của thư viện lộ ra API công khai |
| `provided` | `compileOnly` | Giữ nguyên |
| `runtime` | `runtimeOnly` | Giữ nguyên |
| `test` | `testImplementation` | Giữ nguyên |

`compile` của Maven lan sang mọi module dùng nó, giống `api`. Gradle init chọn `api` để giữ đúng hành vi cũ, nhưng mất lợi ích tránh biên dịch lại đã học ở phần 05.

---

## 1.4 Những gì bị chuyển sai hoặc bị mất

**Phiên bản Java.** Pom có `maven.compiler.release=17`, và thử thêm một pom có `maven.compiler.source=17`, `target=17`. Cả hai đều sinh ra `VERSION_1_8`. Kiểm tra bytecode, kết quả thật:

```text
javap -v Money.class | grep major
  major version: 52
```

52 là Java 8. Thêm một `record` vào code, kết quả thật:

```text
error: records are not supported in -source 8
  (use -source 16 or higher to enable records)
```

**Resource filtering.** `shop-api` có `<filtering>true</filtering>` và file:

```properties
app.env=${app.env}
app.version=${project.version}
```

Sau khi build bằng Gradle, file trong `build/resources/main` **giữ nguyên** placeholder. Build vẫn `BUILD SUCCESSFUL`, lỗi chỉ lộ ra khi chạy ứng dụng.

Danh sách cần kiểm tra thủ công:

| Phần của pom | Gradle init |
|---|---|
| `maven.compiler.*` | Sai, luôn ra Java 8 |
| `<filtering>`, property tự đặt như `app.env` | Mất |
| `<profiles>` | Mất |
| Plugin như `maven-shade`, `jacoco`, `spring-boot-maven-plugin` | Mất, phải thêm plugin Gradle tương ứng |
| `mavenLocal()` | Được thêm vào, nên bỏ |
| `maven-publish` | Được thêm vào mọi project, bỏ nếu không phát hành |

---

## 1.5 Sửa từng chỗ

Phiên bản Java, dùng toolchain như phần 04:

```kotlin
java {
    toolchain { languageVersion = JavaLanguageVersion.of(17) }
}
```

Kết quả thật sau khi sửa: `major version: 61`, tức Java 17.

Resource filtering cho `${...}` kiểu Maven:

```kotlin
tasks.processResources {
    val props = mapOf("app.env" to "dev", "project.version" to project.version.toString())
    inputs.properties(props)
    filesMatching("app.properties") {
        filter { line -> props.entries.fold(line) { acc, e -> acc.replace("\${${e.key}}", e.value) } }
    }
}
```

Kết quả thật trong `build/resources/main/app.properties`:

```properties
app.env=dev
app.version=1.0.0-SNAPSHOT
```

Không dùng `expand` ở đây: `expand` là template Groovy, hiểu `${app.env}` là thuộc tính `env` của biến `app`. Thử `expand("app.env" to "dev")`, kết quả thật:

```text
> Missing property (app) for Groovy template expansion. Defined keys [app.env].
```

`expand` hợp với tên không có dấu chấm như `${appEnv}`. `inputs.properties` giúp task chạy lại khi giá trị đổi.

Repository: thay `mavenLocal()` và URL tay bằng `mavenCentral()`.

---

## 1.6 Quy trình chuyển đổi an toàn

1. Build Maven sạch, lưu lại các file jar, war và kết quả test.
2. Chạy `gradle init --type pom` trên nhánh riêng.
3. Sửa phiên bản Java, filtering, profile, plugin theo bảng ở mục 1.4.
4. Đổi `api` thành `implementation` ở chỗ không cần.
5. Build bằng Gradle, so sánh nội dung jar với bản Maven: danh sách class, resource, manifest, phiên bản bytecode.
6. Chạy cả hai build song song trên CI một thời gian, rồi mới xóa `pom.xml`.

---

## 1.7 Câu hỏi ôn tập

1. Lệnh chuyển dự án Maven sang Gradle là gì? Vì sao không dùng ngay kết quả?
2. Pom cha nhiều module được chuyển thành những file nào?
3. Bốn scope Maven được chuyển thành gì? Vì sao `compile` thành `api`?
4. Gradle init chuyển sai phiên bản Java thế nào? Làm sao phát hiện?
5. Vì sao lỗi resource filtering khó phát hiện? Sửa thế nào?
6. Vì sao không dùng `expand` cho file có `${project.version}` kiểu Maven?
7. Kể sáu bước chuyển đổi an toàn.
