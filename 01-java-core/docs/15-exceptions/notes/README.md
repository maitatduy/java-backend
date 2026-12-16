# Notes: Xử lý ngoại lệ

Ghi chú chi tiết cho phần 15-exceptions, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Cơ bản về exception](01-exception-basics.md) | Exception là gì, cây `Throwable`, checked và unchecked, stack trace, exception hay gặp |
| 2 | [try, catch, finally](02-try-catch-finally.md) | Bắt exception, nhiều `catch`, multi-catch, `finally`, try-with-resources, suppressed exception |
| 3 | [throw, throws và exception tự định nghĩa](03-throwing-and-custom.md) | `throw`, `throws`, tạo exception riêng, nối nguyên nhân, ném lại, override và exception |
| 4 | [Thực hành tốt với exception](04-best-practices.md) | Không nuốt lỗi, bắt cụ thể, kiểm tra sớm, ghi log, exception trong backend Spring |
| 5 | [Thực hành](05-practice.md) | Các file nên viết, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Cây exception, try, catch và finally, mục 1 đến 10 |
| `images/02-page.png` | throw, exception tự định nghĩa và thực hành tốt, mục 11 đến 20 |

## Kiến thức cần có trước

- [Kế thừa](../../11-inheritance/notes/README.md): cây kế thừa, override.
- [Trừu tượng và interface](../../13-abstraction-and-interfaces/notes/README.md): `AutoCloseable`.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Cố tình gây lỗi rồi đọc kỹ stack trace, tìm dòng code của bạn trong đó.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
