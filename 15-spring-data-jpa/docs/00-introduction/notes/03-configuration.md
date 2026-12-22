# 3. Cấu hình

## Mục lục

1. [Thêm starter](#31-thêm-starter)
2. [Các bean có sẵn](#32-các-bean-có-sẵn)
3. [ddl-auto](#33-ddl-auto)
4. [data.sql chạy trước hay sau Hibernate](#34-datasql-chạy-trước-hay-sau-hibernate)
5. [Xem câu SQL](#35-xem-câu-sql)
6. [open-in-view](#36-open-in-view)
7. [Câu hỏi ôn tập](#37-câu-hỏi-ôn-tập)

---

## 3.1 Thêm starter

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <scope>runtime</scope>
</dependency>
```

Starter kéo theo Hibernate ORM, Spring Data JPA, và `spring-boot-starter-jdbc` với HikariCP. Mọi thứ của Module 14 vẫn có: `DataSource`, `JdbcClient`, `JdbcTemplate`.

---

## 3.2 Các bean có sẵn

Kết quả thật:

| Bean | Lớp |
|---|---|
| `entityManagerFactory` | Một proxy JDK bọc `SessionFactory` của Hibernate |
| `transactionManager` | `org.springframework.orm.jpa.JpaTransactionManager` |
| `productRepository` và các repository khác | Proxy JDK, lớp thật là `SimpleJpaRepository` |

`JpaTransactionManager` thay cho `JdbcTransactionManager` của Module 14. Nó quản lý cả giao dịch JPA lẫn kết nối JDBC bên dưới, nên `JdbcClient` gọi trong một method `@Transactional` vẫn chung giao dịch với repository JPA.

Kết quả thật: Spring Data tự tạo năm bean `customerRepository`, `orderRepository`, `productRepository`, `categoryRepository`, `orderItemRepository` cho năm interface, không cần `@Repository` hay `@EnableJpaRepositories`.

---

## 3.3 ddl-auto

`spring.jpa.hibernate.ddl-auto` quyết định Hibernate làm gì với bảng khi khởi động:

| Giá trị | Làm gì | Dùng khi |
|---|---|---|
| `create-drop` | Xóa và tạo lại bảng khi khởi động, xóa khi tắt | Học, test với CSDL nhúng |
| `create` | Xóa và tạo lại khi khởi động | Hiếm |
| `update` | Thêm bảng, thêm cột còn thiếu, theo tài liệu không xóa gì | Thử nghiệm nhanh, **không** dùng cho CSDL thật |
| `validate` | Chỉ kiểm tra bảng khớp entity, lệch thì không khởi động | CSDL thật, cùng công cụ migration |
| `none` | Không làm gì | CSDL thật |

Kết quả thật: không cấu hình gì, với H2 trong bộ nhớ, giá trị Hibernate nhận được là `create-drop`. Theo tài liệu Spring Boot, mặc định là `create-drop` với CSDL nhúng không có công cụ migration, và `none` trong mọi trường hợp khác.

Với CSDL thật, bảng nên được tạo và sửa bằng công cụ migration như Flyway hoặc Liquibase, theo dõi trong Git, và `ddl-auto` để `validate` hoặc `none`. `update` không đổi kiểu cột, không xóa cột, không tạo chỉ mục bạn cần, và có thể làm những việc bạn không ngờ trên dữ liệu thật.

---

## 3.4 data.sql chạy trước hay sau Hibernate

`schema.sql` và `data.sql` mặc định chạy **trước** khi Hibernate khởi tạo. Nếu bảng do Hibernate tạo, `data.sql` chạy lúc bảng chưa tồn tại. Kết quả thật khi tắt `defer-datasource-initialization`, ứng dụng không khởi động:

```text
JdbcSQLSyntaxErrorException: Table "CATEGORIES" not found (this database is empty)
```

Lab của module này dùng:

```properties
spring.jpa.defer-datasource-initialization=true
spring.sql.init.encoding=UTF-8
```

`defer-datasource-initialization` đẩy script ra **sau** khi Hibernate tạo bảng. `encoding` thì như Module 14: Java 17 trên Windows đọc file theo Cp1252 nếu không khai báo, tiếng Việt bị hỏng.

Kết quả thật: tên sản phẩm đọc qua repository là `[Bàn phím, Chuột, Màn hình]`.

Theo tài liệu Spring Boot, không nên trộn script khởi tạo với Flyway hay Liquibase. Chọn một.

---

## 3.5 Xem câu SQL

Ba cách:

| Cách | Cấu hình | Ghi chú |
|---|---|---|
| `spring.jpa.show-sql=true` | In ra `System.out` | Không qua hệ thống log, không lọc được. Theo tài liệu, tránh dùng |
| Logger `org.hibernate.SQL` | `logging.level.org.hibernate.SQL=DEBUG` | Câu SQL qua log. Lab dùng cách này để lấy DDL ở ghi chú 2 |
| Tham số của câu SQL | `logging.level.org.hibernate.orm.jdbc.bind=TRACE` | Tên logger của Hibernate 6, khác Hibernate 5 |

Kết quả thật khi bật cả hai logger cho `findById(2L)`:

```text
org.hibernate.SQL           : select p1_0.id,p1_0.category_id,p1_0.name,p1_0.price,p1_0.stock,p1_0.version from products p1_0 where p1_0.id=?
org.hibernate.orm.jdbc.bind : binding parameter (1:BIGINT) <- [2]
```

Lab còn dùng một `StatementInspector` của Hibernate để ghi lại mọi câu SQL vào một danh sách, giúp test đếm số câu:

```java
public class SqlCapture implements StatementInspector {
    private static final List<String> SQL = Collections.synchronizedList(new ArrayList<>());
    @Override public String inspect(String sql) { SQL.add(sql); return sql; }
    ...
}
```

```properties
spring.jpa.properties.hibernate.session_factory.statement_inspector=com.backend.springdatajpa.support.SqlCapture
```

Mọi thuộc tính dạng `spring.jpa.properties.*` được chuyển thẳng cho Hibernate.

---

## 3.6 open-in-view

Kết quả thật: lab không đặt `spring.jpa.open-in-view`. Theo tài liệu Spring Boot, trong ứng dụng web giá trị mặc định là `true` và Spring Boot in một cảnh báo lúc khởi động. Lab này không có tầng web nên không có cảnh báo.

Khi bật, một phiên làm việc với CSDL được giữ mở suốt một yêu cầu HTTP, kể cả lúc tạo JSON. Dữ liệu lười, phần 03, được nạp thêm ở tầng web mà không ai để ý, và kết nối có thể bị giữ lâu.

Khuyến nghị phổ biến:

```properties
spring.jpa.open-in-view=false
```

Rồi nạp đủ dữ liệu cần thiết trong service, phần 05.

---

## 3.7 Câu hỏi ôn tập

1. Starter data JPA kéo theo những gì? `JdbcClient` còn dùng được không?
2. `transactionManager` là lớp nào? Vì sao `JdbcClient` vẫn chung giao dịch với repository?
3. Năm giá trị của `ddl-auto` và khi nào dùng mỗi cái. Mặc định với H2 trong bộ nhớ là gì?
4. Vì sao `data.sql` có thể lỗi khi bảng do Hibernate tạo? Sửa thế nào?
5. So sánh ba cách xem câu SQL.
6. `open-in-view` làm gì? Vì sao nhiều người tắt nó?
