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
├── 04-java-and-testing/
└── 05-multi-project/
    ├── theory/
    │   └── shop/                    build nhiều project hoàn chỉnh
    │       ├── settings.gradle.kts
    │       ├── gradle.properties
    │       ├── gradle/libs.versions.toml
    │       ├── build-logic/
    │       │   ├── settings.gradle.kts
    │       │   ├── build.gradle.kts
    │       │   └── src/main/kotlin/shop.java-conventions.gradle.kts
    │       ├── shop-common/
    │       └── shop-api/
    └── exercises/
        ├── ex01-split-project/
        ├── ex02-nested-projects/
        ├── ex03-central-repos/
        ├── ex04-api-leak/
        ├── ex05-break-cycle/
        ├── ex06-abi-avoidance/
        ├── ex07-convention-plugin/
        ├── ex08-spring-conventions/
        ├── ex09-task-paths/
        └── ex10-find-bug/
```

---

## 5.2 Nội dung từng dự án

| Dự án | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `shop` | Ghi chú 1 đến 4 | Settings tập trung, phụ thuộc project, convention plugin, chạy task theo đường dẫn |

`settings.gradle.kts` của `shop`, đã chạy thử:

```kotlin
pluginManagement {
    includeBuild("build-logic")
}

dependencyResolutionManagement {
    repositoriesMode = RepositoriesMode.FAIL_ON_PROJECT_REPOS
    repositories {
        mavenCentral()
    }
}

rootProject.name = "shop"
include("shop-common", "shop-api")
```

Build script của từng project chỉ còn vài dòng:

```kotlin
// shop-common/build.gradle.kts
plugins {
    id("shop.java-conventions")
    `java-library`
}
```

```kotlin
// shop-api/build.gradle.kts
plugins {
    id("shop.java-conventions")
    application
}

dependencies {
    implementation(project(":shop-common"))
}

application {
    mainClass = "shop.api.Main"
}
```

---

## 5.3 Lỗi thường gặp

| Thông báo | Nguyên nhân | Cách sửa |
|---|---|---|
| `Project with path ':x' could not be found` | Sai tên trong `project(...)` hoặc chưa `include` | Khớp tên với `include` |
| `Circular dependency between the following tasks` | Hai project phụ thuộc lẫn nhau | Tách project chung hoặc đảo phụ thuộc bằng interface |
| `repository 'MavenRepo' was added by build file` | Project tự khai báo repository khi bật `FAIL_ON_PROJECT_REPOS` | Xóa `repositories` khỏi project |
| `Plugin [id: 'shop.java-conventions'] was not found` | Thiếu `includeBuild("build-logic")` hoặc sai tên file | Kiểm tra `pluginManagement` và tên file `.gradle.kts` |
| `Unresolved reference 'libs'` trong `build-logic` | Accessor catalog không sinh cho convention plugin | Ghi phiên bản trực tiếp hoặc `findLibrary` |
| `package ... does not exist` từ project khác | Thư viện dùng `implementation` thay vì `api` | Đổi sang `api` nếu kiểu lộ ra API |
| Project mới không được build | Quên `include` | Thêm vào `settings.gradle.kts` |
| Lần build đầu chậm vài phút | Biên dịch Kotlin của `build-logic` | Bình thường, lần sau `UP-TO-DATE` |
| `gradle test` ở gốc chạy test của mọi project | Tên task áp cho mọi project | Dùng đường dẫn `:shop-api:test` |
| `./gradlew: No such file` trong thư mục con | Wrapper chỉ có ở gốc | `../gradlew` |

---

## 5.4 Thử nhanh với dòng lệnh

```text
gradle projects
gradle :shop-api:tasks
gradle :shop-api:dependencies --configuration compileClasspath
gradle test
gradle :shop-api:test
gradle :shop-api:run
gradle :shop-api:buildNeeded
gradle :shop-common:buildDependents
gradle -p shop-api build
gradle build --parallel
```

---

## 5.5 Bài tập

1. **Tách project**: lấy một dự án một project có các package `model`, `service`, `app`. Tách thành ba project tương ứng, `gradle :app:run` vẫn chạy. Vẽ đồ thị phụ thuộc.

2. **Project lồng nhau**: tạo `services:order` và `services:payment` trong thư mục `services`. Kiểm tra bằng `gradle projects` và chạy test của riêng `payment`.

3. **Repository tập trung**: chuyển mọi `repositories` vào settings với `FAIL_ON_PROJECT_REPOS`. Thử thêm lại một repository vào project và đọc lỗi. Đổi sang `PREFER_SETTINGS` và so sánh.

4. **Rò rỉ API**: trong `common`, một method public trả về kiểu của Jackson. Khai báo Jackson bằng `implementation` và đọc lỗi ở project dùng. Sửa bằng `api` và giải thích.

5. **Phá vòng**: cố ý cho `service` và `model` phụ thuộc lẫn nhau, đọc lỗi. Sửa bằng cách đưa interface vào `model`.

6. **Tránh biên dịch lại**: chạy `gradle build`. Sửa thân một method trong `common`, quan sát `app:compileJava`. Thêm một method public, quan sát lại. Lập bảng kết quả.

7. **Convention plugin**: tạo `build-logic` với `shop.java-conventions`. Mọi `build.gradle.kts` của project chỉ còn `plugins` và `dependencies`. Đổi phiên bản Java ở một chỗ duy nhất.

8. **Plugin ghép**: tạo thêm `shop.spring-conventions` áp dụng `shop.java-conventions`, plugin Spring Boot và starter test. Project `app` chỉ cần `id("shop.spring-conventions")`.

9. **Đường dẫn task**: viết lệnh tương đương cho `mvn -pl app -am package`, `mvn -pl common -amd test`, `mvn -T 4 install` và kiểm tra bằng `--dry-run`.

10. **Tìm bug**: build sau có năm vấn đề, hãy tìm và sửa:

```kotlin
// settings.gradle.kts
rootProject.name = "shop"
include("shop-common")
dependencyResolutionManagement {
    repositoriesMode = RepositoriesMode.FAIL_ON_PROJECT_REPOS
    repositories { mavenCentral() }
}
```

```kotlin
// build.gradle.kts ở thư mục gốc
subprojects {
    apply(plugin = "java")
}
```

```kotlin
// shop-common/build.gradle.kts
repositories { mavenCentral() }
dependencies {
    implementation(project(":shop-api"))
    implementation("com.fasterxml.jackson.core:jackson-databind:2.19.0")
}
```

Biết rằng `shop-api` có trong thư mục nhưng không được build, `shop-api` dùng `shop-common`, `shop-common` có method public trả về `JsonNode`, và đội muốn bỏ cách cấu hình qua `subprojects`.

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- `include`, đường dẫn project, `gradle projects`, repository dùng chung.
- Phụ thuộc project, `api` và `implementation` giữa project, ABI, phụ thuộc vòng.
- Vì sao tránh `allprojects`, `subprojects`. Convention plugin, `build-logic`, `buildSrc`.
- Tên task và đường dẫn task, chạy từ thư mục con, `buildNeeded`, `buildDependents`, chạy song song.
- So sánh với reactor và POM cha của Maven.
