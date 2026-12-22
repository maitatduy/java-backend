# 4. Lưu và làm lộ token

## Mục lục

1. [Payload ai cũng đọc](#41-payload-ai-cũng-đọc)
2. [Token trong URL và log](#42-token-trong-url-và-log)
3. [Lưu token ở trình duyệt](#43-lưu-token-ở-trình-duyệt)
4. [Token trong cookie thì sao](#44-token-trong-cookie-thì-sao)
5. [Danh sách kiểm tra](#45-danh-sách-kiểm-tra)
6. [Câu hỏi ôn tập](#46-câu-hỏi-ôn-tập)

---

## 4.1 Payload ai cũng đọc

Phần 00 ghi chú 2 đã giải mã token không cần khóa. Những thứ **không** được đặt vào payload:

| Dữ liệu | Vì sao |
|---|---|
| Mật khẩu, kể cả bản băm | Lộ token là lộ |
| Số điện thoại, địa chỉ, số căn cước | Dữ liệu cá nhân, đi qua log, công cụ giám sát |
| Quyền nội bộ chi tiết | Cho kẻ tấn công bản đồ hệ thống |
| Dữ liệu lớn | Gửi kèm mọi request |

Token nên chỉ có định danh và quyền tối thiểu. Cần thêm thông tin thì service tự tra theo `sub`.

---

## 4.2 Token trong URL và log

Kết quả thật: `GET /api/me?access_token=...` trả **401**. Spring mặc định không đọc token từ query.

Đừng bật lại. URL xuất hiện ở:

- Log truy cập của máy chủ, proxy, cân bằng tải.
- Lịch sử trình duyệt.
- Header `Referer` khi trang gọi tài nguyên bên ngoài.

Log ứng dụng cũng hay làm lộ token:

```java
log.info("Request headers: {}", headers);   // in cả Authorization: Bearer eyJ...
```

Khi ghi log request, che header `Authorization` và các trường `access_token`, `refresh_token`, `password`.

---

## 4.3 Lưu token ở trình duyệt

| Nơi lưu | XSS đọc được | Trình duyệt tự gửi, cần chống CSRF | Mất khi tải lại trang |
|---|---|---|---|
| `localStorage` | Có | Không | Không |
| Biến JavaScript trong bộ nhớ | Có, khi XSS đang chạy | Không | Có |
| Cookie `HttpOnly` | Không | Có | Không |

Không có lựa chọn hoàn hảo. XSS là mối đe dọa lớn nhất: script lạ chạy trong trang thì đọc được `localStorage` và gửi token đi. Theo tài liệu của OWASP, cách thường được khuyên cho giao diện chạy trên trình duyệt:

- Access token giữ trong **bộ nhớ**, sống ngắn.
- Refresh token trong cookie `HttpOnly`, `Secure`, `SameSite=Strict`, `Path=/auth/refresh`.
- Tải lại trang thì gọi `/auth/refresh` để lấy access token mới.

Và luôn có CSP như module 17 phần 05 để giảm khả năng XSS.

---

## 4.4 Token trong cookie thì sao

Đặt JWT vào cookie để trình duyệt tự gửi: đây là session cookie có chữ ký. Bạn nhận lại mọi vấn đề của cookie:

- Phải chống CSRF như module 17 phần 05, vì trình duyệt tự gửi cookie.
- Cookie bị giới hạn kích thước khoảng 4 KB.
- Mất ưu điểm thu hồi dễ của session, vì vẫn là JWT.

Nếu giao diện và API cùng nguồn, chỉ phục vụ trình duyệt, session của module 17 thường đơn giản hơn JWT trong cookie. Resource server của Spring mặc định đọc token từ header, không đọc cookie.

---

## 4.5 Danh sách kiểm tra

| Mục | Phần |
|---|---|
| Khai báo đúng một thuật toán trong decoder | Ghi chú 1 |
| Khóa HS256 là byte ngẫu nhiên, không trong repo | Ghi chú 2, phần 01 |
| Kiểm tra `exp`, `iss`, nếu cần `aud` | Phần 02 ghi chú 3 |
| Access token 5 đến 15 phút, refresh token xoay vòng | Phần 03 |
| Không đặt dữ liệu nhạy cảm vào payload | Ghi chú này |
| Không nhận token qua URL, che token trong log | Ghi chú này |
| Có quy trình xoay khóa, đã thử ít nhất một lần | Ghi chú 3 |
| Có test cho token hỏng, hết hạn, thiếu quyền | Phần 05 |

---

## 4.6 Câu hỏi ôn tập

1. Kể ba loại dữ liệu không được đặt vào payload.
2. Vì sao không gửi token trong query string?
3. So sánh `localStorage`, bộ nhớ và cookie `HttpOnly` để giữ token.
4. Đặt JWT trong cookie thì phải xử lý thêm gì?
5. Chọn năm mục quan trọng nhất trong danh sách kiểm tra và giải thích.
