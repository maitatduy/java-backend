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
├── 05-multi-project/
├── 06-build-performance/
└── 07-migration-and-publishing/
    ├── theory/
    │   ├── shop-maven/              bản gốc Maven, giữ để so sánh
    │   ├── shop-gradle/             kết quả gradle init đã sửa
    │   │   ├── .gitattributes
    │   │   └── .github/workflows/build.yml
    │   └── migration-notes.md       danh sách những gì đã sửa sau gradle init
    └── exercises/
        ├── ex01-init-from-pom/
        ├── ex02-fix-java-version/
        ├── ex03-resource-filtering/
        ├── ex04-api-to-implementation/
        ├── ex05-publish-local/
        ├── ex06-release-version/
        ├── ex07-credentials/
        ├── ex08-ci-workflow/
        ├── ex09-read-errors/
        └── ex10-find-bug/
```

---

## 5.2 Nội dung từng dự án

| Dự án | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `shop-maven` | Ghi chú 1 | Dự án Maven có filtering, `maven.compiler.release`, nhiều module |
| `shop-gradle` | Ghi chú 1 đến 3 | Toolchain 17, filtering đúng, `implementation`, publish vào `build/repo`, workflow CI |
| `migration-notes.md` | Ghi chú 1 | Bảng: phần của pom, gradle init sinh gì, đã sửa thế nào |

So sánh hai bản sau khi chuyển:

```text
unzip -l shop-maven/shop-api/target/shop-api-1.0.0-SNAPSHOT.jar
unzip -l shop-gradle/shop-api/build/libs/shop-api-1.0.0-SNAPSHOT.jar
javap -v .../Money.class | grep major
```

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `records are not supported in -source 8` sau khi chuyển | Gradle init sinh `VERSION_1_8` | Toolchain 17 |
| File properties còn `${app.env}` | Mất resource filtering | `processResources` với `filter` |
| `Missing property (app) for Groovy template expansion` | Dùng `expand` với tên có dấu chấm | Dùng `filter` thay thế |
| `-Pversion=1.0.0` không có tác dụng | Script gán `version` đè lên | Chuyển `version` vào `gradle.properties` |
| `The following Gradle properties are missing for 'company' credentials` | Thiếu `companyUsername`, `companyPassword` | `~/.gradle/gradle.properties` hoặc `ORG_GRADLE_PROJECT_` |
| CI báo không chạy được `./gradlew` | Mode `100644` | `git update-index --chmod=+x gradlew` |
| CI lỗi lạ khi chạy `gradlew` trên Linux | Xuống dòng CRLF | `.gitattributes` với `/gradlew text eol=lf` |
| `No cached version ... available for offline mode` | `--offline` khi chưa tải thư viện | Chạy một lần có mạng |
| Lỗi đầu tiên nhắc configuration cache | Lỗi thật nằm ở tầng `>` bên trong | Đọc tới dòng trong cùng |

---

## 5.4 Thử nhanh với dòng lệnh

```text
gradle init --type pom --dsl kotlin
./gradlew tasks --group publishing
./gradlew publish
./gradlew publish -Pversion=1.0.0
./gradlew :shop-api:generatePomFileForMavenPublication
./gradlew build -m
./gradlew help --warning-mode all
./gradlew wrapper --gradle-version 9.9.4
git ls-files -s gradlew
```

---

## 5.5 Bài tập

1. **Chuyển đổi**: chạy `gradle init --type pom` trên dự án Maven nhiều module ở module 02. Vẽ bảng ánh xạ từ pom sang từng file Gradle sinh ra.

2. **Phiên bản Java**: kiểm tra phiên bản bytecode sau khi chuyển bằng `javap`. Thêm một `record` để chứng minh lỗi, rồi sửa bằng toolchain.

3. **Resource filtering**: tạo `app.properties` có `${app.env}` và `${project.version}`. Chứng minh Gradle init làm mất filtering, rồi sửa bằng `filter`. Thử `expand` để thấy lỗi.

4. **api và implementation**: đổi phụ thuộc giữa module từ `api` sang `implementation`. Xem pom sinh ra đổi scope thế nào.

5. **Phát hành cục bộ**: cấu hình repository trỏ tới `build/repo`, chạy `publish`. Liệt kê mọi file sinh ra và giải thích từng loại.

6. **Phiên bản release**: chứng minh `-Pversion=1.0.0` bị script đè. Sửa để phát hành được `1.0.0`, so sánh tên file với bản snapshot.

7. **Thông tin đăng nhập**: thêm repository `company` với `credentials(PasswordCredentials::class)`. Đọc lỗi khi thiếu, rồi truyền bằng biến môi trường `ORG_GRADLE_PROJECT_`.

8. **CI**: viết workflow GitHub Actions cho dự án đã chuyển. Thêm `.gitattributes`, sửa mode của `gradlew`. Đẩy lên một repo thử nghiệm của bạn và đọc log.

9. **Đọc lỗi**: tạo năm lỗi khác nhau: sai tên thư viện, chạy offline, thiếu repository, thiếu credentials, lỗi biên dịch. Với mỗi lỗi, chỉ ra dòng nguyên nhân thật.

10. **Tìm bug**: build sau vừa được chuyển từ Maven, có năm vấn đề, hãy tìm và sửa:

```kotlin
plugins {
    `java-library`
    `maven-publish`
}
repositories {
    mavenLocal()
    mavenCentral()
}
version = "2.0.0-SNAPSHOT"
java.sourceCompatibility = JavaVersion.VERSION_1_8
dependencies {
    api("com.google.guava:guava:33.4.0-jre")
}
publishing {
    publications.create<MavenPublication>("maven") { from(components["java"]) }
    repositories {
        maven {
            url = uri("https://nexus.company.com/repository/releases/")
            credentials { username = "admin"; password = "admin123" }
        }
    }
}
tasks.processResources { expand("app.env" to "prod") }
```

Biết rằng: dự án dùng Java 17, Guava chỉ dùng bên trong, CI phát hành bằng `-Pversion=2.0.0`, và file `app.properties` dùng `${app.env}`.

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- `gradle init --type pom` sinh ra gì, chuyển scope thế nào, chuyển sai và làm mất gì.
- Sửa phiên bản Java, resource filtering, `api` sau khi chuyển.
- `maven-publish`: publication, repository, task, file `.module`, snapshot và release, credentials.
- CI: wrapper trên Linux, workflow mẫu, cache, báo cáo test.
- Đọc lỗi nhiều tầng, các cờ chẩn đoán, nâng phiên bản Gradle, danh sách thực hành tốt.
