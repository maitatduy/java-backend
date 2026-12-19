# Notes: Batch và hiệu năng

Ghi chú chi tiết cho phần 04-batch-and-performance của module JDBC, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Round-trip và chi phí commit](01-round-trips.md) | Một câu lệnh tốn gì, cơ sở dữ liệu nhúng và qua mạng, autocommit làm chậm |
| 2 | [Batch](02-batch-updates.md) | `addBatch`, `executeBatch`, chia lô, `BatchUpdateException` |
| 3 | [Truy vấn N+1](03-n-plus-one.md) | Nhận diện, đo, sửa bằng `JOIN` và `IN` |
| 4 | [Đọc kết quả lớn](04-large-results.md) | Đọc dần, `fetchSize`, phân trang, timeout truy vấn |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các bài thực hành, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Round-trip, commit và batch, mục 1 đến 8 |
| `images/02-page.png` | N+1, kết quả lớn, timeout, mục 9 đến 17 |

## Kiến thức cần có

- [PreparedStatement](../../02-prepared-statements/notes/README.md) và [giao dịch](../../03-transactions/notes/README.md).
- Biết `JOIN` trong SQL.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Chạy lại các phép đo trên máy của bạn. Con số tuyệt đối sẽ khác, tỉ lệ giữa các cách mới là điều cần quan sát.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
