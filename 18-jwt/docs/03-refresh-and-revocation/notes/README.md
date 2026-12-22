# Notes: Refresh và thu hồi

Ghi chú chi tiết cho phần 03-refresh-and-revocation, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Thời gian sống của token](01-token-lifetime.md) | Token ngắn hay dài, đăng xuất mà token vẫn chạy |
| 2 | [Refresh token](02-refresh-tokens.md) | Token mờ ngẫu nhiên, lưu bản băm, endpoint `/auth/refresh` |
| 3 | [Xoay vòng và phát hiện dùng lại](03-rotation-and-reuse.md) | Mỗi lần refresh đổi token, dùng lại token cũ thu hồi cả họ |
| 4 | [Thu hồi access token](04-revoking-access-tokens.md) | Danh sách `jti`, phiên bản token theo user, chi phí của mỗi cách |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các file nên viết, cách chạy, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Thời gian sống và refresh token, mục 1 đến 13 |
| `images/02-page.png` | Xoay vòng và thu hồi, mục 14 đến 28 |

## Kiến thức cần có

- Đã xong [phần 02](../../02-resource-server/notes/README.md): resource server, validator tự viết.
- Module 17 Spring Security phần 02: băm dữ liệu bí mật trước khi lưu.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Chạy lại kịch bản dùng lại refresh token ở ghi chú 3 và đọc từng response.
3. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
