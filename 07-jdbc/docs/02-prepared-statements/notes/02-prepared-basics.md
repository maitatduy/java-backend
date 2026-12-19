# 2. PreparedStatement cơ bản

## Mục lục

1. [Tách câu lệnh khỏi dữ liệu](#21-tách-câu-lệnh-khỏi-dữ-liệu)
2. [Tấn công không còn tác dụng](#22-tấn-công-không-còn-tác-dụng)
3. [Các setter](#23-các-setter)
4. [Dùng lại PreparedStatement](#24-dùng-lại-preparedstatement)
5. [Lỗi thiếu tham số](#25-lỗi-thiếu-tham-số)
6. [Câu hỏi ôn tập](#26-câu-hỏi-ôn-tập)

---

## 2.1 Tách câu lệnh khỏi dữ liệu

```java
String sql = "SELECT id FROM app_user WHERE username = ? AND password = ?";
try (PreparedStatement ps = c.prepareStatement(sql)) {
    ps.setString(1, user);
    ps.setString(2, pass);
    try (ResultSet rs = ps.executeQuery()) { return rs.next(); }
}
```

```text
Câu lệnh:  SELECT id FROM app_user WHERE username = ? AND password = ?   ◄─ cố định
Dữ liệu:   1 = "admin"   2 = "' OR '1'='1"                               ◄─ gửi riêng
```

Câu SQL với các dấu `?` được gửi và phân tích **trước**. Dữ liệu được gắn vào sau như giá trị thuần, không bao giờ được hiểu là một phần của lệnh.

---

## 2.2 Tấn công không còn tác dụng

Kết quả thật với cùng dữ liệu ở ghi chú 1:

```text
safe,   password = ' OR '1'='1: false
safe,   correct password: true
safe with O'Brien: false
```

Mật khẩu `' OR '1'='1` giờ chỉ là một chuỗi bình thường, không khớp với mật khẩu nào. `O'Brien` không còn gây lỗi cú pháp, chỉ là không tìm thấy tài khoản.

---

## 2.3 Các setter

Chỉ số tham số bắt đầu từ **1**, theo thứ tự xuất hiện của dấu `?`.

| Setter | Kiểu Java | Ghi chú |
|---|---|---|
| `setString` | `String` | |
| `setInt`, `setLong` | `int`, `long` | Không nhận `null` |
| `setBigDecimal` | `BigDecimal` | Dùng cho tiền |
| `setBoolean` | `boolean` | |
| `setObject` | `LocalDate`, `LocalDateTime`, `Integer`... | Driver tự chọn kiểu SQL |
| `setNull(i, Types.X)` | | Ghi chú 3 |

`setObject` tiện khi viết hàm truy vấn tổng quát nhận `Object... params`. Phần 06 dùng cách này trong DAO.

---

## 2.4 Dùng lại PreparedStatement

Một `PreparedStatement` chạy được nhiều lần với tham số khác nhau. Giá trị đã đặt được giữ lại giữa các lần chạy, nên mỗi lần phải đặt đủ tất cả tham số:

```java
try (PreparedStatement ps = c.prepareStatement(
        "INSERT INTO app_user (username, password, note) VALUES (?, ?, ?)")) {
    for (String u : List.of("binh", "chi")) {
        ps.setString(1, u);
        ps.setString(2, "pw");
        ps.setNull(3, Types.VARCHAR);
        ps.executeUpdate();
    }
}
```

Kết quả thật khi chạy lần hai chỉ đặt lại tham số 1, rồi gọi `clearParameters` trước lần ba:

```text
1 first
2 first
after clearParameters: SQLState=90012
```

Lần hai vẫn dùng giá trị `first` còn sót từ lần một, không báo lỗi gì. Đây là nguồn gốc của lỗi dữ liệu khó phát hiện khi có nhánh `if` quên đặt một tham số.

Dùng lại trong vòng lặp là cách dùng điển hình. Phần 04 kết hợp với batch để thêm nhiều dòng nhanh hơn.

---

## 2.5 Lỗi thiếu tham số

Quên đặt một tham số thì lỗi xảy ra lúc chạy. Kết quả thật:

```text
missing parameter: SQLState=90012 Parameter "#1" is not set; SQL statement:
```

`90012` là mã riêng của H2. Đếm số dấu `?` và số lệnh `set` khi viết câu SQL dài.

---

## 2.6 Câu hỏi ôn tập

1. `PreparedStatement` chống SQL injection theo nguyên lý nào?
2. Với `PreparedStatement`, mật khẩu `' OR '1'='1` cho kết quả gì?
3. Chỉ số tham số bắt đầu từ mấy?
4. `setInt` có nhận `null` không? Dùng gì thay thế?
5. Dùng lại `PreparedStatement` trong vòng lặp cần lưu ý gì?
6. Quên đặt tham số thì lỗi xảy ra lúc biên dịch hay lúc chạy?
