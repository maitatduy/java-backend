# Notes: Cơ chế đăng nhập

Ghi chú chi tiết cho phần 03-authentication-mechanisms, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [HTTP Basic](01-http-basic.md) | Header `Authorization`, Base64, không trạng thái, khi nào hợp |
| 2 | [Form login và session](02-form-login-and-session.md) | Luồng đăng nhập bằng form, cookie `JSESSIONID`, token CSRF, session fixation, logout |
| 3 | [Endpoint đăng nhập JSON](03-json-login-endpoint.md) | `AuthenticationManager`, lưu `SecurityContext` vào session, lỗi đăng nhập không được nhớ |
| 4 | [Response lỗi cho API](04-api-error-responses.md) | `AuthenticationEntryPoint`, `AccessDeniedHandler`, ProblemDetail, bảng mã, session không trạng thái |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các file nên viết, cách chạy, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Basic, form login và session, mục 1 đến 14 |
| `images/02-page.png` | Đăng nhập JSON và lỗi cho API, mục 15 đến 27 |

## Kiến thức cần có

- Đã xong [phần 02](../../02-users-and-passwords/notes/README.md): `UserDetailsService`, `PasswordEncoder`.
- [Phần 04 module 13](../../../../13-spring-boot-rest-api/docs/04-exception-handling/notes/README.md): ProblemDetail.
- Cookie và session HTTP ở mức cơ bản.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Ở ghi chú 2, đi hết luồng form login bằng `curl` với file cookie, ghi lại session id trước và sau đăng nhập.
3. Ở ghi chú 3, viết endpoint đăng nhập sai trước để thấy nó không được nhớ, rồi mới sửa.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
