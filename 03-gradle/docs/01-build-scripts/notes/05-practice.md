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
└── 01-build-scripts/
    ├── theory/
    │   ├── build-files/             settings, build, gradle.properties
    │   ├── kotlin-dsl/              cùng build viết bằng Kotlin và Groovy
    │   │   ├── kotlin/build.gradle.kts
    │   │   └── groovy/build.gradle
    │   ├── properties/              task show in ra mọi nguồn property
    │   └── plugins-repos/           plugin core, plugin cộng đồng, mavenLocal
    └── exercises/
        ├── ex01-object-model/
        ├── ex02-kotlin-basics/
        ├── ex03-groovy-to-kotlin/
        ├── ex04-property-precedence/
        ├── ex05-optional-property/
        ├── ex06-secret-from-env/
        ├── ex07-plugin-tasks/
        ├── ex08-plugin-management/
        ├── ex09-repositories/
        └── ex10-find-bug/
```

---

## 5.2 Nội dung từng dự án

| Dự án | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `build-files` | Ghi chú 1 | Vai trò từng file, `gradle properties` in ra `group`, `version` |
| `kotlin-dsl` | Ghi chú 2 | Cùng một build hai cú pháp, lỗi `Unresolved reference` |
| `properties` | Ghi chú 3 | Thứ tự ưu tiên của `-P`, biến môi trường, hai file `gradle.properties` |
| `plugins-repos` | Ghi chú 4 | Task mới xuất hiện khi thêm plugin, thiếu repository, `mavenLocal` |

Dự án `properties`, đã chạy thử:

```properties
# gradle.properties
appEnv=dev
org.gradle.console=plain
```

```kotlin
// build.gradle.kts
group = "com.backend"
version = "1.0.0"

val appEnv: String by project
val dbUrl = providers.gradleProperty("dbUrl").orElse("none")

tasks.register("show") {
    val env = appEnv
    val sys = providers.systemProperty("mode").orElse("-")
    val password = providers.environmentVariable("DB_PASSWORD").orElse("-")
    doLast {
        println("env=$env db=${dbUrl.get()} sys=${sys.get()} password=${password.get()}")
    }
}
```

```text
gradle -q show                                   env=dev db=none sys=- password=-
gradle -q show -PappEnv=prod -PdbUrl=jdbc:x -Dmode=fast
                                                 env=prod db=jdbc:x sys=fast password=-
