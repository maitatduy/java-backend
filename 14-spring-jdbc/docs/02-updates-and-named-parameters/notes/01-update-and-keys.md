# 1. update và khóa sinh tự động

## Mục lục

1. [update cho mọi câu ghi](#11-update-cho-mọi-câu-ghi)
2. [Vi phạm ràng buộc](#12-vi-phạm-ràng-buộc)
3. [Lấy id vừa sinh bằng KeyHolder](#13-lấy-id-vừa-sinh-bằng-keyholder)
4. [Lỗi nhiều khóa](#14-lỗi-nhiều-khóa)
5. [Thêm rồi đọc lại](#15-thêm-rồi-đọc-lại)
6. [Câu hỏi ôn tập](#16-câu-hỏi-ôn-tập)

---

## 1.1 update cho mọi câu ghi

`INSERT`, `UPDATE`, `DELETE` đều dùng `update`, trả về số dòng bị ảnh hưởng. Kết quả thật:

| Câu lệnh | Trả về |
|---|---|
| `update products set stock = stock - ? where id = ?` với id 1 | 1 |
| Cùng câu với id 99 | 0 |
| `update products set price = price * 1.1 where price < ?` với 1000000 | 2 |
| `delete from order_items where order_id = ?` với 2 | 1 |

Giá trị trả về là công cụ kiểm tra nghiệp vụ duy nhất bạn có. Một vài cách dùng:

```java
// Không tìm thấy
if (jdbc.update("update products set name = ? where id = ?", name, id) == 0) {
    throw new ProductNotFoundException(id);
}

// Điều kiện nghiệp vụ nằm trong WHERE
boolean ok = jdbc.update(
        "update products set stock = stock - ? where id = ? and stock >= ?", qty, id, qty) == 1;
```

Câu thứ hai trả `0` cả khi id không tồn tại lẫn khi không đủ hàng. Nếu cần phân biệt, đọc lại sản phẩm sau khi thất bại.

---

## 1.2 Vi phạm ràng buộc

Kết quả thật, ngoại lệ Spring và thông báo gốc của H2:

| Vi phạm | Ngoại lệ Spring | Thông báo gốc |
|---|---|---|
| Trùng email | `DuplicateKeyException` | `Unique index or primary key violation` |
| Giá âm | `DataIntegrityViolationException` | `Check constraint violation` |
| `customer_id` không tồn tại | `DataIntegrityViolationException` | `Referential integrity constraint violation` |
| Xóa khách hàng còn đơn hàng | `DataIntegrityViolationException` | `Referential integrity constraint violation` |
| `full_name` là `null` | `DataIntegrityViolationException` | `NULL not allowed for column "FULL_NAME"` |
| Email 101 ký tự | `DataIntegrityViolationException` | `Value too long for column "EMAIL CHARACTER VARYING(100)"` |

`DuplicateKeyException` là lớp con của `DataIntegrityViolationException`. Nhờ vậy có thể bắt riêng trường hợp trùng để báo "Email đã được dùng", còn mọi vi phạm khác để lớp xử lý lỗi chung trả 409 hoặc 500.

Thông báo gốc chứa tên ràng buộc, tên bảng, có khi cả giá trị. Không trả nguyên văn cho người dùng, module Spring Boot REST API phần 04 đã nói lý do.

---

## 1.3 Lấy id vừa sinh bằng KeyHolder

Cột `id` là `AUTO_INCREMENT`, CSDL sinh giá trị. Để biết giá trị đó:

```java
KeyHolder kh = new GeneratedKeyHolder();
jdbc.update(con -> {
    PreparedStatement ps = con.prepareStatement(
            "insert into customers (email, full_name) values (?, ?)",
            new String[]{"id"});
    ps.setString(1, "c@example.com");
    ps.setString(2, "Lê Văn C");
    return ps;
}, kh);
Long id = kh.getKey().longValue();
```

Kết quả thật:

```text
getKey()  = 3, kiểu Long
getKeys() = {ID=3}
```

Dạng `update(PreparedStatementCreator, KeyHolder)` buộc bạn tự tạo `PreparedStatement`, vì phải báo cho driver biết cần trả khóa **ngay lúc tạo** statement. Mảng `new String[]{"id"}` nói rõ cột nào là khóa.

Với tham số đặt tên, gọn hơn nhiều:

```java
KeyHolder kh = new GeneratedKeyHolder();
named.update("insert into customers (email, full_name) values (:email, :name)",
        new MapSqlParameterSource().addValue("email", "f@example.com").addValue("name", "F"),
        kh, new String[]{"id"});
Long id = kh.getKeyAs(Long.class);
```

Kết quả thật: `6`. `getKeyAs` trả đúng kiểu bạn cần, khỏi ép.

---

## 1.4 Lỗi nhiều khóa

Dùng `Statement.RETURN_GENERATED_KEYS` thay cho tên cột:

```java
con.prepareStatement(sql, Statement.RETURN_GENERATED_KEYS)
```

Kết quả thật với H2:

```text
InvalidDataAccessApiUsageException: The getKey method should only be used when a single key is returned.
The current key entry contains multiple keys: [{ID=4, CREATED_AT=2026-12-22 23:17:14.467734}]
```

H2 coi mọi cột do CSDL tự điền là "khóa sinh ra", gồm cả `created_at` có `DEFAULT CURRENT_TIMESTAMP`. Mỗi driver hiểu `RETURN_GENERATED_KEYS` một kiểu, theo tài liệu PostgreSQL JDBC thì driver PostgreSQL trả **mọi cột** của dòng vừa chèn.

Quy tắc: luôn chỉ định tên cột khóa bằng `new String[]{"id"}`. Khi cố ý xin nhiều cột, kết quả thật với `{"id", "created_at"}` là `getKeys() = {ID=5, CREATED_AT=...}`, đọc từng cột từ Map đó thay vì gọi `getKey()`.

---

## 1.5 Thêm rồi đọc lại

Mẫu hay gặp trong service:

```java
public Customer create(String email, String fullName) {
    KeyHolder kh = new GeneratedKeyHolder();
    named.update("insert into customers (email, full_name) values (:email, :name)",
            new MapSqlParameterSource("email", email).addValue("name", fullName),
            kh, new String[]{"id"});
    long id = kh.getKeyAs(Long.class);
    return findById(id).orElseThrow();
}
```

Đọc lại tốn thêm một truy vấn nhưng trả về đúng những gì CSDL lưu, gồm các giá trị mặc định như `created_at`. Nếu cần tránh truy vấn thứ hai, xin thêm cột qua `KeyHolder` như mục 1.4.

---

## 1.6 Câu hỏi ôn tập

1. `update` trả về gì? Viết câu `UPDATE` trừ tồn kho mà không bao giờ làm tồn kho âm.
2. `DuplicateKeyException` và `DataIntegrityViolationException` liên quan thế nào? Vì sao điều đó hữu ích?
3. Vì sao lấy khóa sinh tự động phải dùng dạng `update` nhận `PreparedStatementCreator`?
4. Giải thích lỗi `The getKey method should only be used when a single key is returned`. Cách sửa?
5. `getKey()` và `getKeyAs(Long.class)` khác nhau gì?
6. Sau khi thêm, nên đọc lại dòng vừa thêm hay không? Nêu lợi và hại.
