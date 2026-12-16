# Notes: Generics

Ghi chú chi tiết cho phần 18-generics, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Cơ bản về generics](01-generics-basics.md) | Vì sao cần generics, class generic, quy ước tên tham số kiểu, diamond, nhiều tham số kiểu |
| 2 | [Method generic và giới hạn kiểu](02-generic-methods-and-bounds.md) | Method generic, suy luận kiểu, `extends` giới hạn trên, nhiều giới hạn, interface generic |
| 3 | [Wildcard](03-wildcards.md) | Tính bất biến của generics, `?`, `? extends`, `? super`, quy tắc PECS, so sánh với mảng |
| 4 | [Type erasure và giới hạn](04-type-erasure-and-limits.md) | Xóa kiểu khi biên dịch, raw type, những việc không làm được, cảnh báo unchecked |
| 5 | [Thực hành](05-practice.md) | Các file nên viết, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Class generic, method generic và giới hạn kiểu, mục 1 đến 10 |
| `images/02-page.png` | Wildcard, PECS và type erasure, mục 11 đến 20 |

## Kiến thức cần có trước

- [Kế thừa](../../11-inheritance/notes/README.md) và [đa hình](../../12-polymorphism/notes/README.md): kiểu cha, kiểu con.
- [Trừu tượng và interface](../../13-abstraction-and-interfaces/notes/README.md): `Comparable`.
- [Wrapper class](../../16-wrapper-classes/notes/README.md): vì sao `List<int>` không được.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Tự viết một class `Box<T>` và một method `max` generic trước khi đọc tới wildcard.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
