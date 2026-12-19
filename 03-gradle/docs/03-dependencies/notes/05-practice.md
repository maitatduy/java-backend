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
└── 03-dependencies/
    ├── theory/
    │   ├── demo-libs/               thư viện a, b, c, log cài vào ~/.m2 bằng Maven
    │   ├── configurations/          lib và app, api và implementation
    │   │   ├── settings.gradle.kts
    │   │   ├── gradle/libs.versions.toml
    │   │   ├── lib/
    │   │   └── app/
    │   ├── conflicts/               bản cao nhất thắng, strictly, constraints, exclude
    │   └── platforms/               platform, enforcedPlatform, java-platform, locking
    └── exercises/
        ├── ex01-classpaths/
        ├── ex02-api-vs-implementation/
        ├── ex03-lombok-h2/
        ├── ex04-version-catalog/
        ├── ex05-read-tree/
        ├── ex06-downgrade/
        ├── ex07-security-fix/
        ├── ex08-own-platform/
        ├── ex09-locking/
        └── ex10-find-bug/
```

---

## 5.2 Nội dung từng dự án

| Dự án | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `demo-libs` | Ghi chú 3 | Bộ thư viện nhỏ tạo xung đột `log:1.0` và `log:2.0` |
| `configurations` | Ghi chú 1, 2 | `app` không biên dịch được với phụ thuộc `implementation` của `lib` |
| `conflicts` | Ghi chú 3 | Cây phụ thuộc trước và sau mỗi cách can thiệp |
| `platforms` | Ghi chú 4 | `platform` và `enforcedPlatform` cho kết quả khác nhau |

Bộ thư viện demo, mỗi thư viện là một dự án Maven nhỏ, cài bằng `mvn install`:

```text
demo.lib:log:1.0     không phụ thuộc gì
demo.lib:log:2.0     không phụ thuộc gì
demo.lib:a:1.0   ->  log:1.0
demo.lib:b:1.0   ->  log:2.0
demo.lib:c:1.0   ->  b:1.0
```

Build dùng bộ thư viện, chỉ lấy nhóm `demo.lib` từ `~/.m2`:

```kotlin
plugins { java }

repositories {
    mavenLocal { content { includeGroup("demo.lib") } }
    mavenCentral()
}

