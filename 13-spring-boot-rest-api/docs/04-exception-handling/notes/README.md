# Notes: Xử lý lỗi

Ghi chú chi tiết cho phần 04-exception-handling, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Xử lý lỗi mặc định](01-default-error-handling.md) | Đường dẫn `/error`, thân lỗi mặc định, `server.error.include-*`, `ResponseStatusException`, `@ResponseStatus` |
| 2 | [@ExceptionHandler và @RestControllerAdvice](02-exception-handler-and-advice.md) | Bắt ngoại lệ tập trung, trả danh sách lỗi validation, bẫy bắt `Exception` |
| 3 | [ProblemDetail](03-problem-detail.md) | Chuẩn RFC 9457, `spring.mvc.problemdetails.enabled`, `ResponseEntityExceptionHandler` |
| 4 | [Thiết kế lỗi cho API](04-error-design.md) | Chọn mã trạng thái, mã lỗi ổn định, không lộ thông tin nội bộ, ghi log đúng cách |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các file nên viết, cách chạy, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Lỗi mặc định và advice, mục 1 đến 12 |
| `images/02-page.png` | ProblemDetail và lưới an toàn, mục 13 đến 24 |

## Kiến thức cần có

- Đã xong [phần 03](../../03-validation/notes/README.md): ba ngoại lệ validation.
- Ngoại lệ trong Java: checked và unchecked, kế thừa ngoại lệ.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Ở ghi chú 1, gọi cùng một loạt request lỗi và ghi lại thân response mặc định, sau đó bật từng thuộc tính `server.error.include-*` để thấy điều gì bị lộ ra.
3. Ở ghi chú 2, viết một handler bắt `Exception` rồi gọi lại các request 404, 405 để thấy chúng biến thành 500.
4. Ghi chú 3 là cách nên dùng trong dự án thật: chuyển toàn bộ lỗi sang ProblemDetail.
5. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
