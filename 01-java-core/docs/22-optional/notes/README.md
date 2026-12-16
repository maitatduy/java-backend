# Notes: Optional

Ghi chú chi tiết cho phần 22-optional, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Vì sao cần Optional](01-why-optional.md) | Vấn đề của `null`, Optional là gì, cách tạo `of`, `ofNullable`, `empty` |
| 2 | [Lấy giá trị](02-getting-values.md) | `isPresent`, `get`, `orElse` và `orElseGet`, `orElseThrow`, `ifPresent`, `ifPresentOrElse`, `or` |
| 3 | [Biến đổi Optional](03-transforming-optional.md) | `map`, `flatMap`, `filter`, `stream`, nối chuỗi thay cho `if` lồng nhau, `OptionalInt` |
| 4 | [Dùng Optional đúng cách](04-optional-best-practices.md) | Dùng ở đâu, không dùng ở đâu, anti-pattern, Optional trong Spring, các cách khác để xử lý `null` |
| 5 | [Thực hành](05-practice.md) | Các file nên viết, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Vấn đề `null`, tạo và lấy giá trị, mục 1 đến 10 |
| `images/02-page.png` | Biến đổi và dùng đúng cách, mục 11 đến 20 |

## Kiến thức cần có trước

- [Exception](../../15-exceptions/notes/README.md): `NullPointerException`, ném exception nghiệp vụ.
- [Lambda và functional interface](../../20-lambdas-and-functional-interfaces/notes/README.md): `Supplier`, `Function`, `Predicate`.
- [Stream](../../21-streams/notes/README.md): `findFirst`, `max` trả về Optional.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Tìm các đoạn `if (x != null)` lồng nhau trong code cũ và viết lại bằng Optional.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
