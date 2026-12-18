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

Để tạo xung đột phiên bản một cách chủ động, tự viết vài thư viện nhỏ trong `theory/libs`, `install` chúng vào `~/.m2` với `groupId` là `demo.lib`, rồi dùng trong các dự án khác:

```text
02-maven/practice/
├── ...
├── 01-pom-basics/
└── 02-dependencies/
    ├── theory/
    │   ├── libs/
    │   │   ├── log-1.0/
    │   │   ├── log-2.0/
    │   │   ├── a/                    a:1.0 cần log:1.0
    │   │   ├── b/                    b:1.0 cần log:2.0
    │   │   └── c/                    c:1.0 cần b:1.0
    │   ├── first-dependency/
    │   ├── scope-demo/
    │   ├── mediation-demo/
    │   ├── exclusion-demo/
    │   └── bom-demo/
    └── exercises/
        ├── ex01-add-library/
        ├── ex02-wrong-coordinates/
        ├── ex03-scopes/
        ├── ex04-runtime-driver/
        ├── ex05-who-brings-it/
        ├── ex06-mediation/
        ├── ex07-exclusion/
        ├── ex08-bom/
        ├── ex09-analyze-and-update/
        └── ex10-find-bug/
```

---

## 5.2 Nội dung từng dự án

| Dự án | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `libs/*` | Ghi chú 3 | Thư viện rỗng chỉ có `pom.xml`, `install` lần lượt từ `log` tới `c` |
| `first-dependency` | Ghi chú 1 | `commons-lang3` trong code chính, JUnit trong test |
| `scope-demo` | Ghi chú 2 | Một thư viện cho mỗi scope, in classpath bằng `dependency:build-classpath` |
| `mediation-demo` | Ghi chú 3 | Đổi thứ tự `a`, `b`, thêm `c`, so sánh cây với `-Dverbose` |
| `exclusion-demo` | Ghi chú 3 | Loại `log` khỏi `a`, loại `spring-boot-starter-tomcat` khỏi starter web |
| `bom-demo` | Ghi chú 4 | Tự viết BOM nhỏ cho `demo.lib`, nhập bằng scope `import`, thêm `junit-bom` |

---

## 5.3 Lỗi thường gặp

| Thông báo | Nguyên nhân | Cách sửa |
|---|---|---|
| `Could not resolve dependencies ... was not found` | Sai tọa độ, phiên bản | Tra lại trên Maven Central |
| `... during a previous attempt ... cached` | Lỗi tải trước đó đã bị ghi nhớ | Sửa tọa độ rồi `mvn -U` |
| `package ... does not exist` | Chưa khai báo, scope `runtime` hoặc `test`, IDE chưa reload | Sửa scope, Reload Maven |
| `dependency.version ... is missing` | Không có phiên bản và không có `dependencyManagement` | Thêm phiên bản hoặc BOM |
| `NoClassDefFoundError` lúc chạy | Scope `provided` mà môi trường không có | Đổi về `compile` |
| `NoSuchMethodError` | Xung đột phiên bản | `dependency:tree -Dverbose`, ép bằng `dependencyManagement` |
| `No suitable driver` | JDBC driver sai scope hoặc thiếu | Scope `runtime` |
| Fat jar chứa JUnit | JUnit để scope `compile` | Scope `test` |
| Không `import` được dù đã khai báo | Chỉ khai báo trong `dependencyManagement` | Khai báo thêm trong `dependencies` |
| `'dependencies.dependency.scope' for ... must be one of [provided, compile, runtime, test, system]` | Dùng `import` ngoài `dependencyManagement` | Đưa vào `dependencyManagement` với `type` là `pom` |

---

## 5.4 Thử nhanh với dòng lệnh

```text
mvn dependency:tree
mvn dependency:tree -Dverbose
mvn dependency:tree -Dincludes=demo.lib:log
mvn dependency:tree -Dscope=compile
mvn dependency:list
mvn dependency:build-classpath
mvn dependency:analyze
mvn dependency:sources
mvn versions:display-dependency-updates
mvn -U compile
```

