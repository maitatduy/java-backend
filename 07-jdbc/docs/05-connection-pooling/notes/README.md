# Notes: Connection pool

Ghi chú chi tiết cho phần 05-connection-pooling của module JDBC, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Vì sao cần pool](01-why-pooling.md) | Chi phí mở kết nối, đo có và không có pool |
| 2 | [HikariCP cơ bản](02-hikaricp-basics.md) | Cấu hình, `HikariDataSource`, kết nối proxy, `close` là trả về pool |
| 3 | [Kích thước pool và cạn kết nối](03-sizing-and-exhaustion.md) | `maximumPoolSize`, `connectionTimeout`, đo theo kích thước, pool cạn |
| 4 | [Rò rỉ kết nối và trạng thái](04-leaks-and-state.md) | Quên đóng, phát hiện rò rỉ, trạng thái kết nối khi trả về |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các bài thực hành, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Vì sao cần pool và HikariCP, mục 1 đến 8 |
| `images/02-page.png` | Kích thước, cạn kết nối, rò rỉ, mục 9 đến 16 |

## Kiến thức cần có

- [Nhập môn JDBC](../../00-introduction/notes/README.md): `DataSource`.
- [Đa luồng](../../../../01-java-core/docs/25-multithreading/notes/README.md): thread pool, `ExecutorService`.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Chạy lại phép đo với kích thước pool khác nhau, quan sát thời gian chờ.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