DB_PASSWORD=secret gradle -q show                env=dev db=none sys=- password=secret
ORG_GRADLE_PROJECT_appEnv=ci gradle -q show      env=ci db=none sys=- password=-
```

---

## 5.3 Lỗi thường gặp

| Thông báo | Nguyên nhân | Cách sửa |
|---|---|---|
| `Unresolved reference 'implementaton'` | Gõ sai tên hàm | Đọc dòng và cột ở dòng `e:` |
| `Unresolved reference 'implementation'` | Thiếu plugin `java` | Thêm `plugins { java }` |
| `Plugin [id: '...'] was not found` | Plugin cộng đồng thiếu `version` hoặc sai `id` | Ghi `version`, tra plugins.gradle.org |
| `could not resolve plugin artifact` | Phiên bản plugin không tồn tại | Sửa phiên bản |
| `Cannot resolve external dependency ... because no repositories are defined` | Thiếu khối `repositories` | Thêm `mavenCentral()` |
| `Cannot get non-null property 'x' on root project` | `by project` đọc property không tồn tại | Thêm vào `gradle.properties` hoặc dùng `providers.gradleProperty(...).orElse(...)` |
| `Cannot get property 'x' on extra properties extension` | Đọc `extra` trong khối task, ra extra của task | `project.extra["x"]` |
| Thư viện chỉ có ở `~/.m2` báo `FAILED` | Không khai báo `mavenLocal()` | Thêm `mavenLocal()` khi phát triển |
| Đọc biến môi trường ra giá trị lạ | Trùng tên biến script `gradle` dùng, ví dụ `APP_HOME` | Đặt tên riêng có tiền tố |
| `Invocation of 'Task.project' ... unsupported with the configuration cache` | Dùng `project` trong `doLast` | Đọc ra biến ở giai đoạn cấu hình |
| IntelliJ báo đỏ khắp build script | Chưa import lại build | Bấm **Reload All Gradle Projects** |

---

## 5.4 Thử nhanh với dòng lệnh

```text
gradle properties
gradle help --task jar
gradle tasks --all
gradle buildEnvironment
gradle kotlinDslAccessorsReport
gradle show -PappEnv=prod
gradle show -Dmode=fast
gradle build --init-script ci.init.gradle.kts
```

---

## 5.5 Bài tập

1. **Mô hình đối tượng**: trong `build.gradle.kts`, in ra `project.name`, `project.group`, `project.version`, `project.layout.buildDirectory.get()`. So sánh với kết quả của `gradle properties`.

2. **Kotlin cơ bản**: trong một task, dùng `listOf`, `mapOf`, chuỗi có biến và `if` biểu thức để in danh sách môi trường `dev`, `staging`, `prod` kèm URL tương ứng.

3. **Groovy sang Kotlin**: chuyển đoạn sau sang Kotlin DSL và chạy được:

```groovy
plugins { id 'java'; id 'application' }
group = 'com.backend'
version = '1.0'
repositories { mavenCentral() }
dependencies { implementation 'com.google.guava:guava:33.7.2-jre' }
application { mainClass = 'com.backend.App' }
tasks.named('test') { useJUnitPlatform() }
```

4. **Thứ tự ưu tiên**: đặt `appEnv` ở cả bốn nguồn: `gradle.properties` dự án, `~/.gradle/gradle.properties`, biến `ORG_GRADLE_PROJECT_appEnv`, `-P`. Lần lượt bỏ từng nguồn từ cao xuống thấp và ghi kết quả. Nhớ xóa file trong `~/.gradle` sau khi xong.

5. **Property tùy chọn**: viết task `deployInfo` đọc `targetHost` bằng `providers.gradleProperty`, mặc định `localhost`. Chạy có và không có `-PtargetHost=...`.

6. **Secret từ môi trường**: khai báo kho Maven có `credentials` đọc `nexusUser`, `nexusPassword`. Chạy được khi truyền bằng `ORG_GRADLE_PROJECT_nexusUser`. Đảm bảo không có mật khẩu nào trong file được commit.

7. **Plugin thêm task**: so sánh `gradle tasks --all` của build trống, build có `java`, build có `java` và `application`. Lập bảng task mới xuất hiện ở mỗi bước.

8. **pluginManagement**: khai báo phiên bản plugin Spring Boot trong `pluginManagement` của `settings.gradle.kts`, bỏ phiên bản ở `build.gradle.kts`. Chạy `gradle buildEnvironment` để xác nhận bản tải về.

9. **Repository**: dùng `mvn install` cài một thư viện nhỏ vào `~/.m2`, rồi dùng nó trong build Gradle bằng `mavenLocal()` kèm `content { includeGroup(...) }`. Thử bỏ `mavenLocal()` và đọc thông báo lỗi.

10. **Tìm bug**: build sau có năm vấn đề, hãy tìm và sửa:

```kotlin
// build.gradle.kts
group = "com.backend"

plugins {
    java
    id("org.springframework.boot")
}

val dbPassword: String by project

dependencies {
    implementation("com.google.guava:guava:33.7.2-jre")
}

tasks.register("info") {
    doLast { println("built by ${extra["team"]}") }
}
```

```properties
# gradle.properties, được commit
dbPassword=Sup3rSecret
```

Biết rằng `extra["team"]` được gán ở project, dự án không có `pluginManagement`, và `gradle build` báo lỗi ngay khi bắt đầu.

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Vai trò của `settings.gradle.kts`, `build.gradle.kts`, `gradle.properties`, init script.
- Build script chạy trên đối tượng nào, receiver của các khối `dependencies`, `repositories`, task.
- Đọc và viết Kotlin DSL, chuyển từ Groovy DSL, đọc lỗi biên dịch script.
- Các cách truyền property, thứ tự ưu tiên, `providers`, extra property.
- Plugin core và cộng đồng, `pluginManagement`, repository, `mavenLocal`.
