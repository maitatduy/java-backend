# Notes: Wrapper class

Ghi chú chi tiết cho phần 16-wrapper-classes, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Cơ bản về wrapper class](01-wrapper-basics.md) | Tám wrapper class, vì sao cần, tạo bằng `valueOf`, tính bất biến, `null` |
| 2 | [Autoboxing và unboxing](02-autoboxing.md) | Tự động đóng gói và mở gói, NPE khi unboxing, hiệu năng, bẫy toán tử ba ngôi, `remove` của list |
| 3 | [So sánh và cache](03-comparing-and-caching.md) | `==` và `equals`, cache từ -128 tới 127, `Long.equals` với `Integer`, `compare`, `NaN` |
| 4 | [Method tiện ích và BigDecimal](04-utility-methods-and-bigdecimal.md) | `parseInt`, hệ cơ số, `MIN_VALUE`, `Character`, `BigDecimal` cho tiền, `BigInteger` |
| 5 | [Thực hành](05-practice.md) | Các file nên viết, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Wrapper class, autoboxing và bẫy null, mục 1 đến 10 |
| `images/02-page.png` | So sánh, cache, method tiện ích và BigDecimal, mục 11 đến 20 |

## Kiến thức cần có trước

- [Kiểu dữ liệu](../../02-data-types/notes/README.md): tám kiểu primitive, ép kiểu.
- [Giới thiệu wrapper class](../../02-data-types/notes/04-wrapper-classes.md): phần này đi sâu hơn ghi chú giới thiệu đó, thêm các bẫy, cơ chế bên trong và cách dùng trong collection, generics.
- [Kế thừa](../../11-inheritance/notes/README.md) và [lớp Object](../../09-classes-and-objects/notes/README.md): `equals`, `hashCode`.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Thử các ví dụ so sánh `==` trong jshell, đặc biệt với 127 và 128.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
