# Notes: Lambda và functional interface

Ghi chú chi tiết cho phần 20-lambdas-and-functional-interfaces, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Cơ bản về lambda](01-lambda-basics.md) | Vì sao cần lambda, cú pháp, lambda và functional interface, suy luận kiểu, biến bắt từ bên ngoài, `this` |
| 2 | [Functional interface có sẵn](02-built-in-functional-interfaces.md) | `Function`, `Predicate`, `Consumer`, `Supplier`, biến thể `Bi`, `Operator`, bản cho kiểu primitive |
| 3 | [Method reference](03-method-references.md) | Bốn loại method reference, khi nào dùng, đọc chữ ký để ghép đúng |
| 4 | [Kết hợp hàm và thực hành tốt](04-composition-and-best-practices.md) | `andThen`, `compose`, `negate`, `Comparator` nối chuỗi, exception trong lambda, khi nào không dùng lambda |
| 5 | [Thực hành](05-practice.md) | Các file nên viết, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Cú pháp lambda và functional interface có sẵn, mục 1 đến 10 |
| `images/02-page.png` | Method reference, kết hợp hàm và thực hành tốt, mục 11 đến 20 |

## Kiến thức cần có trước

- [Trừu tượng và interface](../../13-abstraction-and-interfaces/notes/README.md): functional interface, default method.
- [static và final](../../14-static-and-final/notes/README.md): effectively final, anonymous class.
- [Generics](../../18-generics/notes/README.md): đọc kiểu `Function<T, R>`.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Viết lại vài anonymous class thành lambda, rồi thành method reference.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