dependencies {
    implementation("demo.lib:a:1.0")
    implementation("demo.lib:c:1.0")
}
```

---

## 5.3 Lỗi thường gặp

| Thông báo | Nguyên nhân | Cách sửa |
|---|---|---|
| `Unresolved reference 'api'` | Dùng plugin `java` | Đổi sang `java-library` |
| `package ... does not exist` ở project dùng thư viện | Thư viện khai báo phụ thuộc bằng `implementation` | Khai báo trực tiếp ở project dùng, hoặc đổi sang `api` nếu kiểu lộ ra API |
| `Unresolved reference 'x' on receiver of type 'LibrariesForLibs'` | Sai alias trong catalog | Kiểm tra `libs.versions.toml`, dấu gạch ngang thành dấu chấm |
| Getter, constructor của Lombok không có | Thiếu `annotationProcessor` | Thêm cùng phiên bản vào `annotationProcessor` |
| Khai báo bản thấp hơn nhưng vẫn ra bản cao | Gradle chọn bản cao nhất | `strictly` hoặc `enforcedPlatform` |
| `NoSuchMethodError` lúc chạy | Bản thư viện được chọn khác bản đã biên dịch | `dependencyInsight` để tìm nguồn |
| `Conflict found for module` | Bật `failOnVersionConflict` | Quyết định phiên bản bằng constraint |
| `Did not resolve ... which is part of the dependency lock state` | Đổi phụ thuộc mà không cập nhật khóa | `--write-locks` |
| `Could not resolve ...:{strictly x}` | Khóa hoặc `strictly` xung đột với yêu cầu mới | Cập nhật khóa hoặc bỏ `strictly` |
| Build hôm nay khác hôm qua dù không sửa gì | Phiên bản động `+`, `latest.release` | Ghi phiên bản cố định hoặc bật locking |

---

## 5.4 Thử nhanh với dòng lệnh

```text
gradle dependencies --configuration compileClasspath
gradle dependencies --configuration runtimeClasspath
gradle :app:dependencies --configuration compileClasspath
gradle dependencyInsight --dependency log --configuration compileClasspath
gradle dependencies --write-locks
gradle buildEnvironment
```

---

## 5.5 Bài tập

1. **Classpath**: dự án có `implementation`, `compileOnly`, `runtimeOnly`, `testImplementation` mỗi loại một thư viện. Lập bảng thư viện nào có trong `compileClasspath`, `runtimeClasspath`, `testCompileClasspath`, `testRuntimeClasspath`, rồi kiểm tra bằng `gradle dependencies`.

2. **api và implementation**: tạo `lib` và `app` như ghi chú 1. Đổi Guava từ `api` sang `implementation` và đọc lỗi biên dịch của `app`. Giải thích vì sao Guava phải là `api`.

3. **Lombok và H2**: dùng `@Data` của Lombok và kết nối H2 qua `DriverManager` bằng chuỗi `jdbc:h2:mem:test`. Chọn đúng configuration, chứng minh H2 không có trong `compileClasspath` mà chương trình vẫn chạy.

4. **Version catalog**: chuyển mọi phụ thuộc của bài 2 vào `libs.versions.toml`, có một bundle và một plugin. Không còn chuỗi tọa độ nào trong `build.gradle.kts`.

5. **Đọc cây**: thêm `org.springframework.boot:spring-boot-starter-web` phiên bản cố định vào một dự án. Tìm trong cây một ví dụ của `->`, `(*)`, và giải thích một dòng `->` bằng `dependencyInsight`.

6. **Hạ phiên bản**: với bộ thư viện demo, chứng minh `implementation("demo.lib:log:1.0")` không hạ được phiên bản, rồi hạ bằng `strictly`. So sánh với kết quả của Maven cho cùng phụ thuộc.

7. **Vá bảo mật**: giả sử `log:1.0` có lỗ hổng. Dùng constraint có `because` để mọi đường dẫn đều dùng `2.0` mà không khai báo `log` làm phụ thuộc trực tiếp. Kiểm tra lý do trong `dependencyInsight`.

8. **Platform tự tạo**: tạo project `platform` bằng `java-platform` đặt phiên bản cho Guava và commons-lang3. Hai project khác dùng `platform(project(":platform"))` và khai báo thư viện không có phiên bản. Thử thêm `enforcedPlatform` và so sánh khi platform đặt bản thấp hơn.

9. **Locking**: dùng phiên bản động `33.+` cho Guava, bật locking, tạo file khóa. Đổi yêu cầu, xem lỗi, rồi cập nhật khóa. Giải thích vì sao file khóa phải được commit.

10. **Tìm bug**: build sau có năm vấn đề, hãy tìm và sửa:

```kotlin
// lib/build.gradle.kts
plugins { java }

dependencies {
    api("com.fasterxml.jackson.core:jackson-databind:2.+")
    implementation("com.mysql:mysql-connector-j:9.3.0")
    compileOnly("org.projectlombok:lombok:1.18.38")
    implementation("org.slf4j:slf4j-api:1.7.36")
}
```

Biết rằng `lib` là thư viện có method public trả về `JsonNode`, code không `import` lớp nào của MySQL, getter của Lombok không được sinh, thiếu repository, và đội muốn mọi máy build ra cùng một classpath.

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Các configuration, cách chúng gom thành classpath, so với scope Maven.
- `api` và `implementation`, khi nào dùng `compileOnly`, `runtimeOnly`, `annotationProcessor`.
- Version catalog: bốn mục, alias, bundle, plugin.
- Quy tắc bản cao nhất thắng, đọc cây, `dependencyInsight`, `strictly`, constraint, `exclude`.
- `platform`, `enforcedPlatform`, `java-platform`, phiên bản động và locking.
