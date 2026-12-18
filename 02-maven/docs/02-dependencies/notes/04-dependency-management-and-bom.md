# 4. dependencyManagement và BOM

## Mục lục

1. [dependencyManagement là gì](#41-dependencymanagement-là-gì)
2. [dependencies và dependencyManagement](#42-dependencies-và-dependencymanagement)
3. [Ép phiên bản phụ thuộc bắc cầu](#43-ép-phiên-bản-phụ-thuộc-bắc-cầu)
4. [BOM](#44-bom)
5. [Spring Boot và BOM](#45-spring-boot-và-bom)
6. [dependency:analyze](#46-dependencyanalyze)
7. [Cập nhật và bảo mật thư viện](#47-cập-nhật-và-bảo-mật-thư-viện)
8. [Câu hỏi ôn tập](#48-câu-hỏi-ôn-tập)

---

## 4.1 dependencyManagement là gì

`dependencyManagement` khai báo **phiên bản và cấu hình mặc định** cho thư viện, nhưng **không thêm** thư viện vào dự án:

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>com.fasterxml.jackson.core</groupId>
            <artifactId>jackson-databind</artifactId>
            <version>2.17.2</version>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <dependency>
        <groupId>com.fasterxml.jackson.core</groupId>
        <artifactId>jackson-databind</artifactId>
        <!-- không cần version: lấy từ dependencyManagement -->
    </dependency>
</dependencies>
```

Nó giống một **bảng tra phiên bản**: ai cần thư viện nào thì tự khai báo, phiên bản tra từ bảng.

---

## 4.2 dependencies và dependencyManagement

| | `dependencies` | `dependencyManagement` |
|---|---|---|
| Thêm thư viện vào classpath | **Có** | **Không** |
| Kế thừa sang module con | Có, module con **tự động** có thư viện | Có, module con chỉ nhận **phiên bản** |
| Ảnh hưởng phụ thuộc bắc cầu | Không | **Có**, ép phiên bản |
| Dùng nhiều ở | Mọi dự án | Parent POM, BOM |

Sai lầm hay gặp: khai báo trong `dependencyManagement` rồi thắc mắc vì sao code không `import` được. Phải khai báo thêm trong `dependencies`.

Có thể ghi đè: khai báo `version` trực tiếp trong `dependencies` sẽ thắng giá trị trong `dependencyManagement`. Nên hạn chế vì làm mất tác dụng quản lý tập trung.

---

## 4.3 Ép phiên bản phụ thuộc bắc cầu

`dependencyManagement` cũng áp dụng cho **phụ thuộc bắc cầu**. Kết quả đã chạy thử: `a:1.0` cần `log:1.0`, dự án khai báo `log:2.0` trong `dependencyManagement`:

```text
\- demo.lib:a:jar:1.0:compile
   \- demo.lib:log:jar:2.0:compile (version managed from 1.0)
```

Dự án **không** khai báo `log` trong `dependencies`, nhưng phiên bản bị ép thành `2.0`. Dòng `version managed from 1.0` hiện khi chạy `-Dverbose`.

Đây là cách chuẩn để:

- Giải quyết xung đột phiên bản, thay vì phụ thuộc vào thứ tự khai báo.
- Nâng bản vá bảo mật của một thư viện bắc cầu khi thư viện cha chưa kịp nâng.

---

## 4.4 BOM

**BOM**, Bill of Materials, là một POM `packaging` bằng `pom` chỉ chứa `dependencyManagement`: danh sách các phiên bản **đã được kiểm tra chạy tốt cùng nhau**.

Nhập BOM bằng scope `import`:

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.junit</groupId>
            <artifactId>junit-bom</artifactId>
            <version>5.11.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter-api</artifactId>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter-params</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>
```

BOM phổ biến:

| BOM | Quản lý |
|---|---|
| `org.junit:junit-bom` | Mọi module JUnit 5 |
| `com.fasterxml.jackson:jackson-bom` | Mọi module Jackson |
| `org.springframework:spring-framework-bom` | Mọi module Spring Framework |
| `org.springframework.boot:spring-boot-dependencies` | Hàng trăm thư viện trong hệ sinh thái Spring Boot |
| `org.springframework.cloud:spring-cloud-dependencies` | Spring Cloud |
| `org.testcontainers:testcontainers-bom` | Testcontainers |

Nhiều BOM cùng quản lý một thư viện thì BOM **khai báo trước** thắng. Phiên bản khai báo trực tiếp trong `dependencyManagement` của dự án luôn thắng mọi BOM.

---

## 4.5 Spring Boot và BOM

Hai cách dùng phiên bản của Spring Boot:

**Cách 1: kế thừa parent**, phổ biến nhất:

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.5.0</version>
</parent>
```

**Cách 2: nhập BOM**, khi dự án đã có parent riêng của công ty:

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-dependencies</artifactId>
            <version>3.5.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

| | Parent | BOM import |
|---|---|---|
| Quản lý phiên bản thư viện | Có | Có |
| Cấu hình plugin, encoding, `java.version` | Có | **Không**, tự cấu hình |
| Cho phép parent khác | Không, chỉ một parent | Có |

Với parent, đổi phiên bản một thư viện bằng property có sẵn:

```xml
<properties>
    <jackson-bom.version>2.18.1</jackson-bom.version>
</properties>
```

Tên property tra trong tài liệu Spring Boot, mục Dependency Versions. Cách này **không** hoạt động với BOM import, khi đó phải khai báo trực tiếp trong `dependencyManagement` **trước** BOM.

---

## 4.6 dependency:analyze

Tìm phụ thuộc khai báo thừa hoặc dùng mà không khai báo:

```text
mvn dependency:analyze
```

```text
[WARNING] Used undeclared dependencies found:
[WARNING]    org.junit.jupiter:junit-jupiter-api:jar:5.11.0:test
[WARNING] Unused declared dependencies found:
[WARNING]    org.junit.jupiter:junit-jupiter:jar:5.11.0:test
```

| Cảnh báo | Nghĩa | Nên làm |
|---|---|---|
| Used undeclared | Code dùng thư viện chỉ có nhờ bắc cầu | Khai báo trực tiếp, để không hỏng khi thư viện cha bỏ nó |
| Unused declared | Khai báo nhưng code không dùng | Xem xét xóa |

Công cụ phân tích bytecode nên có **báo nhầm**: thư viện chỉ dùng lúc chạy như JDBC driver, thư viện tổng hợp như `junit-jupiter`, starter của Spring Boot. Đọc kỹ trước khi xóa.

---

## 4.7 Cập nhật và bảo mật thư viện

**Tìm bản mới** bằng `versions-maven-plugin`:

```text
mvn versions:display-dependency-updates
mvn versions:display-plugin-updates
mvn versions:display-property-updates
```

**Lỗ hổng bảo mật**: thư viện cũ có thể chứa lỗ hổng đã công bố, CVE. Ví dụ nổi tiếng: Log4Shell trong `log4j-core` 2.14 năm 2021.

| Công cụ | Cách dùng |
|---|---|
| OWASP Dependency-Check | `mvn org.owasp:dependency-check-maven:check`, sinh báo cáo HTML |
| GitHub Dependabot | Tự mở pull request nâng phiên bản |
| Snyk, Renovate | Tương tự, tích hợp CI |
| IntelliJ | Gạch chân phụ thuộc có lỗ hổng trong `pom.xml` |

Thói quen tốt: kiểm tra cập nhật định kỳ, nâng bản PATCH thường xuyên, nâng bản MAJOR có kế hoạch và chạy đủ test.

---

## 4.8 Câu hỏi ôn tập

1. `dependencyManagement` khác `dependencies` thế nào?
2. Khai báo thư viện trong `dependencyManagement` mà không có trong `dependencies` thì code dùng được không?
3. Ép phiên bản một phụ thuộc bắc cầu bằng cách nào? Dòng `version managed from` nghĩa là gì?
4. BOM là gì? Nhập BOM cần `type` và `scope` gì?
5. Kể bốn BOM phổ biến.
6. Dùng Spring Boot qua parent và qua BOM khác nhau thế nào?
7. Đổi phiên bản Jackson trong dự án dùng `spring-boot-starter-parent` thế nào?
8. `dependency:analyze` báo gì? Vì sao không nên tin tuyệt đối?
9. Kiểm tra lỗ hổng bảo mật của thư viện bằng công cụ nào?
