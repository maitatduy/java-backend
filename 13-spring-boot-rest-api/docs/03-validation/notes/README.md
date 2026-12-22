# Notes: Validation

Ghi chú chi tiết cho phần 03-validation, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Bean Validation cơ bản](01-bean-validation.md) | Vì sao cần validation, `@Valid`, các constraint hay dùng, `BindingResult`, lỗi 400 mặc định |
| 2 | [Lồng nhau và tham số](02-nested-and-parameters.md) | Đối tượng lồng nhau, danh sách, validate `@PathVariable` và `@RequestParam`, bẫy `@Validated` trên class |
| 3 | [Constraint tự viết và groups](03-custom-and-groups.md) | Tự viết constraint, kiểm tra liên trường, groups cho tạo và sửa |
| 4 | [Thông điệp lỗi](04-messages.md) | Thuộc tính `message`, `ValidationMessages.properties` tiếng Việt, ngôn ngữ theo `Accept-Language` |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các file nên viết, cách chạy, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Bean Validation cơ bản, mục 1 đến 12 |
| `images/02-page.png` | Lồng nhau, tự viết và thông điệp, mục 13 đến 24 |

## Kiến thức cần có

- Đã xong [phần 02](../../02-json-and-dtos/notes/README.md): DTO dạng record, các cạm bẫy khi đọc JSON.
- Annotation trong Java, interface generic.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Ở ghi chú 1, gửi cùng một thân request sai vào endpoint có và không có `@Valid` để thấy khác biệt.
3. Ở ghi chú 2, thử bỏ `@Valid` trên trường lồng nhau và xem lỗi nào bị bỏ sót.
4. Ghi chú 3 và 4 là phần dùng nhiều trong dự án thật: tự viết ít nhất một constraint và một file thông điệp tiếng Việt.
5. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
