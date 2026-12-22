# 1. Vì sao cần Spring JDBC

## Mục lục

1. [Một truy vấn bằng JDBC thuần](#11-một-truy-vấn-bằng-jdbc-thuần)
2. [Cùng truy vấn với JdbcTemplate](#12-cùng-truy-vấn-với-jdbctemplate)
3. [Mẫu template và callback](#13-mẫu-template-và-callback)
4. [Chuyển SQLException thành DataAccessException](#14-chuyển-sqlexception-thành-dataaccessexception)
5. [Spring JDBC làm gì và không làm gì](#15-spring-jdbc-làm-gì-và-không-làm-gì)
6. [Vị trí giữa JDBC và JPA](#16-vị-trí-giữa-jdbc-và-jpa)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Một truy vấn bằng JDBC thuần

Đọc tên một sản phẩm theo id, viết đúng cách như module JDBC:

```java
public String findName(long id) {
    String sql = "select name from products where id = ?";
    try (Connection c = dataSource.getConnection();
         PreparedStatement ps = c.prepareStatement(sql)) {
        ps.setLong(1, id);
        try (ResultSet rs = ps.executeQuery()) {
            if (!rs.next()) {
                throw new IllegalStateException("Không có sản phẩm " + id);
            }
            return rs.getString("name");
        }
    } catch (SQLException e) {
        throw new RuntimeException(e);
    }
}
```

Trong 15 dòng chỉ có 2 dòng nói về nghiệp vụ: câu SQL và `rs.getString("name")`. Phần còn lại lặp lại ở mọi method:

| Việc lặp lại | Nếu quên |
|---|---|
| Lấy và trả kết nối | Rò kết nối, pool cạn sau vài phút |
| Đóng `PreparedStatement`, `ResultSet` | Rò tài nguyên phía CSDL |
| Gán tham số theo vị trí | Sai thứ tự, sai kiểu |
| Xử lý `SQLException` kiểu checked | Mỗi method đều có `try catch` hoặc `throws` |
| Kiểm tra không có dòng, nhiều dòng | Lỗi lặng lẽ, trả sai |

---

## 1.2 Cùng truy vấn với JdbcTemplate

```java
public String findName(long id) {
    return jdbc.queryForObject("select name from products where id = ?", String.class, id);
}
```

Kết quả thật với dữ liệu mẫu:

```text
id = 1  -> Bàn phím
id = 99 -> EmptyResultDataAccessException: Incorrect result size: expected 1, actual 0
```

Mọi việc trong bảng ở mục 1.1 vẫn được làm, nhưng do `JdbcTemplate` làm: lấy kết nối, tạo `PreparedStatement`, gán tham số, đọc dòng, kiểm tra số dòng, đóng tài nguyên theo thứ tự ngược, trả kết nối về pool, chuyển ngoại lệ.

---

## 1.3 Mẫu template và callback

`JdbcTemplate` chia công việc thành hai phần:

| Phần cố định, template lo | Phần thay đổi, bạn cung cấp |
|---|---|
| Lấy kết nối, tạo statement | Câu SQL |
| Gán tham số | Giá trị tham số |
| Duyệt `ResultSet` | Cách biến một dòng thành đối tượng: `RowMapper` |
| Đóng tài nguyên | |
| Chuyển ngoại lệ | |

Phần thay đổi được truyền vào dưới dạng **callback**, thường là lambda:

```java
List<ProductRow> list = jdbc.query(
        "select * from products where id <= ? order by id",
        (rs, rowNum) -> new ProductRow(rs.getLong("id"), rs.getString("name"),
                                       rs.getBigDecimal("price"), rs.getInt("stock")),
        2);
```

Kết quả thật:

```text
[ProductRow[id=1, name=Bàn phím, price=450000.00, stock=10],
 ProductRow[id=2, name=Chuột, price=200000.00, stock=25]]
```

Lambda chỉ đọc **một dòng hiện tại**. Không gọi `rs.next()`, không đóng `rs`. Template gọi lambda một lần cho mỗi dòng.

Cùng ý tưởng này có ở `RestTemplate`, `TransactionTemplate`, `JmsTemplate`. Học một lần dùng được nhiều nơi.

---

## 1.4 Chuyển SQLException thành DataAccessException

JDBC chỉ có một loại ngoại lệ là `SQLException`, kiểu checked, và muốn biết lỗi gì phải đọc mã lỗi riêng của từng CSDL. Spring chuyển nó thành một cây ngoại lệ **unchecked** có tên nói lên lỗi gì.

Kết quả thật trong lab:

| Tình huống | Ngoại lệ Spring |
|---|---|
| Sai tên bảng | `BadSqlGrammarException` |
| Không có dòng nào cho `queryForObject` | `EmptyResultDataAccessException` |
| Có 2 dòng cho `queryForObject` | `IncorrectResultSizeDataAccessException` |
| Đọc chuỗi thành số | `DataIntegrityViolationException` |
| Pool hết kết nối | `CannotGetJdbcConnectionException` |

Tất cả đều là lớp con của `DataAccessException`. Ngoại lệ gốc của driver vẫn nằm trong `getCause()`:

```text
org.springframework.jdbc.BadSqlGrammarException: StatementCallback; bad SQL grammar [select count(*) from customers]
   cause org.h2.jdbc.JdbcSQLSyntaxErrorException: Table "CUSTOMERS" not found
```

Hai lợi ích:

- Code gọi không phải `try catch` ở mọi nơi. Chỉ bắt khi thật sự xử lý được.
- Bắt theo ý nghĩa, ví dụ `DuplicateKeyException`, thay vì so mã lỗi `23505` của PostgreSQL hay `1062` của MySQL. Phần 05 đi sâu vào cây ngoại lệ này.

---

## 1.5 Spring JDBC làm gì và không làm gì

| Làm | Không làm |
|---|---|
| Quản lý kết nối và tài nguyên | Tự sinh câu SQL |
| Gán tham số, kể cả tham số đặt tên | Tự theo dõi đối tượng thay đổi để cập nhật |
| Ánh xạ dòng sang đối tượng khi bạn chỉ cách | Tự nạp quan hệ giữa các bảng |
| Chuyển ngoại lệ | Cache dữ liệu |
| Tham gia giao dịch `@Transactional` | Tạo bảng từ lớp Java |

Bạn viết mọi câu SQL. Đổi lại, bạn biết chính xác câu nào chạy, bao nhiêu lần, và không có điều bất ngờ nào như N+1 truy vấn ẩn.

---

## 1.6 Vị trí giữa JDBC và JPA

| | JDBC thuần | Spring JDBC | Spring Data JPA |
|---|---|---|---|
| Ai viết SQL | Bạn | Bạn | Thư viện sinh phần lớn |
| Lượng code lặp | Nhiều | Ít | Rất ít |
| Kiểm soát câu SQL | Toàn bộ | Toàn bộ | Một phần |
| Điều bất ngờ | Rò tài nguyên | Ít | Lazy loading, N+1, flush |
| Hợp với | Thư viện nền | Truy vấn báo cáo, câu SQL phức tạp, batch | CRUD trên mô hình đối tượng |

Hai lựa chọn sau không loại trừ nhau. Một ứng dụng dùng JPA cho phần CRUD vẫn thường dùng `JdbcTemplate` hoặc `JdbcClient` cho báo cáo và các thao tác hàng loạt, cả hai chung một `DataSource` và một giao dịch.

---

## 1.7 Câu hỏi ôn tập

1. Liệt kê năm việc lặp lại trong một method JDBC thuần mà `JdbcTemplate` làm thay.
2. Trong `jdbc.query(sql, rowMapper)`, ai gọi `rs.next()` và ai đóng `ResultSet`?
3. `SQLException` khác `DataAccessException` ở hai điểm quan trọng nào?
4. Làm sao biết lỗi gốc của driver khi nhận được `BadSqlGrammarException`?
5. Kể hai việc Spring JDBC không làm mà JPA làm.
6. Một ứng dụng dùng JPA có nên dùng thêm `JdbcTemplate` không? Trong trường hợp nào?
