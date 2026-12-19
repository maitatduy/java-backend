# 4. Platform và locking

## Mục lục

1. [Platform là gì](#41-platform-là-gì)
2. [Dùng BOM của Maven](#42-dùng-bom-của-maven)
3. [platform và enforcedPlatform](#43-platform-và-enforcedplatform)
4. [Tự tạo platform](#44-tự-tạo-platform)
5. [Phiên bản động](#45-phiên-bản-động)
6. [Dependency locking](#46-dependency-locking)
7. [Câu hỏi ôn tập](#47-câu-hỏi-ôn-tập)

---

## 4.1 Platform là gì

**Platform** là một bộ phiên bản đã được kiểm tra chạy tốt cùng nhau. Platform không chứa code, chỉ chứa constraint.

Ví dụ quen thuộc:

- `spring-boot-dependencies`: phiên bản của hàng trăm thư viện dùng với Spring Boot.
- `jackson-bom`: mọi module Jackson cùng một phiên bản.
- `junit-bom`: các module JUnit.

Trong thế giới Maven, platform gọi là **BOM**. Gradle đọc được BOM của Maven.

---

## 4.2 Dùng BOM của Maven

Thử nghiệm với `demo.lib:bom:1.0`, có `dependencyManagement` đặt `a:1.0` và `log:2.0`:

```kotlin
dependencies {
    implementation(platform("demo.lib:bom:1.0"))
    implementation("demo.lib:a")            // không ghi phiên bản
}
```

Kết quả thật:

```text
+--- demo.lib:bom:1.0
|    +--- demo.lib:a:1.0 (c)
|    \--- demo.lib:log:2.0 (c)
\--- demo.lib:a -> 1.0
     \--- demo.lib:log:1.0 -> 2.0
```

- `a` không có phiên bản, lấy `1.0` từ BOM.
- `log` bắc cầu được nâng lên `2.0` theo BOM.

Khác Maven: phiên bản trong BOM của Maven **thắng** phiên bản bắc cầu, kể cả khi thấp hơn. Với `platform` của Gradle, phiên bản trong BOM chỉ là một ứng viên tham gia quy tắc bản cao nhất thắng.

Ví dụ thực tế với JUnit, `gradle init` sinh ra:

```kotlin
dependencies {
    testImplementation(platform("org.junit:junit-bom:6.0.1"))
    testImplementation("org.junit.jupiter:junit-jupiter")
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
}
```

---

## 4.3 platform và enforcedPlatform

| | `platform(...)` | `enforcedPlatform(...)` |
|---|---|---|
| Phiên bản trong BOM | Gợi ý, tham gia bản cao nhất thắng | **Ép buộc**, kể cả hạ phiên bản |
| Giống Maven | Không hẳn | Giống `import` BOM của Maven |
| Dùng cho | Hầu hết trường hợp | Ứng dụng cuối cần đúng bộ phiên bản đã kiểm tra |

Thử nghiệm: platform tự tạo đặt `log:1.0`, còn `c` kéo theo `log:2.0`. Kết quả thật:

```text
platform(project(":platform"))           enforcedPlatform(project(":platform"))
+--- project ':platform'                 +--- project ':platform'
|    --- demo.lib:log:1.0 -> 2.0 (c)    |    --- demo.lib:log:1.0 (c)
--- demo.lib:c:1.0                      --- demo.lib:c:1.0
     --- demo.lib:b:1.0                      --- demo.lib:b:1.0
          --- demo.lib:log:2.0                    --- demo.lib:log:2.0 -> 1.0
```

Không dùng `enforcedPlatform` trong **thư viện** phát hành ra ngoài: người dùng thư viện sẽ bị ép theo, không nâng phiên bản được.

Với Spring Boot, có hai cách quản lý phiên bản:

```kotlin
// cách 1: plugin dependency-management, hành vi giống Maven
plugins {
    id("org.springframework.boot") version "3.5.0"
    id("io.spring.dependency-management") version "1.1.7"
}

// cách 2: platform có sẵn của Gradle
dependencies {
    implementation(platform(org.springframework.boot.gradle.plugin.SpringBootPlugin.BOM_COORDINATES))
}
```

Spring Initializr sinh cách 1. Học kỹ ở phần 04.

---

## 4.4 Tự tạo platform

Dự án nhiều project có thể tự tạo platform bằng plugin `java-platform`:

```kotlin
// platform/build.gradle.kts
plugins {
    `java-platform`
}

dependencies {
    constraints {
        api("com.google.guava:guava:33.7.2-jre")
        api("org.apache.commons:commons-lang3:3.17.0")
    }
}
```

```kotlin
// app/build.gradle.kts
dependencies {
    implementation(platform(project(":platform")))
    implementation("com.google.guava:guava")
}
```

So với version catalog:

| | Version catalog | `java-platform` |
|---|---|---|
| Bản chất | Danh sách khai báo cho người viết script | Constraint thật, tham gia giải quyết phiên bản |
| Ảnh hưởng thư viện bắc cầu | Không | Có |
| Phát hành ra ngoài | Được, nhưng ít dùng | Được, thành BOM |

Hai cách thường dùng kết hợp: catalog để gõ ngắn gọn, platform để ép phiên bản bắc cầu.

---

## 4.5 Phiên bản động

```kotlin
implementation("com.google.guava:guava:33.+")          // mọi bản 33.x mới nhất
implementation("com.google.guava:guava:latest.release")
implementation("com.google.guava:guava:[32.0,34.0)")   // khoảng
```

Phiên bản động làm build **không lặp lại được**: hôm nay và tuần sau có thể ra classpath khác nhau dù không ai sửa code. Tránh dùng trong dự án thật, hoặc dùng kèm locking.

---

## 4.6 Dependency locking

**Locking** ghi lại phiên bản đã giải quyết vào file, những lần build sau phải dùng đúng các phiên bản đó.

```kotlin
dependencyLocking {
    lockAllConfigurations()
}
```

Tạo file khóa:

```text
gradle dependencies --write-locks
```

Kết quả thật, file `gradle.lockfile` trong thư mục project:

```text
# This is a Gradle generated file for dependency locking.
# Manual edits can break the build and are not advised.
# This file is expected to be part of source control.
# To regenerate this file, run: ./gradlew :lib:dependencies --write-locks
com.google.errorprone:error_prone_annotations:2.50.0=compileClasspath,runtimeClasspath,...
com.h2database:h2:2.3.232=runtimeClasspath,testRuntimeClasspath
```

Đổi `h2` từ `2.3.232` lên `2.4.240` mà không cập nhật khóa, kết quả thật với `dependencyInsight`:

```text
com.h2database:h2:2.3.232 FAILED
      - By constraint: Dependency version enforced by Dependency Locking
      - Could not resolve com.h2database:h2:{strictly 2.3.232}.
          - Cannot find a version of 'com.h2database:h2' that satisfies the version constraints:
```

Khóa biến thành constraint `strictly`. Muốn nâng cấp thì chạy lại `--write-locks` và commit file khóa mới.

Bỏ một thư viện khỏi build mà không cập nhật khóa cũng lỗi. Kết quả thật khi bỏ `annotationProcessor` của Lombok:

```text
> Did not resolve 'org.projectlombok:lombok:1.18.38' which is part of the dependency lock state
```

Lưu ý: hạ yêu cầu xuống `2.3.230` thì **không** lỗi, kết quả thật là `2.3.230 -> 2.3.232`, vì yêu cầu `2.3.230` vẫn chấp nhận bản cao hơn.

| Nên khóa khi | Không cần khóa khi |
|---|---|
| Dùng phiên bản động | Mọi phiên bản đều cố định |
| Ứng dụng cần build lặp lại tuyệt đối | Dự án nhỏ, học tập |

---

## 4.7 Câu hỏi ôn tập

1. Platform là gì? Kể ba platform hay gặp.
2. Dùng BOM của Maven trong Gradle thế nào? Thư viện không ghi phiên bản lấy phiên bản từ đâu?
3. `platform` và `enforcedPlatform` khác nhau thế nào? Vì sao không dùng `enforcedPlatform` trong thư viện?
4. Hai cách quản lý phiên bản Spring Boot trong Gradle?
5. Version catalog và `java-platform` khác nhau thế nào?
6. Vì sao nên tránh phiên bản động?
7. Dependency locking hoạt động thế nào? Nâng phiên bản khi đã khóa phải làm gì?