Với mỗi lệnh, đoán trước kết quả. Đặc biệt với `mediation-demo`, đoán bản `log` nào được chọn trước khi chạy `dependency:tree`.

---

## 5.5 Bài tập

1. **Thêm thư viện**: tìm trên Maven Central và thêm `jackson-databind`. Viết code chuyển một object thành JSON. Đếm số thư viện bắc cầu được kéo về.

2. **Sai tọa độ**: cố ý ghi sai phiên bản, build, đọc lỗi. Sửa lại nhưng không dùng `-U`, quan sát thông báo `cached`. Sau đó dùng `-U`.

3. **Scope**: dự án có `commons-lang3` scope `compile`, `lombok` scope `provided`, `h2` scope `runtime`, `junit-jupiter` scope `test`. Dùng `dependency:build-classpath` với `-DincludeScope=compile`, `runtime`, `test` để chứng minh bảng scope và classpath.

4. **JDBC driver**: viết code kết nối H2 qua `DriverManager` chỉ dùng `java.sql`. Thử driver ở scope `test`, `runtime`, `compile`, ghi lại kết quả biên dịch và chạy.

5. **Ai kéo vào**: trong một dự án Spring Boot web, tìm xem ai kéo `snakeyaml`, `jackson-core`, `tomcat-embed-core` vào bằng `-Dincludes`.

6. **Mediation**: với các thư viện `demo.lib`, dựng ba tình huống: khai báo trước thắng, gần hơn thắng, khai báo trực tiếp thắng. Ghi lại cây và giải thích.

7. **Exclusion**: trong dự án Spring Boot web, loại Tomcat và thêm `spring-boot-starter-jetty`. Chứng minh bằng log khởi động và `dependency:tree`.

8. **BOM**: viết BOM `demo.lib:bom` quản lý `log:2.0`, nhập vào dự án dùng `a`. Sau đó khai báo `log:1.0` trực tiếp trong `dependencyManagement` của dự án và quan sát bản nào thắng.

9. **Phân tích và cập nhật**: chạy `dependency:analyze` và `versions:display-dependency-updates` trên một dự án. Giải thích từng cảnh báo, chỉ ra cảnh báo nào là báo nhầm.

10. **Tìm bug**: `pom.xml` sau có sáu vấn đề, hãy tìm và sửa:

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-dependencies</artifactId>
            <version>3.5.0</version>
        </dependency>
    </dependencies>
</dependencyManagement>
<dependencies>
    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter</artifactId>
        <version>5.11.0</version>
    </dependency>
    <dependency>
        <groupId>com.mysql</groupId>
        <artifactId>mysql-connector-j</artifactId>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>jakarta.servlet</groupId>
        <artifactId>jakarta.servlet-api</artifactId>
        <version>6.0.0</version>
    </dependency>
    <dependency>
        <groupId>com.vendor</groupId>
        <artifactId>legacy-sdk</artifactId>
        <version>1.0</version>
        <scope>system</scope>
        <systemPath>C:/Users/an/Downloads/legacy-sdk.jar</systemPath>
    </dependency>
    <dependency>
        <groupId>org.apache.commons</groupId>
        <artifactId>commons-lang3</artifactId>
        <version>[3.0,4.0)</version>
    </dependency>
</dependencies>
```

Biết rằng dự án được đóng gói thành fat jar Spring Boot chạy độc lập.

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Khai báo phụ thuộc, tìm tọa độ, các bước Maven giải quyết phụ thuộc, lỗi tải đã bị cache.
- Sáu scope, bảng scope và classpath, scope nào truyền qua phụ thuộc bắc cầu.
- Đọc `dependency:tree`, nearest wins, khai báo trước thắng, `-Dverbose`, `-Dincludes`.
- `exclusions` và `optional`, lỗi lúc chạy do xung đột phiên bản.
- `dependencyManagement`, BOM, Spring Boot parent và BOM.
- `dependency:analyze`, `versions`, kiểm tra lỗ hổng bảo mật.
