# Notes: Resource server

Ghi chú chi tiết cho phần 02-resource-server, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Cấu hình resource server](01-configuring-resource-server.md) | `oauth2ResourceServer`, `JwtDecoder`, filter Bearer, cấu hình bằng thuộc tính |
| 2 | [Lỗi khi kiểm tra token](02-validation-errors.md) | Mọi thông báo lỗi thật trong `WWW-Authenticate`, lỗi tiếng Việt bị thay |
| 3 | [Validator](03-validators.md) | Hạn và độ lệch đồng hồ 60 giây, issuer, validator tự viết |
| 4 | [Ánh xạ quyền](04-authorities-mapping.md) | Tiền tố `SCOPE_`, claim `roles`, converter tự viết, đọc `Jwt` trong controller |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các file nên viết, cách chạy, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Cấu hình và lỗi kiểm tra, mục 1 đến 13 |
| `images/02-page.png` | Validator và ánh xạ quyền, mục 14 đến 27 |

## Kiến thức cần có

- Đã xong [phần 01](../../01-issuing-tokens/notes/README.md): cấp token HS256 và RS256.
- Module 17 Spring Security: phân quyền bằng `hasAuthority`, `hasRole`, `@PreAuthorize`.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Tự làm hỏng token theo từng cách ở ghi chú 2 và đọc header `WWW-Authenticate`.
3. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
