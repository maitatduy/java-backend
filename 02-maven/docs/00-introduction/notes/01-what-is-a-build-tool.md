# 1. Build tool là gì

## Mục lục

1. [Build thủ công bằng javac](#11-build-thủ-công-bằng-javac)
2. [Vấn đề quản lý thư viện](#12-vấn-đề-quản-lý-thư-viện)
3. [Build tool làm gì](#13-build-tool-làm-gì)
4. [Maven là gì](#14-maven-là-gì)
5. [Ba ý tưởng cốt lõi của Maven](#15-ba-ý-tưởng-cốt-lõi-của-maven)
6. [So sánh Ant, Maven, Gradle](#16-so-sánh-ant-maven-gradle)
7. [Maven trong hệ sinh thái backend](#17-maven-trong-hệ-sinh-thái-backend)
8. [Câu hỏi ôn tập](#18-câu-hỏi-ôn-tập)

---

## 1.1 Build thủ công bằng javac

Ở phần Java Core, một chương trình nhỏ được build bằng tay:

```text
javac -d out src/com/backend/App.java
java -cp out com.backend.App
jar cfe app.jar com.backend.App -C out .
```

Với vài file thì ổn. Một dự án thật có hàng trăm file, chục thư viện, bộ test, nhiều môi trường:

```text
javac -d out -cp "lib/spring-core-6.2.jar;lib/spring-context-6.2.jar;lib/jackson-databind-2.17.jar;lib/jackson-core-2.17.jar;..." $(find src -name "*.java")
javac -d test-out -cp "out;lib/junit-jupiter-api-5.11.jar;..." $(find test -name "*.java")
java -cp "test-out;out;lib/*" org.junit.platform.console.ConsoleLauncher --scan-classpath
jar ...
```

Vấn đề:

| Vấn đề | Hậu quả |
|---|---|
| Lệnh dài, dễ sai | Mỗi người build ra kết quả khác nhau |
| Dấu phân cách classpath khác nhau | `;` trên Windows, `:` trên Linux, script không chạy chéo được |
| Phải nhớ thứ tự: biên dịch, test, đóng gói | Quên chạy test trước khi đóng gói |
| Mỗi dự án tự đặt thư mục theo ý mình | Người mới phải đọc script mới hiểu dự án |

---

## 1.2 Vấn đề quản lý thư viện

Dự án dùng thư viện `jackson-databind`. Cách thủ công:

1. Lên mạng tìm file `jackson-databind-2.17.2.jar`, tải về thư mục `lib`.
2. Chạy thử thì lỗi `NoClassDefFoundError`: `jackson-databind` cần thêm `jackson-core` và `jackson-annotations`.
3. Tải tiếp hai file đó, đúng phiên bản tương thích.
4. Thêm thư viện thứ hai cũng cần `jackson-core` nhưng phiên bản khác. Giữ bản nào?
5. Commit cả thư mục `lib` hàng trăm MB vào git.

Thư viện mà thư viện của bạn cần gọi là **phụ thuộc bắc cầu**, transitive dependency. Một dự án Spring Boot khai báo khoảng 10 thư viện nhưng thực tế kéo về hơn 100 file jar.

Đây là việc **không ai nên làm bằng tay**.

---

## 1.3 Build tool làm gì

**Build tool** tự động hóa toàn bộ quá trình biến mã nguồn thành sản phẩm chạy được:

```text
mã nguồn  ->  tải thư viện  ->  biên dịch  ->  chạy test  ->  đóng gói  ->  cài đặt, phát hành
```

| Việc | Ví dụ |
|---|---|
| Quản lý phụ thuộc | Tải thư viện và mọi thư viện bắc cầu, chọn phiên bản |
| Biên dịch | Gọi `javac` với classpath đúng |
| Chạy test | Chạy JUnit, dừng build nếu test hỏng |
| Đóng gói | Tạo `.jar`, `.war`, fat jar chứa cả thư viện |
| Phát hành | Đẩy artifact lên kho chung cho dự án khác dùng |
| Chuẩn hóa | Mọi người, mọi máy, máy CI build ra cùng một kết quả |

---

## 1.4 Maven là gì

**Apache Maven** là build tool và công cụ quản lý dự án cho Java, ra đời năm 2004 thuộc Apache Software Foundation.

Toàn bộ thông tin dự án nằm trong một file XML là **`pom.xml`**, Project Object Model:

```xml
<project>
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.backend</groupId>
    <artifactId>demo</artifactId>
    <version>1.0-SNAPSHOT</version>

    <dependencies>
        <dependency>
            <groupId>org.apache.commons</groupId>
            <artifactId>commons-lang3</artifactId>
            <version>3.14.0</version>
        </dependency>
    </dependencies>
</project>
```

Rồi chỉ cần một lệnh:

```text
mvn package
```

Maven tự tải thư viện, biên dịch, chạy test, đóng gói thành `target/demo-1.0-SNAPSHOT.jar`.

Phiên bản: dòng **Maven 3.9** là ổn định, được dùng rộng rãi. Maven 4 đang được phát triển, vẫn đọc được `pom.xml` kiểu 4.0.0. Tài liệu này dùng Maven 3.9.9 với Java 17.

---

## 1.5 Ba ý tưởng cốt lõi của Maven

**1. Convention over configuration**, quy ước hơn cấu hình: dự án đặt code đúng chỗ quy ước thì không cần cấu hình gì.

```text
src/main/java        code chính
src/test/java        code test
target               kết quả build
```

**2. Mô tả dự án, không viết kịch bản**: `pom.xml` nói dự án **là gì**, có những phụ thuộc gì. Maven tự biết **làm thế nào** để build. Ngược với Ant, phải viết từng bước.

**3. Mọi thứ là plugin, chạy theo vòng đời**: biên dịch là việc của `maven-compiler-plugin`, test là của `maven-surefire-plugin`. Các plugin được gắn vào các **phase** của **vòng đời build**:

```text
validate -> compile -> test -> package -> verify -> install -> deploy
```

Gọi `mvn package` thì Maven chạy mọi phase từ đầu tới `package`. Xem chi tiết ở phần 04-build-lifecycle.

---

## 1.6 So sánh Ant, Maven, Gradle

| | Ant | Maven | Gradle |
|---|---|---|---|
| Ra đời | 2000 | 2004 | 2012 |
| File cấu hình | `build.xml` | `pom.xml` | `build.gradle`, `build.gradle.kts` |
| Kiểu | Kịch bản từng bước | Khai báo, theo quy ước | Khai báo kèm code Groovy hoặc Kotlin |
| Quản lý phụ thuộc | Không có sẵn, cần Ivy | Có sẵn | Có sẵn, dùng chung kho Maven |
| Tốc độ | Tùy script | Trung bình | Nhanh: build cache, incremental |
| Linh hoạt | Rất cao | Thấp hơn, khó làm việc lạ | Rất cao |
| Dễ đọc, dễ đoán | Thấp | **Cao**, mọi dự án giống nhau | Trung bình |
| Dùng nhiều ở | Dự án cũ | **Backend Java doanh nghiệp, Spring** | Android, dự án lớn cần tốc độ |

Kết luận thực tế:

- Ant gần như không còn dùng cho dự án mới.
- Maven và Gradle đều phổ biến cho backend. Spring Initializr cho chọn cả hai.
- Học Maven trước vì: quy ước rõ, file dễ đọc, và Gradle cũng dùng chung **kho Maven** và cách đặt tọa độ `groupId:artifactId:version`.

---

## 1.7 Maven trong hệ sinh thái backend

Maven xuất hiện ở khắp nơi trong lộ trình backend:

| Ở đâu | Maven làm gì |
|---|---|
| Spring Boot | `spring-boot-starter-parent` quản lý phiên bản hàng trăm thư viện, plugin đóng gói jar chạy được |
| IntelliJ IDEA, VS Code | Đọc `pom.xml` để tự cấu hình dự án, classpath, thư mục nguồn |
| Kiểm thử | Chạy JUnit trong `mvn test`, báo cáo kết quả |
| CI như Jenkins, GitHub Actions | Chỉ cần chạy `mvn verify` |
| Docker | Image build bằng `mvn package` rồi chép jar vào |
| Microservices | Multi-module: nhiều service dùng chung module thư viện |

**Maven Central** là kho thư viện công khai lớn nhất của Java, chứa hàng triệu artifact. Khi bạn khai báo phụ thuộc, Maven mặc định tải từ đây.

---

## 1.8 Câu hỏi ôn tập

1. Build thủ công bằng `javac` và `jar` gặp những vấn đề gì khi dự án lớn?
2. Phụ thuộc bắc cầu là gì? Vì sao quản lý bằng tay rất khó?
3. Build tool tự động hóa những việc gì?
4. `pom.xml` là viết tắt của gì? Nó mô tả điều gì?
5. Giải thích "convention over configuration" bằng ví dụ thư mục.
6. Khác biệt chính giữa Ant, Maven và Gradle là gì?
7. Maven Central là gì?
