# 1. Vì sao dùng token

## Mục lục

1. [Nhắc lại session](#11-nhắc-lại-session)
2. [Token tự mang thông tin](#12-token-tự-mang-thông-tin)
3. [So sánh session và JWT](#13-so-sánh-session-và-jwt)
4. [Khi nào không nên dùng JWT](#14-khi-nào-không-nên-dùng-jwt)
5. [Module này xây gì](#15-module-này-xây-gì)
6. [Câu hỏi ôn tập](#16-câu-hỏi-ôn-tập)

---

## 1.1 Nhắc lại session

Ở module 17, đăng nhập bằng form hay JSON tạo ra một session trên máy chủ:

```text
POST /login         -> Set-Cookie: JSESSIONID=F8C61302...
GET  /me + cookie   -> máy chủ tra session F8C61302 -> biết là alice
```

Máy chủ **nhớ** người dùng. Cookie chỉ là một con trỏ tới bộ nhớ đó. Cách này đơn giản và an toàn, nhưng có ba điểm khó:

| Điểm khó | Vì sao |
|---|---|
| Nhiều máy chủ | Máy chủ B không có session do máy chủ A tạo, cần Spring Session hoặc sticky session |
| Nhiều service | Service đơn hàng muốn biết user là ai phải hỏi lại service đăng nhập |
| Client không phải trình duyệt | Ứng dụng di động, service khác không quen làm việc với cookie |

---

## 1.2 Token tự mang thông tin

JWT, viết tắt của JSON Web Token, đảo ngược cách làm: máy chủ không nhớ gì, mà **ghi thông tin vào token và ký** lên đó.

```text
POST /auth/token + Basic alice   -> {"access_token":"eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJhbGljZSIs..."}
GET  /api/me + Bearer eyJ...     -> kiểm tra chữ ký, đọc "sub":"alice" -> biết là alice
```

Máy chủ nhận token chỉ cần **khóa để kiểm tra chữ ký**. Không cần cơ sở dữ liệu, không cần hỏi service khác. Đây là ý nghĩa của từ không trạng thái: mỗi request tự mang đủ thông tin để xác thực.

Chữ ký đảm bảo hai điều:

- Token do máy chủ có khóa tạo ra.
- Nội dung không bị sửa sau khi ký.

Chữ ký **không** che giấu nội dung. Ai có token cũng đọc được bên trong, ghi chú 2 cho thấy kết quả thật.

---

## 1.3 So sánh session và JWT

| Tiêu chí | Session | JWT |
|---|---|---|
| Máy chủ lưu gì | Toàn bộ trạng thái đăng nhập | Không gì, chỉ giữ khóa |
| Mở rộng nhiều máy chủ | Cần chia sẻ session | Mọi máy chủ có khóa đều kiểm tra được |
| Đăng xuất ngay | Xóa session là xong | Khó, token còn hạn vẫn dùng được, xem phần 03 |
| Đổi quyền ngay | Có hiệu lực ở request sau | Chỉ có hiệu lực khi token mới được cấp |
| Kích thước mỗi request | Cookie khoảng 40 byte | Token vài trăm byte, kết quả thật 265 đến 579 ký tự |
| Gửi kèm | Trình duyệt tự gửi cookie | Client tự thêm header, không bị CSRF |

Kết quả thật ở phần 03: sau khi đăng xuất, access token cũ gọi `GET /api/me` vẫn trả **200**. Đây là cái giá của việc máy chủ không nhớ gì.

---

## 1.4 Khi nào không nên dùng JWT

JWT không phải lúc nào cũng tốt hơn session:

- **Một ứng dụng web, một máy chủ, giao diện cùng nguồn:** session với cookie `HttpOnly` đơn giản và an toàn hơn. Module 17 đã đủ.
- **Cần thu hồi ngay lập tức:** khóa tài khoản phải có hiệu lực tức thì, ví dụ ngân hàng. Bạn sẽ phải thêm danh sách thu hồi, tức là quay lại có trạng thái.
- **Muốn lưu nhiều dữ liệu người dùng:** token gửi kèm mọi request, càng to càng tốn băng thông.

JWT hợp với:

- API cho ứng dụng di động hoặc nhiều loại client.
- Nhiều service cần tự kiểm tra danh tính mà không gọi nhau.
- Hệ thống có máy chủ xác thực riêng, như OAuth2 ở module 19.

---

## 1.5 Module này xây gì

| Phần | Nội dung |
|---|---|
| 00 | Cấu trúc JWT, thuật toán ký, luồng Bearer |
| 01 | Tự cấp token bằng `JwtEncoder` với HS256 và RS256 |
| 02 | Resource server kiểm tra token, lỗi kiểm tra, ánh xạ quyền |
| 03 | Refresh token, xoay vòng, thu hồi |
| 04 | Các lỗi bảo mật hay gặp với JWT và cách Spring chặn |
| 05 | Kiểm thử API dùng JWT |

Toàn bộ module dùng `spring-boot-starter-oauth2-resource-server` của Spring Boot 3.5, Spring Security 6.5. Không dùng thư viện jjwt: Spring đã có sẵn Nimbus JOSE JWT để ký và kiểm tra.

---

## 1.6 Câu hỏi ôn tập

1. Session lưu trạng thái ở đâu, JWT lưu ở đâu?
2. Chữ ký JWT đảm bảo điều gì, không đảm bảo điều gì?
3. Vì sao đăng xuất với JWT khó hơn với session?
4. Kể hai trường hợp nên dùng session thay vì JWT.
5. Vì sao JWT gửi qua header không bị CSRF như cookie?
