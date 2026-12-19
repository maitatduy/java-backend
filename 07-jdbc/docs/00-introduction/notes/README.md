# Notes: Nhập môn JDBC

Ghi chú chi tiết cho phần 00-introduction của module JDBC, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [JDBC là gì](01-what-is-jdbc.md) | Vai trò của JDBC, vị trí trong hệ sinh thái Java backend |
| 2 | [Kiến trúc và driver](02-architecture-and-drivers.md) | Bốn interface chính, driver, `DriverManager`, cơ chế tự nạp driver |
| 3 | [URL kết nối và H2](03-urls-and-h2.md) | Cấu trúc URL, H2 trong bộ nhớ và dạng file, `DB_CLOSE_DELAY` |
| 4 | [Chương trình JDBC đầu tiên](04-first-program.md) | Tạo bảng, thêm, đọc, đóng tài nguyên, đọc lỗi |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các bài thực hành, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | JDBC, kiến trúc, driver, mục 1 đến 10 |
| `images/02-page.png` | URL, H2, chương trình đầu tiên, mục 11 đến 19 |

## Kiến thức cần có

- Java cơ bản: [exception](../../../../01-java-core/docs/15-exceptions/notes/README.md), try-with-resources, [interface](../../../../01-java-core/docs/13-abstraction-and-interfaces/notes/README.md).
- Biết viết câu SQL đơn giản: `CREATE TABLE`, `INSERT`, `SELECT`, `UPDATE`, `DELETE`.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Chạy lại mọi ví dụ với H2, đổi câu SQL và quan sát kết quả.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
