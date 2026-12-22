# 1. Vì sao cần Spring Data JPA

## Mục lục

1. [Bài toán ánh xạ](#11-bài-toán-ánh-xạ)
2. [ORM là gì](#12-orm-là-gì)
3. [JPA, Hibernate và Spring Data JPA](#13-jpa-hibernate-và-spring-data-jpa)
4. [So sánh một repository](#14-so-sánh-một-repository)
5. [Cái giá phải trả](#15-cái-giá-phải-trả)
6. [Khi nào chọn JDBC, khi nào chọn JPA](#16-khi-nào-chọn-jdbc-khi-nào-chọn-jpa)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Bài toán ánh xạ

Java nghĩ bằng **đối tượng**: một `Order` có một `Customer` và một danh sách `OrderItem`. CSDL quan hệ nghĩ bằng **bảng**: `orders` có cột `customer_id`, `order_items` có cột `order_id`.

Với Spring JDBC ở Module 14, mỗi lần đọc hay ghi, bạn tự viết SQL và tự chuyển qua lại giữa hai thế giới: `RowMapper` để đọc, danh sách tham số để ghi, `ResultSetExtractor` để gom một đơn hàng với các dòng chi tiết. Ứng dụng càng nhiều bảng, phần code chuyển đổi này càng lớn.

---

## 1.2 ORM là gì

ORM, viết tắt của object relational mapping, là thư viện làm phần chuyển đổi đó thay bạn:

- Bạn khai báo một lần: lớp `Product` ứng với bảng `products`, trường `price` ứng với cột `price`.
- Thư viện tự sinh `select`, `insert`, `update`, `delete`.
- Đọc một đơn hàng, thư viện có thể tự đọc khách hàng và các dòng chi tiết khi bạn cần tới.
- Sửa một trường của đối tượng đã đọc, thư viện tự phát hiện và sinh `update` khi giao dịch kết thúc.

Điểm cuối cùng là khác biệt lớn nhất so với JDBC, phần 04 sẽ đi sâu.

---

## 1.3 JPA, Hibernate và Spring Data JPA

Ba cái tên hay bị dùng lẫn lộn:

| Tầng | Là gì | Bạn dùng gì |
|---|---|---|
| JPA, nay là Jakarta Persistence | Một **đặc tả**: các annotation và interface chuẩn | `@Entity`, `@Id`, `EntityManager`, JPQL |
| Hibernate ORM | Một **cài đặt** của JPA, phổ biến nhất | Thường không gọi trực tiếp. Spring Boot chọn nó mặc định |
| Spring Data JPA | Một lớp **trên** JPA, sinh repository | `JpaRepository`, method đặt tên theo quy ước, `@Query` |

```text
code của bạn
   └── ProductRepository extends JpaRepository     Spring Data JPA
          └── EntityManager                        JPA, jakarta.persistence
                 └── Session của Hibernate         cài đặt
                        └── JDBC, HikariCP         như Module 14
                               └── CSDL
```

Mọi thứ cuối cùng vẫn là JDBC. Hiểu Module 14 giúp hiểu những gì JPA làm bên dưới.

Package là `jakarta.persistence` từ Spring Boot 3. Tài liệu cũ dùng `javax.persistence`, không dùng được với Spring Boot 3.

---

## 1.4 So sánh một repository

Spring JDBC, Module 14:

```java
@Repository
public class ProductRepository {
    private final JdbcClient db;
    ...
    public Optional<Product> findById(long id) {
        return db.sql("select id, name, price, stock, version from products where id = :id")
                .param("id", id).query(Product.class).optional();
    }
    public long count() {
        return db.sql("select count(*) from products").query(Long.class).single();
    }
    // insert, update, delete, findAll ... tự viết từng cái
}
```

Spring Data JPA:

```java
public interface ProductRepository extends JpaRepository<Product, Long> {
}
```

Một interface rỗng. Kết quả thật: Spring tạo bean `productRepository`, lớp thật bên dưới là `SimpleJpaRepository`, và các method `findById`, `count`, `existsById`, `findAll`, `save`, `deleteById` đều chạy được ngay, ghi chú 4.

---

## 1.5 Cái giá phải trả

JPA không miễn phí:

| Điểm | JDBC | JPA |
|---|---|---|
| Câu SQL | Bạn viết, bạn thấy | Thư viện sinh, phải bật log mới thấy |
| Số câu SQL | Đúng số bạn gọi | Có thể nhiều hơn rất nhiều, lỗi N+1 ở phần 05 |
| Ghi dữ liệu | Khi bạn gọi `update` | Có thể tự động khi giao dịch kết thúc, phần 04 |
| Lỗi | Gần với SQL | Có thêm lỗi riêng của ORM, ví dụ `LazyInitializationException` |
| Học | Biết SQL là đủ | Phải hiểu persistence context, trạng thái entity, fetch |

Kết quả thật ở ghi chú 4: đọc một sản phẩm, sửa giá, gọi `save`, tất cả ngoài giao dịch, sinh **hai** câu `select` rồi mới tới `update`. Câu `select` thứ hai do chính `save` gây ra. Không đọc log thì không biết.

Quy tắc của module này: **luôn xem câu SQL** JPA sinh ra.

---

## 1.6 Khi nào chọn JDBC, khi nào chọn JPA

| Tình huống | Nghiêng về |
|---|---|
| Nhiều bảng, nghiệp vụ thao tác trên đối tượng, CRUD là chính | JPA |
| Báo cáo, truy vấn phức tạp, hàm riêng của CSDL | JDBC hoặc truy vấn native trong JPA |
| Ghi hàng trăm nghìn dòng | JDBC batch |
| Nhóm cần kiểm soát từng câu SQL | JDBC |

Không phải chọn một: một ứng dụng có thể dùng JPA cho phần lớn nghiệp vụ và `JdbcClient` cho báo cáo. Cả hai dùng chung `DataSource` và có thể chung giao dịch, phần 04.

---

## 1.7 Câu hỏi ôn tập

1. Bài toán ánh xạ giữa đối tượng và bảng là gì? Spring JDBC giải quyết nó bằng những công cụ nào?
2. Phân biệt JPA, Hibernate và Spring Data JPA.
3. Vì sao code cũ dùng `javax.persistence` không chạy với Spring Boot 3?
4. Interface `ProductRepository extends JpaRepository<Product, Long>` rỗng thì có những method nào? Lớp nào cài đặt chúng?
5. Kể ba cái giá phải trả khi dùng JPA.
6. Khi nào nên giữ JDBC trong một ứng dụng đã dùng JPA?
