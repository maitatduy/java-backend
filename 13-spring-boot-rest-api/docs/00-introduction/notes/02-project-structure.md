# 2. Cấu trúc dự án

## Mục lục

1. [Tạo dự án bằng Spring Initializr](#21-tạo-dự-án-bằng-spring-initializr)
2. [pom.xml và parent](#22-pomxml-và-parent)
3. [Cây thư mục](#23-cây-thư-mục)
4. [Lớp main](#24-lớp-main)
5. [@SpringBootApplication gồm những gì](#25-springbootapplication-gồm-những-gì)
6. [Vị trí package quyết định bean nào được quét](#26-vị-trí-package-quyết-định-bean-nào-được-quét)
7. [Chia package theo tầng hay theo tính năng](#27-chia-package-theo-tầng-hay-theo-tính-năng)
8. [Endpoint đầu tiên](#28-endpoint-đầu-tiên)
9. [Câu hỏi ôn tập](#29-câu-hỏi-ôn-tập)

---

## 2.1 Tạo dự án bằng Spring Initializr

Cách nhanh nhất là dùng trang `start.spring.io`, hoặc mục New Project, Spring Boot trong IntelliJ. Các lựa chọn:

| Mục | Chọn | Ghi chú |
|---|---|---|
| Project | Maven | Gradle cũng được, xem module 03 |
| Language | Java | |
| Spring Boot | Bản 3.5 mới nhất | Tránh bản SNAPSHOT, M1, RC |
| Group | `com.backend` | Tên miền đảo ngược |
| Artifact | `spring-boot-rest-api` | Tên file jar |
| Package name | `com.backend.springbootrestapi` | Package gốc, xem mục 2.6 |
| Packaging | Jar | Không chọn War nếu không có lý do |
| Java | 17 | |
| Dependencies | Spring Web, Validation | Thêm sau cũng được |

Initializr sinh ra một file zip gồm `pom.xml`, lớp main, một lớp test, file `application.properties` trống và Maven wrapper `mvnw`.

---

## 2.2 pom.xml và parent

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.5.16</version>
    <relativePath/>
</parent>

<groupId>com.backend</groupId>
<artifactId>spring-boot-rest-api</artifactId>
<version>1.0-SNAPSHOT</version>

<properties>
    <java.version>17</java.version>
</properties>

<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>

<build>
    <plugins>
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
        </plugin>
    </plugins>
</build>
```

`spring-boot-starter-parent` làm ba việc:

1. **Quản lý phiên bản** của vài trăm thư viện qua `spring-boot-dependencies`. Bạn chỉ ghi phiên bản Spring Boot một lần ở parent.
2. Đặt sẵn cấu hình Maven: mã hóa UTF-8, `java.version`, giữ tên tham số khi biên dịch để `@PathVariable` không cần ghi tên.
3. Cấu hình sẵn plugin, trong đó `spring-boot-maven-plugin` đóng gói fat jar ở ghi chú 1.

Thiếu `spring-boot-maven-plugin` thì `mvn package` vẫn tạo jar, nhưng jar đó **không chạy được** bằng `java -jar`, vì không có thư viện bên trong và không có `Main-Class`.

Muốn đổi phiên bản một thư viện do Boot quản lý, ghi đè thuộc tính tương ứng, ví dụ `<jackson-bom.version>`. Chỉ làm vậy khi cần vá lỗi bảo mật gấp.

---

## 2.3 Cây thư mục

```text
spring-boot-rest-api/
├── pom.xml
├── mvnw, mvnw.cmd, .mvn/                 Maven wrapper
└── src/
    ├── main/
    │   ├── java/com/backend/springbootrestapi/
    │   │   └── RestApiApplication.java    lớp main
    │   └── resources/
    │       ├── application.properties      cấu hình
    │       ├── static/                     file tĩnh: html, css, js
    │       └── templates/                  template phía server, không dùng cho API
    └── test/java/com/backend/springbootrestapi/
        └── RestApiApplicationTests.java    kiểm tra context khởi động được
```

File trong `static` được phục vụ thẳng: `static/index.html` mở được tại `/index.html`. Với API thuần, thư mục này thường trống.

---

## 2.4 Lớp main

```java
package com.backend.springbootrestapi;

@SpringBootApplication
public class RestApiApplication {
    public static void main(String[] args) {
        SpringApplication.run(RestApiApplication.class, args);
    }
}
```

`SpringApplication.run` làm lần lượt:

1. Đọc cấu hình: `application.properties`, biến môi trường, tham số dòng lệnh.
2. Tạo `ApplicationContext` loại web.
3. Quét bean, áp dụng auto-configuration.
4. Khởi động Tomcat nhúng.
5. Gọi các bean `CommandLineRunner` và `ApplicationRunner` nếu có.

`run` trả về `ConfigurableApplicationContext`, chính là context bạn đã dùng ở module 12.

---

## 2.5 @SpringBootApplication gồm những gì

```java
@SpringBootConfiguration      // là một @Configuration
@EnableAutoConfiguration      // bật auto-configuration, ghi chú 3
@ComponentScan                // quét package của lớp này và mọi package con
public @interface SpringBootApplication { ... }
```

Vì là `@Configuration`, bạn có thể khai báo `@Bean` ngay trong lớp main. Dự án thật thường tách sang lớp cấu hình riêng cho gọn.

---

## 2.6 Vị trí package quyết định bean nào được quét

`@ComponentScan` không ghi gì thì quét **package của lớp main và các package con**. Thí nghiệm: lớp main ở `com.backend.springbootrestapi`, đặt một controller ở package khác:

```java
package com.backend.outside;      // không nằm dưới com.backend.springbootrestapi

@RestController
public class OutsideController {
    @GetMapping("/outside")
    public String outside() { return "outside"; }
}
```

Kết quả thật:

```text
> curl -i localhost:8080/outside
HTTP/1.1 404
{"timestamp":"...","status":404,"error":"Not Found","path":"/outside"}
```

Không có lỗi khi khởi động, không có cảnh báo. Controller đơn giản là không tồn tại. Đây là lỗi hay gặp nhất của người mới khi tạo package bằng tay.

```text
com.backend.springbootrestapi            ◄── lớp main ở đây
├── product      được quét
├── order        được quét
com.backend.outside                      không được quét
```

Cách sửa: chuyển lớp vào dưới package gốc. Đừng sửa bằng `@ComponentScan("com.backend")` trừ khi có lý do rõ ràng, vì phạm vi quét rộng dễ kéo nhầm bean của thư viện khác.

---

## 2.7 Chia package theo tầng hay theo tính năng

```text
Theo tầng                               Theo tính năng
springbootrestapi/                      springbootrestapi/
├── controller/                         ├── product/
│   ├── ProductController                │   ├── ProductController
│   └── OrderController                  │   ├── ProductService
├── service/                            │   ├── ProductRepository
│   ├── ProductService                   │   └── ProductResponse
│   └── OrderService                     └── order/
└── repository/                             ├── OrderController
    └── ...                                 └── ...
```

| | Theo tầng | Theo tính năng |
|---|---|---|
| Dễ hiểu lúc đầu | Có | Có |
| Sửa một tính năng | Mở nhiều package | Ở trong một package |
| Ẩn chi tiết | Mọi thứ phải `public` | Có thể để lớp nội bộ không `public` |
| Dự án lớn | Package phình to | Mỗi package vẫn nhỏ |

Dự án nhỏ và bài tập trong khóa học dùng kiểu nào cũng được. Dự án thật nên nghiêng về theo tính năng.

---

## 2.8 Endpoint đầu tiên

```java
package com.backend.springbootrestapi;

@RestController
public class HelloController {
    @GetMapping("/hello")
    public String hello() {
        return "Xin chào Spring Boot";
    }
}
```

Kết quả thật:

```text
> curl -i localhost:8080/hello
HTTP/1.1 200
Content-Type: text/plain;charset=UTF-8
Content-Length: 21

Xin chào Spring Boot
```

`Content-Length` là 21 byte dù chuỗi có 20 ký tự, vì chữ `à` chiếm hai byte trong UTF-8. Phần 01 trình bày chi tiết `@RestController` và các loại mapping.

---

## 2.9 Câu hỏi ôn tập

1. `spring-boot-starter-parent` làm những việc gì?
2. Bỏ `spring-boot-maven-plugin` khỏi `pom.xml` thì điều gì xảy ra với file jar?
3. `@SpringBootApplication` gồm ba annotation nào?
4. Controller đặt ở package `com.backend.outside` trong khi lớp main ở `com.backend.springbootrestapi`. Gọi endpoint của nó nhận được gì? Vì sao không có lỗi lúc khởi động?
5. So sánh chia package theo tầng và theo tính năng.
6. `SpringApplication.run` làm những bước nào?
