# Notes: Stream API

Ghi chú chi tiết cho phần 21-streams, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Cơ bản về Stream](01-stream-basics.md) | Stream là gì, so với vòng lặp, ba phần của pipeline, tính lười, dùng một lần, cách tạo stream |
| 2 | [Thao tác trung gian](02-intermediate-operations.md) | `filter`, `map`, `flatMap`, `distinct`, `sorted`, `limit`, `skip`, `peek`, `takeWhile`, `dropWhile` |
| 3 | [Thao tác kết thúc và Collectors](03-terminal-and-collectors.md) | `forEach`, `count`, `findFirst`, `anyMatch`, `reduce`, `toList`, `toMap`, `groupingBy`, `partitioningBy`, `joining` |
| 4 | [Stream primitive, song song và thực hành tốt](04-primitive-parallel-and-best-practices.md) | `IntStream`, thống kê, `parallel`, tác dụng phụ, khi nào không nên dùng stream |
| 5 | [Thực hành](05-practice.md) | Các file nên viết, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Pipeline và thao tác trung gian, mục 1 đến 10 |
| `images/02-page.png` | Thao tác kết thúc, Collectors và thực hành tốt, mục 11 đến 20 |

## Kiến thức cần có trước

- [Collections](../../19-collections/notes/README.md): nguồn dữ liệu của stream.
- [Lambda và functional interface](../../20-lambdas-and-functional-interfaces/notes/README.md): mọi thao tác stream nhận lambda.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Viết lại vài vòng lặp xử lý list trong code cũ thành stream, rồi so sánh độ dễ đọc.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
