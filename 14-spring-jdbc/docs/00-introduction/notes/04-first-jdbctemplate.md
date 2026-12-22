# 4. JdbcTemplate đầu tiên

## Mục lục

1. [Ba nhóm method](#41-ba-nhóm-method)
2. [Đọc một giá trị](#42-đọc-một-giá-trị)
3. [Đọc danh sách](#43-đọc-danh-sách)
4. [Thêm, sửa, xóa](#44-thêm-sửa-xóa)
5. [Luôn dùng tham số](#45-luôn-dùng-tham-số)
6. [Xem câu SQL thật sự chạy](#46-xem-câu-sql-thật-sự-chạy)
7. [Một repository hoàn chỉnh](#47-một-repository-hoàn-chỉnh)
8. [Câu hỏi ôn tập](#48-câu-hỏi-ôn-tập)

---

## 4.1 Ba nhóm method

| Nhóm | Method | Trả về |
|---|---|---|
| Đọc một giá trị hoặc một dòng | `queryForObject` | Một đối tượng |
| Đọc nhiều dòng | `query`, `queryForList`, `queryForStream` | `List` hoặc `Stream` |
| Ghi | `update`, `batchUpdate` | Số dòng bị ảnh hưởng |

Ngoài ra còn `execute` để chạy câu lệnh DDL như `CREATE TABLE`. Ghi chú này dùng các dạng đơn giản nhất. Phần 01 và 02 đi sâu từng nhóm.

---

## 4.2 Đọc một giá trị

```java
Integer count = jdbc.queryForObject("select count(*) from customers", Integer.class);
String name = jdbc.queryForObject("select name from products where id = ?", String.class, 1);
```

Kết quả thật: `count = 2`, `name = Bàn phím`.

Tham số thứ hai là kiểu kết quả mong muốn, các tham số sau là giá trị cho từng dấu `?` theo thứ tự.

`queryForObject` đòi **đúng một dòng**. Kết quả thật khi không đúng như vậy:

| Tình huống | Kết quả |
|---|---|
| 0 dòng | `EmptyResultDataAccessException: Incorrect result size: expected 1, actual 0` |
| 2 dòng | `IncorrectResultSizeDataAccessException: Incorrect result size: expected 1, actual 2` |
| 1 dòng, 2 cột, kiểu `String.class` | `IncorrectResultSetColumnCountException: Incorrect column count: expected 1, actual 2` |

Riêng `count(*)` luôn trả một dòng, nên khi không có gì khớp kết quả là `0`, không ném ngoại lệ.

---

## 4.3 Đọc danh sách

```java
List<String> names = jdbc.queryForList("select name from products order by id", String.class);
List<Map<String, Object>> rows = jdbc.queryForList("select id, name from products where id = 1");
```

Kết quả thật:

```text
names = [Bàn phím, Chuột, Màn hình]
rows  = [{ID=1, NAME=Bàn phím}]
```

Không có dòng nào thì nhận danh sách rỗng, không phải `null`, không ném ngoại lệ.

Dạng `List<Map>` tiện để thử nhanh nhưng mọi giá trị là `Object`, phải ép kiểu khi dùng, và tên cột là chuỗi dễ gõ sai. Code thật nên ánh xạ sang record bằng `RowMapper`, phần 01 ghi chú 2.

---

## 4.4 Thêm, sửa, xóa

Mọi câu `INSERT`, `UPDATE`, `DELETE` đều dùng `update`, trả về số dòng bị ảnh hưởng:

```java
int a = jdbc.update("update products set stock = stock - ? where id = ?", 1, 1);
int b = jdbc.update("update products set stock = stock - ? where id = ?", 1, 99);
int c = jdbc.update("update products set price = price * 1.1 where price < ?", 1000000);
int d = jdbc.update("delete from order_items where order_id = ?", 2);
```

Kết quả thật: `a = 1`, `b = 0`, `c = 2`, `d = 1`.

Trường hợp `b` quan trọng: cập nhật một id không tồn tại **không ném ngoại lệ**, chỉ trả `0`. Nếu nghiệp vụ cần biết, hãy kiểm tra:

```java
if (jdbc.update("update products set stock = stock - ? where id = ?", qty, id) == 0) {
    throw new ProductNotFoundException(id);
}
```

Vi phạm ràng buộc thì ném ngoại lệ, kết quả thật:

| Vi phạm | Ngoại lệ |
|---|---|
| Trùng email `UNIQUE` | `DuplicateKeyException` |
| `price` âm, vướng `CHECK` | `DataIntegrityViolationException` |
| `customer_id` không tồn tại | `DataIntegrityViolationException` |
| `full_name` là `null` | `DataIntegrityViolationException` |
| Email dài 101 ký tự | `DataIntegrityViolationException` |

---

## 4.5 Luôn dùng tham số

```java
// SAI: nối chuỗi
jdbc.queryForList("select * from customers where email = '" + email + "'");

// ĐÚNG: tham số
jdbc.queryForList("select * from customers where email = ?", email);
```

`JdbcTemplate` không ngăn được SQL injection nếu bạn tự nối chuỗi. Nó chỉ an toàn khi giá trị đi qua dấu `?`, vì khi đó giá trị được gửi tách riêng khỏi câu SQL. Module JDBC phần 02 đã chứng minh điều này.

Một bẫy với `null`:

```java
jdbc.queryForList("select id from orders where note = ?", Long.class, (Object) null);  // []
jdbc.queryForList("select id from orders where note is null", Long.class);             // [1]
```

Kết quả thật như chú thích. Trong SQL, `note = NULL` không bao giờ đúng. Muốn tìm giá trị rỗng phải viết `is null`.

---

## 4.6 Xem câu SQL thật sự chạy

```properties
logging.level.org.springframework.jdbc.core.JdbcTemplate=DEBUG
logging.level.org.springframework.jdbc.core.StatementCreatorUtils=TRACE
```

Kết quả thật khi gọi `queryForObject` với id 1:

```text
DEBUG o.s.jdbc.core.JdbcTemplate          : Executing prepared SQL query
DEBUG o.s.jdbc.core.JdbcTemplate          : Executing prepared SQL statement [select name from products where id = ?]
TRACE o.s.jdbc.core.StatementCreatorUtils : Setting SQL statement parameter value: column index 1,
      parameter value [1], value class [java.lang.Integer], SQL type unknown
```

- Mức `DEBUG` cho biết câu SQL với dấu `?`.
- Mức `TRACE` cho biết giá trị của từng tham số. Mức này có thể in ra mật khẩu, số điện thoại, nên chỉ bật khi phát triển.

Nên bật `DEBUG` suốt quá trình học module này. Đếm số dòng `Executing` là cách đơn giản nhất để biết một method chạy bao nhiêu câu SQL.

---

## 4.7 Một repository hoàn chỉnh

```java
@Repository
public class ProductRepository {
    private final JdbcTemplate jdbc;

    public ProductRepository(JdbcTemplate jdbc) {
        this.jdbc = jdbc;
    }

    public int count() {
        return jdbc.queryForObject("select count(*) from products", Integer.class);
    }

    public List<String> names() {
        return jdbc.queryForList("select name from products order by id", String.class);
    }

    public boolean decreaseStock(long id, int qty) {
        return jdbc.update("update products set stock = stock - ? where id = ? and stock >= ?",
                qty, id, qty) == 1;
    }
}
```

`decreaseStock` gộp kiểm tra tồn kho vào chính câu `UPDATE`. Không có khoảng hở giữa lúc đọc và lúc ghi như khi `SELECT` rồi mới `UPDATE`, nên hai yêu cầu đồng thời không thể làm tồn kho âm. Module JDBC phần 03 nói về khoảng hở này.

`@Repository` ngoài việc đánh dấu bean còn bật cơ chế chuyển ngoại lệ cho các ngoại lệ không phải của Spring ném ra từ lớp này. Với `JdbcTemplate` thì việc chuyển đã có sẵn, nhưng vẫn nên dùng `@Repository` cho rõ vai trò.

---

## 4.8 Câu hỏi ôn tập

1. `queryForObject` cư xử thế nào khi có 0 dòng, 2 dòng, và khi câu SQL trả 2 cột?
2. Vì sao `select count(*)` không bao giờ ném `EmptyResultDataAccessException`?
3. `update` trả về gì khi không có dòng nào khớp điều kiện? Nên làm gì với giá trị đó?
4. Vì sao truyền `null` vào `where note = ?` không tìm được dòng nào?
5. Bật log mức nào để thấy câu SQL, mức nào để thấy giá trị tham số? Rủi ro của mức thứ hai?
6. Viết lại `decreaseStock` để không thể làm tồn kho âm khi có hai yêu cầu cùng lúc.
