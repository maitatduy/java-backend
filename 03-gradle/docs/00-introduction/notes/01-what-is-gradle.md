# 1. Gradle là gì

## Mục lục

1. [Gradle là gì](#11-gradle-là-gì)
2. [Ý tưởng cốt lõi: task](#12-ý-tưởng-cốt-lõi-task)
3. [Build script là code](#13-build-script-là-code)
4. [Vì sao Gradle nhanh](#14-vì-sao-gradle-nhanh)
5. [So sánh với Maven](#15-so-sánh-với-maven)
6. [Khi nào chọn Gradle](#16-khi-nào-chọn-gradle)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Gradle là gì

**Gradle** là build tool mã nguồn mở, ra đời năm 2008, dùng cho Java, Kotlin, Android, Groovy, Scala và cả C++. Nó làm cùng những việc như Maven:

- Tải thư viện từ Maven Central và các kho khác.
- Biên dịch, chạy test, đóng gói jar, war.
- Phát hành artifact lên kho.
- Build dự án nhiều module.

Gradle dùng **chung hệ sinh thái kho** với Maven: cùng tọa độ `groupId:artifactId:version`, cùng Maven Central. Thư viện bạn tìm thấy cho Maven đều dùng được trong Gradle.

Ai dùng Gradle:

| Lĩnh vực | Ví dụ |
|---|---|
| Android | **Build tool chính thức** của Android |
| Spring | Mã nguồn Spring Framework, Spring Boot build bằng Gradle |
| Spring Initializr | Cho chọn Gradle Kotlin, Gradle Groovy hoặc Maven |
| Dự án lớn | LinkedIn, Netflix, Gradle dùng cho dự án hàng trăm module |

---

## 1.2 Ý tưởng cốt lõi: task

Maven xoay quanh **lifecycle** cố định với các phase. Gradle xoay quanh **task**:

- **Task** là một đơn vị công việc: biên dịch, chạy test, đóng gói, chép file.
- Task có thể **phụ thuộc** task khác.
- Gradle xây **đồ thị task**, sắp thứ tự rồi chạy.

```text
build
├── assemble
│   ├── jar
│   │   └── classes
│   │       ├── compileJava
│   │       └── processResources
│   └── distZip, distTar
└── check
    └── test
        ├── classes
        └── testClasses
            └── compileTestJava
```

Gõ `gradle build` thì Gradle chạy `build` cùng mọi task mà `build` cần. Không có lifecycle cứng: plugin `java` tạo sẵn các task trên, nhưng bạn thêm, sửa, nối task tùy ý.

---

## 1.3 Build script là code

Maven cấu hình bằng XML. Gradle cấu hình bằng **code** viết trong một ngôn ngữ thật:

| DSL | File | Ngôn ngữ |
|---|---|---|
| **Kotlin DSL** | `build.gradle.kts` | Kotlin, mặc định từ Gradle 8.2 |
| Groovy DSL | `build.gradle` | Groovy, kiểu cũ, còn rất nhiều dự án dùng |

So sánh khai báo cùng một thư viện:

```xml
<!-- Maven -->
<dependency>
    <groupId>com.google.guava</groupId>
    <artifactId>guava</artifactId>
    <version>33.7.2-jre</version>
</dependency>
```

```kotlin
// Gradle Kotlin DSL
dependencies {
    implementation("com.google.guava:guava:33.7.2-jre")
}
```

Vì là code, build script viết được `if`, vòng lặp, hàm. Đây là sức mạnh nhưng cũng là rủi ro: build script phức tạp như code ứng dụng, khó đọc nếu viết tùy tiện. Gradle khuyên đưa logic phức tạp vào **plugin**, giữ build script khai báo đơn giản, xem phần 06.

Kotlin DSL được khuyên dùng vì IDE **gợi ý và kiểm tra kiểu**: gõ sai tên hàm, IntelliJ báo đỏ ngay, không phải đợi chạy build.

---

## 1.4 Vì sao Gradle nhanh

| Cơ chế | Ý nghĩa | Học ở |
|---|---|---|
| **Incremental build** | Task có đầu vào và đầu ra không đổi thì bỏ qua, in `UP-TO-DATE` | Phần 02 |
| **Gradle Daemon** | Tiến trình nền giữ JVM nóng giữa các lần build | Ghi chú 4 |
| **Build cache** | Lấy lại kết quả task từ lần build trước, kể cả máy khác | Phần 06 |
| **Configuration cache** | Lưu đồ thị task, lần sau bỏ qua giai đoạn cấu hình | Phần 06 |
| **Song song** | Chạy task của các project khác nhau cùng lúc | Phần 06 |

Kết quả thật trên dự án mẫu: lần build đầu mất hơn năm phút vì tải Gradle và thư viện. Lần thứ hai:

```text
BUILD SUCCESSFUL in 3s
7 actionable tasks: 7 up-to-date
Configuration cache entry reused.
```

---

## 1.5 So sánh với Maven

| | Maven | Gradle |
|---|---|---|
| Cấu hình | XML `pom.xml` | Kotlin hoặc Groovy `build.gradle.kts` |
| Mô hình | Lifecycle và phase cố định | Đồ thị task linh hoạt |
| Bỏ qua việc đã làm | Gần như không, `mvn package` biên dịch lại | Incremental build, build cache |
| Tiến trình | Mỗi lần một JVM mới | Daemon chạy nền |
| Phụ thuộc trùng phiên bản | Bản **gần nhất** thắng | Bản **cao nhất** thắng |
| Tách API và nội bộ | Không | `api` và `implementation` |
| Thư mục build | `target` | `build` |
| Wrapper | `mvnw` | `gradlew` |
| Kho cục bộ | `~/.m2/repository` | `~/.gradle/caches` |
| Độ khó | Dễ đọc, ít bất ngờ | Linh hoạt, dễ viết rối |

Cấu trúc thư mục `src/main/java`, `src/test/java`, `src/main/resources` **giống hệt** Maven. Chuyển dự án từ Maven sang Gradle không phải dời file mã nguồn.

---

## 1.6 Khi nào chọn Gradle

| Chọn Gradle | Chọn Maven |
|---|---|
| Android | Đội đã quen Maven, dự án ổn định |
| Dự án lớn nhiều module, build chậm | Dự án nhỏ, vừa, build đã đủ nhanh |
| Cần logic build tùy biến nhiều | Muốn cấu hình chuẩn, ít bất ngờ |
| Đội viết Kotlin | Công cụ, tài liệu nội bộ của công ty đã xoay quanh Maven |

Với backend Spring Boot, cả hai đều tốt. Biết cả hai là điều bình thường với lập trình viên Java: đọc được `pom.xml` và `build.gradle.kts` của dự án mới vào là đủ dùng.

---

## 1.7 Câu hỏi ôn tập

1. Gradle là gì? Gradle và Maven có dùng chung kho thư viện không?
2. Task là gì? Vẽ đồ thị task của `build` cho dự án Java.
3. Kotlin DSL và Groovy DSL khác nhau thế nào? Vì sao nên dùng Kotlin DSL?
4. Build script là code mang lại lợi ích và rủi ro gì?
5. Kể năm cơ chế giúp Gradle build nhanh.
6. Lập bảng so sánh Maven và Gradle.
7. Khi nào nên chọn Gradle, khi nào chọn Maven?
