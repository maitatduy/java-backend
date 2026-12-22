# Notes: JSON và DTO

Ghi chú chi tiết cho phần 02-json-and-dtos, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Jackson cơ bản](01-jackson-basics.md) | Jackson chọn thuộc tính thế nào, record, getter tính toán, các annotation hay dùng |
| 2 | [Ngày giờ, số và null](02-dates-numbers-and-nulls.md) | Định dạng ngày giờ, múi giờ, `BigDecimal`, số lớn với JavaScript, cách xử lý `null` |
| 3 | [DTO và ánh xạ](03-dto-and-mapping.md) | Vì sao không trả entity, gán trường tùy ý, DTO cho request và response, cách ánh xạ |
| 4 | [Cạm bẫy khi đọc và ghi JSON](04-json-pitfalls.md) | Ép kiểu ngầm, enum, chữ hoa chữ thường, trường lạ, vòng lặp vô hạn |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các file nên viết, cách chạy, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Jackson, ngày giờ và số, mục 1 đến 12 |
| `images/02-page.png` | DTO và cạm bẫy JSON, mục 13 đến 25 |

## Kiến thức cần có

- Đã xong [phần 01](../../01-rest-controllers/notes/README.md): `@RequestBody`, `ResponseEntity`.
- Java record, `java.time`, `BigDecimal`.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Ở ghi chú 1, viết một class có đủ loại getter, field public, field private rồi xem JSON trả về, đoán trước rồi mới chạy.
3. Ở ghi chú 2, mở công cụ dành cho nhà phát triển của trình duyệt và tự `JSON.parse` một số lớn để thấy mất chính xác.
4. Ghi chú 3 là phần quan trọng nhất cho dự án thật: tự tái hiện việc lộ mật khẩu và gán quyền ADMIN qua entity.
5. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
