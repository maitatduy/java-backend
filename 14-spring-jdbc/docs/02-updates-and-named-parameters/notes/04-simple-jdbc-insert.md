# 4. SimpleJdbcInsert

## Mục lục

1. [Không viết câu INSERT](#41-không-viết-câu-insert)
2. [Cột lạ bị bỏ qua](#42-cột-lạ-bị-bỏ-qua)
3. [NULL đè lên DEFAULT](#43-null-đè-lên-default)
4. [Sửa bằng usingColumns](#44-sửa-bằng-usingcolumns)
5. [Dùng lại một đối tượng](#45-dùng-lại-một-đối-tượng)
6. [Khi nào dùng](#46-khi-nào-dùng)
7. [Câu hỏi ôn tập](#47-câu-hỏi-ôn-tập)

---

## 4.1 Không viết câu INSERT

`SimpleJdbcInsert` đọc metadata của bảng từ CSDL rồi tự sinh câu `INSERT`:

```java
SimpleJdbcInsert insert = new SimpleJdbcInsert(jdbc)
        .withTableName("customers")
        .usingGeneratedKeyColumns("id");

Number id = insert.executeAndReturnKey(Map.of("email", "g@example.com", "full_name", "G"));
```

Kết quả thật: `id = 7`.

Khóa của Map là **tên cột**, không phải tên thuộc tính Java. `usingGeneratedKeyColumns` vừa loại cột đó khỏi câu `INSERT`, vừa báo cần trả lại giá trị của nó.

Log mức `DEBUG` của `org.springframework.jdbc.core.simple` cho thấy câu lệnh được sinh ở lần gọi đầu tiên, kết quả thật:

```text
JdbcInsert not compiled before execution - invoking compile
Compiled insert object: insert string is [INSERT INTO products (name, price, stock) VALUES(?, ?, ?)]
```

---

## 4.2 Cột lạ bị bỏ qua

Thêm một khóa `phone` không có trong bảng:

```java
insert.executeAndReturnKey(Map.of("email", "h@example.com", "full_name", "H", "phone", "090"));
```

Kết quả thật: `8`. **Không có lỗi**, khách hàng được tạo, số điện thoại biến mất.

`SimpleJdbcInsert` chỉ đưa vào câu `INSERT` những khóa khớp với cột có thật. Gõ sai tên cột `fullname` thay cho `full_name` cũng bị bỏ qua như vậy, và nếu cột đó `NOT NULL` thì bạn nhận lỗi `NULL not allowed`, khó đoán nguyên nhân.

---

## 4.3 NULL đè lên DEFAULT

Bảng `products` có cột `version INT NOT NULL DEFAULT 0`. Chèn một record không có trường `version`:

```java
public record NewProduct(String name, BigDecimal price, int stock) {}

new SimpleJdbcInsert(jdbc).withTableName("products").usingGeneratedKeyColumns("id")
        .executeAndReturnKey(new SimplePropertySqlParameterSource(
                new NewProduct("Loa", new BigDecimal("990000"), 4)));
```

Kết quả thật:

```text
DataIntegrityViolationException: PreparedStatementCallback; NULL not allowed for column "VERSION"
```

Câu `INSERT` được sinh ra gồm **mọi cột** của bảng trừ cột khóa, kết quả thật:

```text
INSERT INTO products (NAME, PRICE, STOCK, VERSION) VALUES(?, ?, ?, ?)
```

Cột nào không có giá trị trong tham số thì nhận `NULL`, và `NULL` được ghi **tường minh**, nên giá trị `DEFAULT` của cột không bao giờ được dùng.

Một câu `INSERT` viết tay không nhắc tới `version` thì CSDL dùng `DEFAULT 0`. Đây là khác biệt dễ gây bất ngờ nhất của `SimpleJdbcInsert`.

---

## 4.4 Sửa bằng usingColumns

Chỉ định rõ những cột được chèn:

```java
SimpleJdbcInsert insert = new SimpleJdbcInsert(jdbc)
        .withTableName("products")
        .usingGeneratedKeyColumns("id")
        .usingColumns("name", "price", "stock");
```

Kết quả thật:

```text
insert string : INSERT INTO products (name, price, stock) VALUES(?, ?, ?)
id            : 4
version       : 0
```

Cột `version` không có trong câu lệnh nên CSDL dùng giá trị mặc định. Với `usingColumns`, bạn cũng thấy ngay danh sách cột khi đọc code, thay vì phụ thuộc vào metadata lúc chạy.

---

## 4.5 Dùng lại một đối tượng

Lần gọi đầu tiên đọc metadata và biên dịch câu lệnh. Sau đó câu lệnh được giữ lại. Theo Javadoc, `SimpleJdbcInsert` an toàn khi dùng chung giữa nhiều luồng sau khi đã cấu hình xong, nên tạo một lần trong constructor của repository:

```java
@Repository
public class ProductWriter {
    private final SimpleJdbcInsert insert;

    public ProductWriter(JdbcTemplate jdbc) {
        this.insert = new SimpleJdbcInsert(jdbc)
                .withTableName("products")
                .usingGeneratedKeyColumns("id")
                .usingColumns("name", "price", "stock");
    }

    public long create(NewProduct p) {
        return insert.executeAndReturnKey(new SimplePropertySqlParameterSource(p)).longValue();
    }
}
```

Tạo `new SimpleJdbcInsert` trong mỗi lần gọi thì mỗi lần lại đọc metadata một lần.

Thuộc tính Java dạng `fullName` vẫn khớp cột `full_name`. Kết quả thật với `record NewCustomer(String email, String fullName)` chèn vào `customers` qua `usingColumns("email", "full_name")`: cả `SimplePropertySqlParameterSource` lẫn `BeanPropertySqlParameterSource` đều chèn thành công, cột `FULL_NAME` có đúng giá trị.

---

## 4.6 Khi nào dùng

| | `INSERT` viết tay | `SimpleJdbcInsert` |
|---|---|---|
| Thấy được câu SQL trong code | Có | Chỉ khi có `usingColumns` |
| Gõ sai tên cột | Lỗi khi chạy, thông báo rõ | Bị bỏ qua lặng lẽ |
| Cột có `DEFAULT` | Được dùng nếu không nhắc tới | Bị `NULL` đè, trừ khi có `usingColumns` |
| Bảng nhiều cột | Câu lệnh dài | Gọn |
| Đọc metadata lúc chạy | Không | Có, lần đầu |

Nếu dùng `SimpleJdbcInsert` thì luôn kèm `usingColumns`. Khi đó lợi ích còn lại chủ yếu là không phải đếm dấu `?`, và `INSERT` viết tay với tham số đặt tên cũng đạt được điều đó. Nhiều nhóm chọn viết tay cho rõ ràng.

Spring còn có `SimpleJdbcCall` để gọi stored procedure theo cùng cách đọc metadata, theo tài liệu Spring, không dùng trong module này.

---

## 4.7 Câu hỏi ôn tập

1. `SimpleJdbcInsert` biết danh sách cột của bảng bằng cách nào? Việc đó xảy ra khi nào?
2. Một khóa trong Map không khớp cột nào thì sao? Vì sao điều đó nguy hiểm?
3. Giải thích lỗi `NULL not allowed for column "VERSION"` dù cột có `DEFAULT 0`.
4. `usingColumns` sửa được những vấn đề nào?
5. Vì sao nên tạo `SimpleJdbcInsert` một lần trong constructor?
6. So sánh `SimpleJdbcInsert` với một câu `INSERT` viết tay dùng tham số đặt tên.
