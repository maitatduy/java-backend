# 2. Phát hành thư viện

## Mục lục

1. [Plugin maven-publish](#21-plugin-maven-publish)
2. [Publication và repository](#22-publication-và-repository)
3. [Các task phát hành](#23-các-task-phát-hành)
4. [Những file được phát hành](#24-những-file-được-phát-hành)
5. [Snapshot và release](#25-snapshot-và-release)
6. [Thông tin đăng nhập](#26-thông-tin-đăng-nhập)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 Plugin maven-publish

Gradle dùng plugin `maven-publish` để đẩy thư viện lên kho kiểu Maven, tương đương `mvn deploy`.

```kotlin
plugins {
    `java-library`
    `maven-publish`
}
```

Chỉ thêm vào project thật sự là thư viện. Ứng dụng Spring Boot thường đóng gói rồi deploy, không phát hành vào kho.

---

## 2.2 Publication và repository

Hai khái niệm:

| Khái niệm | Nghĩa |
|---|---|
| Publication | **Cái gì** được phát hành: jar, pom, tên, phiên bản |
| Repository | Phát hành **đi đâu** |

```kotlin
java {
    withSourcesJar()
    withJavadocJar()
}

publishing {
    publications {
        create<MavenPublication>("maven") {
            from(components["java"])
            pom {
                name = "shop-common"
                description = "Kiểu dữ liệu dùng chung"
            }
        }
    }
    repositories {
        maven {
            name = "local"
            url = uri(rootProject.layout.buildDirectory.dir("repo"))
        }
    }
}
```

`from(components["java"])` lấy jar và danh sách phụ thuộc từ plugin `java`. `groupId`, `artifactId`, `version` mặc định lấy từ `group`, tên project, `version`.

Dùng một thư mục trong `build` làm repository để thử là cách an toàn: không đụng tới `~/.m2` hay kho của công ty.

---

## 2.3 Các task phát hành

Kết quả thật của `gradle tasks --group publishing`:

```text
generateMetadataFileForMavenPublication
generatePomFileForMavenPublication
publish
publishAllPublicationsToLocalRepository
publishMavenPublicationToLocalRepository
publishMavenPublicationToMavenLocal
publishToMavenLocal
```

Tên task ghép từ tên publication `Maven` và tên repository `Local`.

| Task | Tương đương Maven |
|---|---|
| `publishToMavenLocal` | `mvn install` |
| `publish` | `mvn deploy` |

`publishToMavenLocal` ghi vào `~/.m2/repository`, dùng khi một dự án Maven khác trên máy cần thư viện này.

---

## 2.4 Những file được phát hành

Kết quả thật sau `gradle publish` trên `shop`, bỏ các file checksum:

```text
build/repo/com/shop/shop-api/1.0.0-SNAPSHOT/maven-metadata.xml
build/repo/com/shop/shop-api/1.0.0-SNAPSHOT/shop-api-1.0.0-20261218.165241-1.jar
build/repo/com/shop/shop-api/1.0.0-SNAPSHOT/shop-api-1.0.0-20261218.165241-1.module
build/repo/com/shop/shop-api/1.0.0-SNAPSHOT/shop-api-1.0.0-20261218.165241-1.pom
build/repo/com/shop/shop-api/maven-metadata.xml
```

| File | Dùng bởi |
|---|---|
| `.jar` | Mọi công cụ |
| `.pom` | Maven, và Gradle khi không có `.module` |
| `.module` | Gradle Module Metadata, giữ thông tin Gradle như `api`, `implementation`, platform |
| `.md5`, `.sha1`, `.sha256`, `.sha512` | Kiểm tra tính toàn vẹn |

Phụ thuộc `api(project(":shop-common"))` trong pom sinh ra, kết quả thật:

```xml
<dependency>
  <groupId>com.shop</groupId>
  <artifactId>shop-common</artifactId>
  <version>1.0.0-SNAPSHOT</version>
  <scope>compile</scope>
</dependency>
```

Đổi sang `implementation(project(":shop-common"))`, pom sinh ra có `<scope>runtime</scope>`. Vậy `api` thành `compile`, `implementation` thành `runtime`: người dùng Maven biên dịch được với kiểu lộ ra API, nhưng không vô tình dùng thư viện bên trong.

---

## 2.5 Snapshot và release

| Phiên bản | Tên file | Phát hành lại |
|---|---|---|
| `1.0.0-SNAPSHOT` | Có timestamp: `shop-api-1.0.0-20261218.165241-1.jar` | Được, mỗi lần một timestamp mới |
| `1.0.0` | `shop-api-1.0.0.jar` | Kho công khai như Maven Central từ chối ghi đè |

Đổi phiên bản từ dòng lệnh khi phát hành: `gradle publish -Pversion=1.0.0`. Lưu ý: nếu build script gán `version = "1.0.0-SNAPSHOT"`, giá trị gán trong script **đè** lên `-P`. Kết quả thật:

```text
gradle :shop-api:properties -Pversion=1.0.0
version: 1.0.0-SNAPSHOT
```

Chuyển `version=1.0.0-SNAPSHOT` vào `gradle.properties` và bỏ dòng gán trong script. Chạy lại, kết quả thật: `shop-api-1.0.0.jar`, `shop-api-1.0.0.pom`, `shop-api-1.0.0.module`.

---

## 2.6 Thông tin đăng nhập

Không bao giờ ghi mật khẩu vào build script. Dùng `credentials(PasswordCredentials::class)`:

```kotlin
repositories {
    maven {
        name = "company"
        url = uri("https://nexus.company.com/repository/releases/")
        credentials(PasswordCredentials::class)
    }
}
```

Gradle tìm hai property ghép từ tên repository. Thiếu chúng, kết quả thật:

```text
Credentials required for this build could not be resolved.
> The following Gradle properties are missing for 'company' credentials:
    - companyUsername
    - companyPassword
```

Đặt chúng ở:

- `~/.gradle/gradle.properties` trên máy cá nhân, không commit.
- Biến môi trường `ORG_GRADLE_PROJECT_companyUsername`, `ORG_GRADLE_PROJECT_companyPassword` trên CI, lấy từ secret.

Thứ tự ưu tiên của property đã học ở phần 01.

---

## 2.7 Câu hỏi ôn tập

1. Publication và repository khác nhau thế nào?
2. `publishToMavenLocal` và `publish` tương đương lệnh Maven nào?
3. Tên task `publishMavenPublicationToLocalRepository` được ghép từ đâu?
4. File `.module` dùng để làm gì?
5. `api` và `implementation` thành scope gì trong pom? Vì sao?
6. Snapshot và release khác nhau thế nào về tên file và việc ghi đè?
7. Vì sao `-Pversion=1.0.0` có thể không có tác dụng? Sửa thế nào?
8. Cấu hình thông tin đăng nhập kho an toàn thế nào?
