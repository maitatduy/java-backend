# Notes: Lỗi bảo mật với JWT

Ghi chú chi tiết cho phần 04-security-pitfalls, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Tấn công chữ ký](01-signature-attacks.md) | Sửa payload, `alg none`, nhầm thuật toán, cách Spring chặn |
| 2 | [Khóa yếu](02-weak-secrets.md) | Dò khóa HS256 ngoại tuyến, đo tốc độ thật, khóa bị lộ |
| 3 | [Xoay khóa và JWKS](03-key-rotation.md) | `kid` lạ, bộ nhớ đệm JWKS, quy trình xoay khóa an toàn |
| 4 | [Lưu và làm lộ token](04-token-storage-and-leaks.md) | Payload ai cũng đọc, localStorage hay cookie, log, URL |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các file nên viết, cách chạy, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Tấn công chữ ký và khóa yếu, mục 1 đến 16 |
| `images/02-page.png` | Xoay khóa và làm lộ token, mục 17 đến 30 |

## Kiến thức cần có

- Đã xong [phần 02](../../02-resource-server/notes/README.md) và [phần 03](../../03-refresh-and-revocation/notes/README.md).
- Module 17 Spring Security phần 05: CSRF, CORS, XSS và header bảo mật.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Tự tạo từng loại token tấn công bằng script ở ghi chú 1, chỉ trên ứng dụng của chính bạn.
3. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
