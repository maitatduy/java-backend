# 2. Version catalog

## Mục lục

1. [Vấn đề cần giải quyết](#21-vấn-đề-cần-giải-quyết)
2. [Cấu trúc libs.versions.toml](#22-cấu-trúc-libsversionstoml)
3. [Dùng trong build script](#23-dùng-trong-build-script)
4. [Quy tắc đặt tên alias](#24-quy-tắc-đặt-tên-alias)
5. [Bundle](#25-bundle)
6. [Plugin trong catalog](#26-plugin-trong-catalog)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 Vấn đề cần giải quyết

Dự án nhiều project, mỗi project ghi phiên bản riêng:

```kotlin
// api/build.gradle.kts
implementation("com.google.guava:guava:33.7.2-jre")

// worker/build.gradle.kts
implementation("com.google.guava:guava:32.1.0-jre")
```

Hai phiên bản lệch nhau, nâng cấp phải sửa nhiều file. Maven giải quyết bằng `dependencyManagement` ở POM cha. Gradle giải quyết bằng **version catalog**: một file duy nhất khai báo tọa độ và phiên bản.

`gradle init` đã tạo sẵn catalog ở `gradle/libs.versions.toml`, Gradle tự nhận file này mà không cần cấu hình gì.

---

## 2.2 Cấu trúc libs.versions.toml

```toml
[versions]
guava = "33.7.2-jre"
commons-lang3 = "3.17.0"
junit = "6.0.1"

[libraries]
guava = { module = "com.google.guava:guava", version.ref = "guava" }
commons-lang3 = { module = "org.apache.commons:commons-lang3", version.ref = "commons-lang3" }
junit-jupiter = { module = "org.junit.jupiter:junit-jupiter", version.ref = "junit" }
junit-platform-launcher = { module = "org.junit.platform:junit-platform-launcher" }

[bundles]
utils = ["guava", "commons-lang3"]

[plugins]
spring-boot = { id = "org.springframework.boot", version = "3.5.0" }
```

| Mục | Chứa |
|---|---|
| `[versions]` | Phiên bản dùng chung, đặt tên để nhiều thư viện tham chiếu |
| `[libraries]` | Tọa độ thư viện, kèm `version.ref` hoặc `version` trực tiếp |
| `[bundles]` | Nhóm thư viện hay đi cùng nhau |
| `[plugins]` | Plugin và phiên bản |

Thư viện có thể không có phiên bản, như `junit-platform-launcher` ở trên: phiên bản sẽ do BOM hoặc platform quyết định, ghi chú 4.

---

## 2.3 Dùng trong build script

```kotlin
dependencies {
    implementation(libs.guava)
    implementation(libs.commons.lang3)
    testImplementation(libs.junit.jupiter)
    testRuntimeOnly(libs.junit.platform.launcher)
}
```

Gradle sinh ra accessor `libs` có kiểu, IDE gợi ý được. Gõ sai alias, kết quả thật:

```text
e: .../lib/build.gradle.kts:3:25: Unresolved reference 'guavaa' on receiver of type 'LibrariesForLibs'.
```

Lỗi báo ngay lúc biên dịch script, khác với gõ sai chuỗi `"com.google.guava:guavaa:..."` chỉ báo khi tải thư viện.

Catalog **chỉ khai báo**, không tự thêm thư viện nào vào project. Project nào cần thì vẫn phải ghi trong `dependencies`.

---

## 2.4 Quy tắc đặt tên alias

Dấu `-`, `_`, `.` trong alias trở thành dấu chấm trong accessor:

| Alias trong TOML | Accessor |
|---|---|
| `guava` | `libs.guava` |
| `commons-lang3` | `libs.commons.lang3` |
| `junit-jupiter` | `libs.junit.jupiter` |
| `spring-boot-starter-web` | `libs.spring.boot.starter.web` |

Gợi ý đặt tên:

- Dùng chữ thường và dấu gạch ngang.
- Đặt theo nhóm để IDE gợi ý theo cây: `jackson-core`, `jackson-databind`.
- Tên phiên bản trùng tên thư viện chính của nhóm: `jackson = "2.19.0"`.

---

## 2.5 Bundle

```toml
[bundles]
utils = ["guava", "commons-lang3"]
```

```kotlin
dependencies {
    implementation(libs.bundles.utils)
}
```

Thêm cả nhóm thư viện bằng một dòng. Hợp với nhóm luôn đi cùng nhau như các module Jackson, hoặc bộ thư viện test.

Không lạm dụng: bundle chỉ thêm cùng một configuration cho mọi thư viện. Thư viện cần `runtimeOnly` thì không nên cho vào bundle `implementation`.

---

## 2.6 Plugin trong catalog

```toml
[plugins]
spring-boot = { id = "org.springframework.boot", version = "3.5.0" }
```

```kotlin
plugins {
    application
    alias(libs.plugins.spring.boot)
}
```

Kết quả thật với `gradle buildEnvironment`: `org.springframework.boot:spring-boot-gradle-plugin:3.5.0`.

Thêm `apply false` để chỉ tải plugin mà không áp dụng, thường dùng ở build gốc của dự án nhiều project:

```kotlin
plugins {
    alias(libs.plugins.spring.boot) apply false
}
```

Version catalog là cách hiện đại để quản lý phiên bản plugin, thay cho `pluginManagement` ở phần 01.

---

## 2.7 Câu hỏi ôn tập

1. Version catalog giải quyết vấn đề gì? Tương đương với gì của Maven?
2. Bốn mục của `libs.versions.toml` chứa gì?
3. Alias `spring-boot-starter-web` có accessor là gì?
4. Gõ sai alias và gõ sai chuỗi tọa độ khác nhau thế nào về thời điểm báo lỗi?
5. Catalog có tự thêm thư viện vào project không?
6. Bundle dùng khi nào? Khi nào không nên dùng?
7. Khai báo và dùng plugin từ catalog thế nào? `apply false` để làm gì?
