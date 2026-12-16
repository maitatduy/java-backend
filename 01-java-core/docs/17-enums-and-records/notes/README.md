# Notes: Enum và record

Ghi chú chi tiết cho phần 17-enums-and-records, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Cơ bản về enum](01-enum-basics.md) | Vì sao cần enum, khai báo, `values`, `valueOf`, `ordinal`, `name`, `switch`, so sánh |
| 2 | [Enum nâng cao](02-enum-advanced.md) | Field, constructor, method, method riêng từng hằng, cài đặt interface, `EnumMap`, `EnumSet`, lưu vào database |
| 3 | [Record](03-records.md) | Cú pháp, thành phần tự sinh, compact constructor, thêm method, giới hạn, bất biến nông |
| 4 | [Dùng enum và record trong thực tế](04-using-enums-and-records.md) | DTO, value object, record hay class, sealed interface với record, máy trạng thái bằng enum |
| 5 | [Thực hành](05-practice.md) | Các file nên viết, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Enum từ cơ bản tới nâng cao, mục 1 đến 10 |
| `images/02-page.png` | Record và cách dùng trong thực tế, mục 11 đến 20 |

## Kiến thức cần có trước

- [Đóng gói](../../10-encapsulation/notes/README.md): class bất biến.
- [Trừu tượng và interface](../../13-abstraction-and-interfaces/notes/README.md): interface, sealed.
- [static và final](../../14-static-and-final/notes/README.md): hằng số, singleton.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Viết một class bất biến bằng tay, rồi viết lại bằng record để thấy record tiết kiệm bao nhiêu code.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
