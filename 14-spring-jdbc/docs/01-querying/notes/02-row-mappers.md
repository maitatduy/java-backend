# 2. RowMapper

## Mục lục

1. [Hợp đồng của RowMapper](#21-hợp-đồng-của-rowmapper)
2. [Viết tay bằng lambda](#22-viết-tay-bằng-lambda)
3. [BeanPropertyRowMapper](#23-beanpropertyrowmapper)
4. [Bẫy im lặng khi tên cột sai](#24-bẫy-im-lặng-khi-tên-cột-sai)
5. [DataClassRowMapper cho record](#25-dataclassrowmapper-cho-record)
6. [Chuyển kiểu và SingleColumnRowMapper](#26-chuyển-kiểu-và-singlecolumnrowmapper)
7. [Chọn cách nào](#27-chọn-cách-nào)
8. [Câu hỏi ôn tập](#28-câu-hỏi-ôn-tập)

---

## 2.1 Hợp đồng của RowMapper

```java
@FunctionalInterface
public interface RowMapper<T> {
    T mapRow(ResultSet rs, int rowNum) throws SQLException;
}
```

- Template đã đặt con trỏ vào **một dòng**. Bạn chỉ đọc dòng đó.
- Không gọi `rs.next()`, không đóng `rs`.
- Được phép ném `SQLException`. Template sẽ chuyển nó thành `DataAccessException`.

---

## 2.2 Viết tay bằng lambda

```java
private static final RowMapper<ProductRow> PRODUCT = (rs, n) -> new ProductRow(
        rs.getLong("id"),
        rs.getString("name"),
        rs.getBigDecimal("price"),
        rs.getInt("stock"));
```

Ưu điểm: rõ ràng, nhanh, đổi tên cột trong Java không ảnh hưởng gì, kiểu được chọn tường minh.

Chú ý với cột có thể `NULL` và kiểu nguyên thủy: `rs.getInt` trả `0` khi giá trị là `NULL`. Muốn phân biệt thì dùng `rs.getObject("stock", Integer.class)` hoặc kiểm tra `rs.wasNull()`, như module JDBC phần 01.

---

## 2.3 BeanPropertyRowMapper

Ánh xạ tự động theo tên: cột `full_name` vào thuộc tính `fullName` thông qua setter. Lớp cần constructor không tham số và setter.

```java
public class Customer {
    private Long id;
    private String email;
    private String fullName;
    private LocalDateTime createdAt;
    // getter, setter
}

List<Customer> list = jdbc.query("select * from customers order by id",
        new BeanPropertyRowMapper<>(Customer.class));
```

Kết quả thật:

```text
[Customer{id=1, email=an@example.com, fullName=Nguyễn Văn An, createdAt có giá trị},
 Customer{id=2, email=binh@example.com, fullName=Trần Thị Bình, createdAt có giá trị}]
```

Cột `created_at` kiểu `TIMESTAMP` được chuyển sang `LocalDateTime` mà không cần viết gì thêm.

---

## 2.4 Bẫy im lặng khi tên cột sai

Đặt bí danh sai `full_name as name`, chỉ chọn 3 cột:

```java
jdbc.query("select id, email, full_name as name from customers where id = 1",
        new BeanPropertyRowMapper<>(Customer.class));
```

Kết quả thật:

```text
[Customer{id=1, email=an@example.com, fullName=null, createdAt=null}]
```

**Không có lỗi nào**. Cột `name` không khớp thuộc tính nào nên bị bỏ qua, `fullName` và `createdAt` giữ `null`. Lỗi kiểu này thường chỉ lộ ra khi giao diện hiện ô trống.

Bật kiểm tra đầy đủ:

```java
BeanPropertyRowMapper<Customer> m = new BeanPropertyRowMapper<>(Customer.class);
m.setCheckFullyPopulated(true);
jdbc.query("select id, email from customers where id = 1", m);
```

Kết quả thật:

```text
InvalidDataAccessApiUsageException: Given ResultSet does not contain all properties necessary
to populate object of class ...Customer: [createdAt, fullName, id, email]
```

Cách này bắt được lỗi, nhưng buộc mọi truy vấn phải chọn đủ mọi thuộc tính.

---

## 2.5 DataClassRowMapper cho record

Record không có constructor rỗng và không có setter, nên `BeanPropertyRowMapper` không dùng được. Kết quả thật:

```text
BeanInstantiationException: Failed to instantiate [...ProductRow]: Illegal arguments for constructor
   cause IllegalArgumentException: wrong number of arguments
```

Dùng `DataClassRowMapper`, nó gọi constructor với tham số khớp tên cột:

```java
jdbc.query("select * from products where id = 1", new DataClassRowMapper<>(ProductRow.class));
```

Kết quả thật: `[ProductRow[id=1, name=Bàn phím, price=450000.00, stock=10]]`.

Khác với `BeanPropertyRowMapper`, thiếu cột thì **báo lỗi ngay**. Kết quả thật khi chỉ chọn `id, name`:

```text
BadSqlGrammarException: ... Column "price" not found
```

Record cộng `DataClassRowMapper` vừa gọn vừa không có bẫy im lặng ở mục 2.4. Đây là lựa chọn tốt cho phần lớn truy vấn.

---

## 2.6 Chuyển kiểu và SingleColumnRowMapper

Các mapper tự động dùng bộ chuyển kiểu của Spring. Kết quả thật khi ánh xạ cột `DECIMAL` sang thuộc tính `Integer`:

```text
[PriceAsInt{id=1, price=450000}, PriceAsInt{id=2, price=200000}, PriceAsInt{id=3, price=3200000}]
```

Chạy được vì giá trị đều là số nguyên. Với giá trị có phần lẻ thì sao? Kết quả thật khi chọn `cast(450000.50 as decimal(12,2)) as price`:

```text
[PriceAsInt{id=1, price=450001}]
```

Giá trị bị **làm tròn lặng lẽ**, không có cảnh báo. Với tiền đây là lỗi nghiêm trọng, nên tiền luôn để `BigDecimal`.

Cũng với `NULL`, kết quả thật của `rs.getInt("s")` trên một cột `NULL` là `0`, `rs.wasNull()` là `true`, còn `rs.getObject("s", Integer.class)` là `null`.

`SingleColumnRowMapper` là mapper cho một cột, chính là thứ `queryForList(sql, Type.class)` dùng bên trong:

```java
jdbc.query("select price from products order by id", new SingleColumnRowMapper<>(BigDecimal.class));
```

Kết quả thật: `[450000.00, 200000.00, 3200000.00]`.

---

## 2.7 Chọn cách nào

| Cách | Hợp với | Lưu ý |
|---|---|---|
| Lambda viết tay | Mọi trường hợp, nhất là khi cần xử lý `NULL` hay tính toán | Dài hơn |
| `DataClassRowMapper` với record | Truy vấn trả đúng các cột của record | Thiếu cột thì lỗi ngay, tốt |
| `BeanPropertyRowMapper` | Lớp có setter sẵn | Sai tên cột thì im lặng |
| `SingleColumnRowMapper` | Một cột | Thường dùng gián tiếp qua `queryForList` |

Theo Javadoc của Spring, hai mapper tự động dùng reflection và không nhắm tới hiệu năng. Với truy vấn trả hàng trăm nghìn dòng, mapper viết tay đáng để cân nhắc.

---

## 2.8 Câu hỏi ôn tập

1. Ba điều một `RowMapper` không được làm với `ResultSet` là gì?
2. `rs.getInt` trả gì khi giá trị là `NULL`? Làm sao phân biệt `0` và `NULL`?
3. Bí danh cột sai thì `BeanPropertyRowMapper` cư xử thế nào? `DataClassRowMapper` thì sao?
4. Vì sao `BeanPropertyRowMapper` không dùng được với record?
5. `setCheckFullyPopulated(true)` giải quyết được gì và gây bất tiện gì?
6. Chọn mapper cho: một record 4 trường, một truy vấn báo cáo cần tính cột phần trăm, một truy vấn chỉ lấy email.
