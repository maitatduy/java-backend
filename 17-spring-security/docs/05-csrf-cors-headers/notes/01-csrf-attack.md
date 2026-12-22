# 1. Tấn công CSRF

## Mục lục

1. [Kịch bản tấn công](#11-kịch-bản-tấn-công)
2. [Vì sao tấn công được](#12-vì-sao-tấn-công-được)
3. [Token CSRF chặn thế nào](#13-token-csrf-chặn-thế-nào)
4. [CSRF trong Spring Security](#14-csrf-trong-spring-security)
5. [Khi nào được tắt](#15-khi-nào-được-tắt)
6. [SameSite không thay thế token](#16-samesite-không-thay-thế-token)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Kịch bản tấn công

CSRF, Cross-Site Request Forgery, là giả mạo request từ trang khác:

1. Alice đăng nhập `shop.example`, trình duyệt giữ cookie `JSESSIONID`.
2. Alice mở `evil.example` ở tab khác. Trang này có:

```html
<form action="https://shop.example/account/email" method="POST">
  <input type="hidden" name="email" value="attacker@evil.example">
</form>
<script>document.forms[0].submit()</script>
```

3. Trình duyệt gửi form tới `shop.example` **kèm cookie** của Alice.
4. Server thấy cookie hợp lệ, đổi email tài khoản của Alice. Kẻ tấn công dùng "quên mật khẩu" để chiếm tài khoản.

Alice không bấm gì. Chỉ cần mở trang.

---

## 1.2 Vì sao tấn công được

| Điều kiện | Vì sao |
|---|---|
| Xác thực bằng cookie | Trình duyệt **tự động** gửi cookie theo mọi request tới tên miền đó |
| Request thay đổi dữ liệu là request "đơn giản" | Form HTML gửi `POST` khác nguồn không cần preflight CORS |
| Server không kiểm tra request đến từ đâu | Cookie đúng là đủ |

CORS ở module 13 không chặn được CSRF: CORS chỉ ngăn trang `evil.example` **đọc** response. Request vẫn được gửi và vẫn được xử lý.

---

## 1.3 Token CSRF chặn thế nào

Server sinh một token ngẫu nhiên gắn với session, đưa vào trang của chính mình. Mọi request thay đổi dữ liệu phải gửi lại token đó trong form hoặc header.

| | Trang của bạn | Trang `evil.example` |
|---|---|---|
| Gửi được cookie | Có | Có, trình duyệt tự gửi |
| Đọc được token | Có | **Không**, chính sách cùng nguồn chặn |
| Request hợp lệ | Có | Không |

Kẻ tấn công điều khiển được việc gửi request nhưng không đọc được token, nên không giả mạo được.

---

## 1.4 CSRF trong Spring Security

CSRF **bật mặc định**. `CsrfFilter` kiểm tra mọi request không an toàn:

| Phương thức | Kiểm tra token |
|---|---|
| `GET`, `HEAD`, `OPTIONS`, `TRACE` | Không, vì phải không thay đổi dữ liệu |
| `POST`, `PUT`, `PATCH`, `DELETE` | Có |

Kết quả thật ở phần 03: `POST /login` hay `POST /logout` không có token nhận 403. Kết quả thật ở ghi chú 2: `POST /echo` không có token nhận 403 dù đã đăng nhập bằng Basic.

Vì `GET` không bị kiểm tra, `GET` **không được** thay đổi dữ liệu. Đây là một lý do nữa cho quy tắc phương thức của phần 05 module 13.

---

## 1.5 Khi nào được tắt

| Ứng dụng | CSRF |
|---|---|
| Web render phía server, đăng nhập bằng session | **Bật** |
| Giao diện JavaScript cùng tên miền, đăng nhập bằng cookie session | **Bật**, dùng ghi chú 2 |
| API chỉ nhận header `Authorization: Basic` hoặc `Bearer`, không đặt cookie đăng nhập | Tắt được |
| Gọi giữa các service bằng token | Tắt được |

Câu hỏi quyết định: **trình duyệt có tự động gửi thông tin đăng nhập không?** Cookie thì có, nên cần CSRF. Header `Authorization` do JavaScript tự đặt thì không, trang khác không thể bắt trình duyệt gửi header đó.

Kết quả thật với một chain dùng HTTP Basic, **không** đặt `STATELESS`: đăng nhập Basic không trả `Set-Cookie`, và request sau chỉ gửi cookie nhận 401. Spring Security 6 không lưu đăng nhập Basic vào session, nên API chỉ dùng Basic không có cookie nào để kẻ tấn công lợi dụng.

Cẩn thận với cấu hình lẫn lộn: cùng một chain vừa có Basic, vừa có form login hay endpoint đăng nhập JSON lưu session như phần 03. Khi đó cookie session **có** xác thực được request, và tắt CSRF cho chain đó là mở cửa cho tấn công.

---

## 1.6 SameSite không thay thế token

Thuộc tính cookie `SameSite` bảo trình duyệt không gửi cookie trong request từ trang khác:

| Giá trị | Gửi cookie khi request đến từ trang khác |
|---|---|
| `Strict` | Không bao giờ |
| `Lax` | Chỉ khi điều hướng `GET` cấp cao nhất, ví dụ bấm link |
| `None` | Luôn gửi, bắt buộc kèm `Secure` |

Theo tài liệu, nhiều trình duyệt coi cookie không khai báo là `Lax`, giảm phần lớn CSRF. Nhưng:

- Trình duyệt cũ không hỗ trợ.
- Trang con cùng tên miền gốc, ví dụ `blog.shop.example` bị chiếm, vẫn được coi là cùng site.
- `Lax` vẫn cho `GET` đi qua, nên `GET` thay đổi dữ liệu vẫn bị tấn công.

`SameSite` là lớp phòng thủ thêm. Token CSRF vẫn là lớp chính khi dùng cookie.

---

## 1.7 Câu hỏi ôn tập

1. Mô tả một cuộc tấn công CSRF đổi email tài khoản.
2. Ba điều kiện nào làm CSRF xảy ra được?
3. Vì sao CORS không chặn được CSRF?
4. Token CSRF chặn tấn công thế nào?
5. Spring kiểm tra token với những phương thức nào? Hệ quả với `GET`?
6. Khi nào được tắt CSRF? Câu hỏi quyết định là gì?
