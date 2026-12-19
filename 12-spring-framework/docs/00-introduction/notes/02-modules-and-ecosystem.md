# 2. Module và hệ sinh thái

## Mục lục

1. [Spring chia thành nhiều module](#21-spring-chia-thành-nhiều-module)
2. [Nhóm Core Container](#22-nhóm-core-container)
3. [AOP, dữ liệu và web](#23-aop-dữ-liệu-và-web)
4. [Chọn phụ thuộc cho module này](#24-chọn-phụ-thuộc-cho-module-này)
5. [Spring Framework và Spring Boot](#25-spring-framework-và-spring-boot)
6. [Các dự án khác trong hệ sinh thái](#26-các-dự-án-khác-trong-hệ-sinh-thái)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 Spring chia thành nhiều module

Spring Framework không phải một file jar duy nhất. Nó được chia thành nhiều module, mỗi module là một artifact Maven riêng. Bạn chỉ thêm những module mình cần.

```text
spring-core       tiện ích nền tảng, xử lý resource, kiểu dữ liệu
spring-beans      BeanFactory, định nghĩa bean, tiêm phụ thuộc
spring-context    ApplicationContext, annotation, sự kiện, i18n
spring-expression ngôn ngữ biểu thức SpEL
spring-aop        proxy và AOP dựa trên proxy
spring-aspects    tích hợp annotation AspectJ
spring-jdbc       JdbcTemplate
spring-tx         quản lý transaction
spring-orm        tích hợp JPA, Hibernate
spring-web        nền tảng web, client HTTP
spring-webmvc     Spring MVC, controller
spring-webflux    web reactive
spring-test       hỗ trợ test với context
```

---

## 2.2 Nhóm Core Container

Bốn module tạo thành phần lõi, phần còn lại đều xây trên chúng:

| Module | Chứa gì |
|---|---|
| `spring-core` | Các tiện ích dùng chung, abstraction `Resource`, chuyển đổi kiểu |
| `spring-beans` | `BeanFactory`, `BeanDefinition`, cơ chế tiêm phụ thuộc |
| `spring-context` | `ApplicationContext`, `@Component`, `@Configuration`, sự kiện, `Environment` |
| `spring-expression` | SpEL, dùng trong `@Value("#{...}")` |

Khi khai báo `spring-context` trong Maven, ba module còn lại cùng `spring-aop` sẽ được kéo về tự động nhờ **phụ thuộc bắc cầu**. Đó là lý do một dòng phụ thuộc là đủ để bắt đầu.

---

## 2.3 AOP, dữ liệu và web

**Nhóm AOP:**

- `spring-aop` cung cấp cơ chế proxy. Nó đã có sẵn trong `spring-context`.
- `spring-aspects` mang theo thư viện `aspectjweaver`, cần khi bạn viết aspect bằng `@Aspect`, `@Before`, `@Around`.

**Nhóm truy cập dữ liệu:**

- `spring-jdbc` với `JdbcTemplate` giúp viết SQL mà không phải tự mở, đóng connection.
- `spring-tx` cung cấp `@Transactional`.
- `spring-orm` tích hợp với JPA và Hibernate.

**Nhóm web:**

- `spring-webmvc` là Spring MVC, mô hình mỗi request một thread.
- `spring-webflux` là mô hình reactive, không chặn thread.

Các nhóm dữ liệu và web sẽ được học ở những module sau của lộ trình.

---

## 2.4 Chọn phụ thuộc cho module này

Module 12-spring-framework chỉ cần ba phụ thuộc:

```xml
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-context</artifactId>
    <version>${spring.version}</version>
</dependency>
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-aspects</artifactId>
    <version>${spring.version}</version>
</dependency>
<dependency>
    <groupId>jakarta.annotation</groupId>
    <artifactId>jakarta.annotation-api</artifactId>
    <version>2.1.1</version>
</dependency>
```

| Phụ thuộc | Dùng cho |
|---|---|
| `spring-context` | Container, annotation, `Environment` |
| `spring-aspects` | Phần 05 về AOP |
| `jakarta.annotation-api` | `@PostConstruct`, `@PreDestroy` ở phần 03 |

Mọi module Spring phải **cùng một phiên bản**. Đặt phiên bản vào property `spring.version` để sửa một chỗ là đủ. Trộn `spring-context` 6.2 với `spring-aop` 6.0 có thể gây `NoSuchMethodError` lúc chạy.

---

## 2.5 Spring Framework và Spring Boot

| | Spring Framework | Spring Boot |
|---|---|---|
| Vai trò | Nền tảng: container, AOP, web, dữ liệu | Lớp xây trên Spring Framework |
| Cấu hình | Tự khai báo bean, tự chọn phụ thuộc | Tự cấu hình dựa trên thư viện có trong classpath |
| Phụ thuộc | Từng module riêng | Các gói `starter` gom sẵn |
| Server | Tự triển khai lên Tomcat | Nhúng sẵn Tomcat, chạy bằng `java -jar` |
| File cấu hình | Tự nạp bằng `@PropertySource` | Tự nạp `application.properties` |

Spring Boot không thay thế Spring Framework. Mọi bean, `@Autowired`, `@Transactional` trong ứng dụng Spring Boot vẫn do Spring Framework xử lý. Boot chỉ tự động khai báo hộ bạn rất nhiều bean.

Vì vậy, khi một ứng dụng Spring Boot gặp lỗi kiểu `NoUniqueBeanDefinitionException` hoặc `@Transactional` không chạy, kiến thức để sửa nằm ở Spring Framework, chính là nội dung của module này.

---

## 2.6 Các dự án khác trong hệ sinh thái

| Dự án | Dùng để |
|---|---|
| Spring Boot | Tạo ứng dụng chạy được ngay với cấu hình tự động |
| Spring Data | Tạo repository từ interface, hỗ trợ JPA, MongoDB, Redis |
| Spring Security | Xác thực, phân quyền |
| Spring Cloud | Microservice: cấu hình tập trung, service discovery, gateway |
| Spring Batch | Xử lý dữ liệu theo lô |
| Spring Kafka, Spring AMQP | Làm việc với hàng đợi tin nhắn |

Tất cả đều dùng chung IoC container của Spring Framework.

---

## 2.7 Câu hỏi ôn tập

1. Kể tên bốn module của nhóm Core Container và vai trò của từng module.
2. Vì sao chỉ cần khai báo `spring-context` là đủ để dùng container?
3. Khi nào cần thêm `spring-aspects`?
4. Vì sao mọi module Spring phải cùng phiên bản?
5. Spring Boot làm thêm những gì so với Spring Framework?
6. Một ứng dụng Spring Boot có còn dùng `ApplicationContext` không?
