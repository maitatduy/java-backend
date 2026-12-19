# Notes: IoC và Dependency Injection

Ghi chú chi tiết cho phần 01-ioc-and-di, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Coupling và IoC](01-coupling-and-ioc.md) | Phụ thuộc chặt, lập trình theo interface, đảo ngược điều khiển, DIP |
| 2 | [Các kiểu tiêm phụ thuộc](02-dependency-injection-types.md) | Constructor, setter, field injection, so sánh và lựa chọn |
| 3 | [Container tìm phụ thuộc thế nào](03-dependency-resolution.md) | Tìm theo kiểu, theo tên, phụ thuộc tùy chọn, Optional, ObjectProvider, List và Map |
| 4 | [Phụ thuộc vòng tròn và thiết kế](04-circular-dependencies-and-design.md) | Vòng tròn qua constructor và setter, cách phá vòng, dấu hiệu thiết kế xấu |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các file nên viết, cách chạy, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | IoC và ba kiểu tiêm phụ thuộc, mục 1 đến 10 |
| `images/02-page.png` | Container tìm phụ thuộc thế nào, mục 11 đến 20 |

## Kiến thức cần có

- Đã xong phần 00-introduction, chạy được bean đầu tiên.
- Hiểu interface và đa hình trong Java.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc ghi chú 1 và tự viết lại ví dụ không dùng Spring trước, để thấy rõ IoC không phụ thuộc vào framework.
3. Đọc ghi chú 2 và 3, mỗi kiểu tiêm và mỗi cách tìm bean viết một ví dụ nhỏ.
4. Ở ghi chú 4, cố ý tạo phụ thuộc vòng tròn để xem lỗi thật.
5. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
