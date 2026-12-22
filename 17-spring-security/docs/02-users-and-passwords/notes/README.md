# Notes: User và mật khẩu

Ghi chú chi tiết cho phần 02-users-and-passwords, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [UserDetailsService](01-user-details-service.md) | `UserDetails`, user trong bộ nhớ, tự viết `UserDetailsService`, cờ trạng thái tài khoản |
| 2 | [Băm mật khẩu](02-password-hashing.md) | Vì sao phải băm, muối, BCrypt, chi phí theo strength, các thuật toán khác |
| 3 | [DelegatingPasswordEncoder](03-delegating-password-encoder.md) | Tiền tố `{bcrypt}`, `{noop}`, lỗi thiếu tiền tố, nâng cấp thuật toán |
| 4 | [Sự kiện và tấn công](04-events-and-attacks.md) | Sự kiện đăng nhập, dò tài khoản, dò mật khẩu, khóa tài khoản |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các file nên viết, cách chạy, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | User và băm mật khẩu, mục 1 đến 14 |
| `images/02-page.png` | Encoder, sự kiện và tấn công, mục 15 đến 28 |

## Kiến thức cần có

- Đã xong [phần 01](../../01-architecture/notes/README.md): `DaoAuthenticationProvider`, luồng xác thực.
- Biết hàm băm là gì ở mức "biến dữ liệu thành chuỗi cố định, không đảo ngược được".

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Ở ghi chú 2, tự băm cùng một mật khẩu nhiều lần và đo thời gian với các strength khác nhau.
3. Ở ghi chú 4, thử đăng nhập với user không tồn tại, sai mật khẩu, tài khoản bị khóa và so thông báo.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
