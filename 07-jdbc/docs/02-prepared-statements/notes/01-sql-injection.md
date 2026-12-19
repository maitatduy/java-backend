# 1. SQL injection

## Mục lục

1. [Ghép chuỗi SQL](#11-ghép-chuỗi-sql)
2. [Đăng nhập không cần mật khẩu](#12-đăng-nhập-không-cần-mật-khẩu)
3. [Cắt bỏ phần còn lại bằng chú thích](#13-cắt-bỏ-phần-còn-lại-bằng-chú-thích)
4. [Dữ liệu hợp lệ cũng làm hỏng câu SQL](#14-dữ-liệu-hợp-lệ-cũng-làm-hỏng-câu-sql)
5. [Vì sao đây là lỗi nghiêm trọng](#15-vì-sao-đây-là-lỗi-nghiêm-trọng)
6. [Câu hỏi ôn tập](#16-câu-hỏi-ôn-tập)

---

## 1.1 Ghép chuỗi SQL

Cách viết tự nhiên nhưng sai:

```java
String sql = "SELECT id FROM app_user WHERE username = '" + user
           + "' AND password = '" + pass + "'";
try (Statement st = c.createStatement(); ResultSet rs = st.executeQuery(sql)) {
    return rs.next();     // có dòng: đăng nhập thành công
}
```

Dữ liệu người dùng trở thành **một phần của câu SQL**. Cơ sở dữ liệu không phân biệt được đâu là lệnh do lập trình viên viết, đâu là dữ liệu do người dùng gõ.

Ghi chú: ví dụ lưu mật khẩu dạng chữ thường cho ngắn gọn. Ứng dụng thật phải lưu hash của mật khẩu.

---

## 1.2 Đăng nhập không cần mật khẩu

Kết quả thật, in kèm câu SQL thực sự được gửi đi:

```text
  SQL sent: SELECT id FROM app_user WHERE username = 'admin' AND password = 's3cret'
unsafe, correct password: true
  SQL sent: SELECT id FROM app_user WHERE username = 'admin' AND password = 'nope'
unsafe, wrong password:   false
  SQL sent: SELECT id FROM app_user WHERE username = 'admin' AND password = '' OR '1'='1'
unsafe, password = ' OR '1'='1: true
```

Mật khẩu `' OR '1'='1` đóng dấu nháy sớm và thêm điều kiện luôn đúng. Vì `AND` ưu tiên hơn `OR`, điều kiện trở thành `(username = 'admin' AND password = '') OR '1'='1'`, đúng với mọi dòng.

---

## 1.3 Cắt bỏ phần còn lại bằng chú thích

```text
  SQL sent: SELECT id FROM app_user WHERE username = 'admin' --' AND password = 'anything'
unsafe, username = admin' --: true
```

`--` mở đầu chú thích trong SQL. Toàn bộ phần kiểm tra mật khẩu bị biến thành chú thích. Kẻ tấn công chỉ cần biết tên tài khoản.

---

## 1.4 Dữ liệu hợp lệ cũng làm hỏng câu SQL

Không cần kẻ tấn công: một người tên `O'Brien` cũng làm hỏng câu SQL ghép chuỗi. Kết quả thật:

```text
  SQL sent: SELECT id FROM app_user WHERE username = 'O'Brien' AND password = 'x'
unsafe with O'Brien: JdbcSQLSyntaxErrorException SQLState=42000
```

Lỗi cú pháp với dữ liệu bình thường là dấu hiệu chắc chắn code đang ghép chuỗi.

---

## 1.5 Vì sao đây là lỗi nghiêm trọng

| Kẻ tấn công có thể | Ví dụ |
|---|---|
| Vượt qua đăng nhập | Mục 1.2 và 1.3 |
| Đọc dữ liệu không được phép | Thêm `UNION SELECT` lấy bảng khác |
| Sửa, xóa dữ liệu | Nếu driver cho chạy nhiều câu trong một lần gọi |

Cách phòng chống SQL injection chuẩn rất đơn giản: **không bao giờ ghép dữ liệu vào câu SQL**, dùng `PreparedStatement`, ghi chú 2.

Tự "lọc" dấu nháy bằng `replace("'", "''")` không phải cách phòng chống đáng tin: dễ sót trường hợp và khác nhau giữa các cơ sở dữ liệu.

---

## 1.6 Câu hỏi ôn tập

1. SQL injection xảy ra khi nào?
2. Giải thích vì sao mật khẩu `' OR '1'='1` đăng nhập được.
3. Tên đăng nhập `admin' --` hoạt động thế nào?
4. Vì sao tên `O'Brien` làm hỏng câu SQL ghép chuỗi?
5. Kể ba hậu quả của SQL injection.
6. Vì sao tự thay dấu nháy không phải cách phòng chống tốt?
