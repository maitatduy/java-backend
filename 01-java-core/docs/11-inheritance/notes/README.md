# Notes: Kế thừa

Ghi chú chi tiết cho phần 11-inheritance, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Cơ bản về kế thừa](01-inheritance-basics.md) | `extends`, quan hệ is-a, những gì được kế thừa, đơn kế thừa, cây kế thừa |
| 2 | [super và constructor](02-super-and-constructors.md) | `super(...)`, chuỗi constructor, lỗi thiếu constructor ở class cha, `super.method()` |
| 3 | [Ghi đè method](03-method-overriding.md) | Quy tắc override, `@Override`, kiểu trả về hiệp biến, che method static và field |
| 4 | [final, sealed và thiết kế kế thừa](04-final-and-design.md) | `final` class và method, sealed class, composition thay kế thừa, nguyên tắc Liskov |
| 5 | [Thực hành](05-practice.md) | Các file nên viết, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | extends, super và constructor, mục 1 đến 10 |
| `images/02-page.png` | Override, final và thiết kế kế thừa, mục 11 đến 20 |

## Kiến thức cần có trước

- [Class và Object](../../09-classes-and-objects/notes/README.md): constructor, `this`, lớp `Object`.
- [Đóng gói](../../10-encapsulation/notes/README.md): `private`, `protected`.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Thêm lệnh in vào constructor của class cha và class con để thấy thứ tự chạy.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
