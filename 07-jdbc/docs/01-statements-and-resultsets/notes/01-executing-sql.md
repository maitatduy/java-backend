# 1. Ba cách thực thi câu SQL

## Mục lục

1. [Statement là gì](#11-statement-là-gì)
2. [executeUpdate](#12-executeupdate)
3. [executeQuery](#13-executequery)
4. [execute](#14-execute)
5. [Chọn method nào](#15-chọn-method-nào)
6. [Câu hỏi ôn tập](#16-câu-hỏi-ôn-tập)

---

## 1.1 Statement là gì

`Statement` là đối tượng gửi một câu SQL tới cơ sở dữ liệu và nhận kết quả về. Tạo từ `Connection`:

```java
try (Connection c = DriverManager.getConnection("jdbc:h2:mem:s1", "sa", "");
     Statement st = c.createStatement()) {
    ...
}
```

Một `Statement` dùng lại được cho nhiều câu SQL. Phần này dùng `Statement` với câu SQL cố định. Khi câu SQL chứa dữ liệu do người dùng nhập, phải dùng `PreparedStatement`, phần 02.

---

## 1.2 executeUpdate

Dùng cho `INSERT`, `UPDATE`, `DELETE`. Trả về **số dòng bị ảnh hưởng**. Kết quả thật:

```text
executeUpdate(INSERT 3 rows) = 3
executeUpdate(UPDATE ... WHERE points < 100) = 2
executeUpdate(DELETE WHERE id = 99) = 0
```

Số dòng là thông tin quan trọng:

| Giá trị | Ý nghĩa thường gặp |
|---|---|
| `0` khi `UPDATE ... WHERE id = ?` | Không tìm thấy bản ghi, nên báo "không tồn tại" |
| `1` | Đúng một bản ghi được sửa |
| Lớn hơn mong đợi | Điều kiện `WHERE` sai, có thể đã sửa nhầm nhiều dòng |

`DELETE` không khớp dòng nào **không** ném exception, chỉ trả về 0. Code phải tự kiểm tra.

---

## 1.3 executeQuery

Dùng cho `SELECT`. Trả về một `ResultSet`:

```java
try (ResultSet rs = st.executeQuery("SELECT * FROM customer ORDER BY id")) {
    while (rs.next()) { ... }
}
```

Ghi chú 2 đi vào chi tiết cách đọc `ResultSet`.

---

## 1.4 execute

`execute` chạy câu SQL bất kỳ và trả về `boolean`: `true` nếu kết quả là một `ResultSet`, `false` nếu là số dòng hoặc không có gì. Kết quả thật:

```text
execute(CREATE) returns false
execute(SELECT) returns true, count=3
```

Khi trả `true`, lấy kết quả bằng `st.getResultSet()`. Khi trả `false`, lấy số dòng bằng `st.getUpdateCount()`.

`execute` hợp với công cụ chạy câu SQL không biết trước loại, ví dụ chạy file script. Code ứng dụng thường biết rõ câu lệnh nên dùng hai method kia cho rõ ràng.

---

## 1.5 Chọn method nào

| Loại câu SQL | Method | Trả về |
|---|---|---|
| `SELECT` | `executeQuery` | `ResultSet` |
| `INSERT`, `UPDATE`, `DELETE` | `executeUpdate` | Số dòng bị ảnh hưởng |
| `CREATE`, `DROP`, `ALTER` | `execute` hoặc `executeUpdate` | `false`, hoặc 0 |
| Không biết trước | `execute` | `boolean` |

---

## 1.6 Câu hỏi ôn tập

1. `executeUpdate` trả về gì? Giá trị 0 nghĩa là gì?
2. `DELETE` không khớp dòng nào có ném exception không?
3. `execute` trả về `true` khi nào?
4. Sau `execute`, lấy kết quả bằng method nào?
5. Vì sao nên kiểm tra số dòng trả về của `UPDATE ... WHERE id = ?`?
6. Khi nào không được dùng `Statement` mà phải dùng `PreparedStatement`?
