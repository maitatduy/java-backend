# 2. Băm mật khẩu

## Mục lục

1. [Không bao giờ lưu mật khẩu gốc](#21-không-bao-giờ-lưu-mật-khẩu-gốc)
2. [Vì sao MD5 và SHA không đủ](#22-vì-sao-md5-và-sha-không-đủ)
3. [BCrypt](#23-bcrypt)
4. [Cùng mật khẩu, khác bản băm](#24-cùng-mật-khẩu-khác-bản-băm)
5. [Strength và thời gian](#25-strength-và-thời-gian)
6. [Các thuật toán khác](#26-các-thuật-toán-khác)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 Không bao giờ lưu mật khẩu gốc

Cơ sở dữ liệu có thể bị lộ qua lỗi SQL injection, bản sao lưu để quên, nhân viên tò mò. Người dùng lại hay dùng một mật khẩu cho nhiều trang. Lưu mật khẩu gốc là làm lộ cả tài khoản ngân hàng của họ.

| Cách lưu | Lộ cơ sở dữ liệu thì |
|---|---|
| Chữ thường | Đọc được ngay |
| Mã hóa có khóa | Lộ khóa là đọc được hết |
| Băm | Không đảo ngược được, chỉ có thể đoán thử |

Băm là hàm một chiều: từ mật khẩu ra bản băm thì dễ, ngược lại thì không. Khi đăng nhập, băm mật khẩu vừa nhập rồi so với bản đã lưu.

---

## 2.2 Vì sao MD5 và SHA không đủ

MD5 và SHA-256 được thiết kế để **nhanh**. Theo các bài đo công khai, một card đồ họa thử được hàng tỉ bản băm SHA-256 mỗi giây. Hai vấn đề:

| Vấn đề | Hậu quả |
|---|---|
| Quá nhanh | Thử hết mọi mật khẩu tám ký tự trong thời gian ngắn |
| Không có muối | Cùng mật khẩu cho cùng bản băm, dùng bảng tính sẵn tra ngược được |

Thuật toán băm mật khẩu cần **chậm có chủ đích** và có **muối**, tức một chuỗi ngẫu nhiên riêng cho từng user, trộn vào trước khi băm.

---

## 2.3 BCrypt

```java
PasswordEncoder enc = new BCryptPasswordEncoder();
String hash = enc.encode("matkhau1");
boolean ok  = enc.matches("matkhau1", hash);
```

Kết quả thật:

```text
$2a$10$xooi8phuy55w/GdcsG2U0upbjNpPKXghYz8hDoH/J8J0VDXVSkrcq
```

| Phần | Ý nghĩa |
|---|---|
| `$2a$` | Phiên bản thuật toán BCrypt |
| `10$` | Strength, tức chi phí |
| 22 ký tự tiếp theo | Muối, sinh ngẫu nhiên |
| 31 ký tự cuối | Bản băm |

Bản băm luôn dài 60 ký tự. Muối nằm ngay trong chuỗi, nên không cần cột riêng để lưu muối.

---

## 2.4 Cùng mật khẩu, khác bản băm

Kết quả thật, băm `matkhau1` hai lần:

```json
{"h1":"$2a$10$xooi8phuy55w/GdcsG2U0upbjNpPKXghYz8hDoH/J8J0VDXVSkrcq",
 "h2":"$2a$10$ZN7kHwLson5Fh/8P6r232uPKwteBD9Lgbg/ZhRrNE9UH2nSkmpVTG",
 "same":false,"matches":true,"length":60}
```

Hai bản băm khác nhau vì muối khác nhau, nhưng `matches` vẫn đúng: nó đọc muối từ bản băm đã lưu và băm lại mật khẩu nhập vào với chính muối đó.

Hệ quả quan trọng: **không thể** tìm user bằng `WHERE password_hash = encode(input)`. Luôn tìm theo tên đăng nhập rồi gọi `matches`.

---

## 2.5 Strength và thời gian

Kết quả thật, thời gian băm một lần trên máy thử:

| Strength | Thời gian |
|---|---|
| 4 | 4 ms |
| 10, mặc định | 164 ms |
| 12 | 789 ms |
| 14 | 2337 ms |

Mỗi lần tăng strength một đơn vị, thời gian gấp đôi. Với kẻ tấn công cũng vậy: thời gian dò mật khẩu gấp đôi.

Chọn strength sao cho một lần băm mất khoảng vài trăm mili giây trên máy chủ thật. Quá cao thì endpoint đăng nhập thành điểm yếu: vài chục request cùng lúc là chiếm hết CPU.

---

## 2.6 Các thuật toán khác

| Thuật toán | Lớp Spring | Ghi chú |
|---|---|---|
| BCrypt | `BCryptPasswordEncoder` | Mặc định của Spring, phổ biến nhất |
| Argon2 | `Argon2PasswordEncoder` | Theo tài liệu, được OWASP khuyến nghị hàng đầu, cần thư viện Bouncy Castle |
| SCrypt | `SCryptPasswordEncoder` | Tốn nhiều bộ nhớ, khó chạy song song trên card đồ họa |
| PBKDF2 | `Pbkdf2PasswordEncoder` | Dùng khi cần chuẩn FIPS |
| Không băm | `NoOpPasswordEncoder` | Chỉ để thử, đã bị đánh dấu deprecated |

BCrypt chỉ dùng 72 byte đầu của mật khẩu. Kết quả thật với mật khẩu 73 byte: `IllegalArgumentException: password cannot be more than 72 bytes`. Với tiếng Việt, một ký tự có dấu chiếm hai hoặc ba byte.

---

## 2.7 Câu hỏi ôn tập

1. Vì sao không lưu mật khẩu gốc, cũng không mã hóa có khóa?
2. Vì sao SHA-256 không phù hợp để băm mật khẩu?
3. Muối là gì? BCrypt lưu muối ở đâu?
4. Vì sao băm cùng mật khẩu hai lần ra hai chuỗi khác nhau mà `matches` vẫn đúng?
5. Tăng strength từ 10 lên 12 thì thời gian thay đổi thế nào? Chọn strength ra sao?
6. Vì sao không tìm user bằng bản băm của mật khẩu?
