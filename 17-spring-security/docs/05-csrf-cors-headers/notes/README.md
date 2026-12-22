# Notes: CSRF, CORS và header bảo mật

Ghi chú chi tiết cho phần 05-csrf-cors-headers, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Tấn công CSRF](01-csrf-attack.md) | Cách tấn công, vì sao cookie là điểm yếu, khi nào được tắt CSRF |
| 2 | [CSRF cho ứng dụng một trang](02-csrf-for-spa.md) | Token trong cookie, token được che, header `X-XSRF-TOKEN`, token chỉ sinh khi cần |
| 3 | [CORS khi có Spring Security](03-cors-with-security.md) | Preflight bị 401, `http.cors()`, cookie khi gọi khác nguồn |
| 4 | [Header bảo mật](04-security-headers.md) | Header mặc định, Content-Security-Policy, HSTS, cookie `Secure` và `SameSite` |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các file nên viết, cách chạy, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Tấn công CSRF và token, mục 1 đến 13 |
| `images/02-page.png` | Token cho SPA, CORS và header, mục 14 đến 27 |

## Kiến thức cần có

- Đã xong [phần 03](../../03-authentication-mechanisms/notes/README.md): session, cookie, form login.
- [CORS ở phần 07 module 13](../../../../13-spring-boot-rest-api/docs/07-docs-and-clients/notes/03-cors.md): chính sách cùng nguồn, preflight.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Ở ghi chú 1, tự viết một trang HTML gửi form tới ứng dụng của bạn từ một cổng khác để thấy CSRF thật.
3. Ở ghi chú 2 và 3, thử bằng `curl` trước rồi mới thử bằng trình duyệt.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
