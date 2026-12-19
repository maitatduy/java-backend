# Notes: DAO và thực hành tốt

Ghi chú chi tiết cho phần 06-dao-and-best-practices của module JDBC, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Mẫu DAO](01-dao-pattern.md) | Tách truy cập dữ liệu khỏi logic nghiệp vụ, interface, nhận `DataSource` |
| 2 | [Ánh xạ dòng thành object](02-row-mapping.md) | `RowMapper`, `record`, hàm truy vấn tổng quát, `Optional` |
| 3 | [Exception và phạm vi giao dịch](03-exceptions-and-transactions.md) | Chuyển `SQLException` thành exception có nghĩa, giao dịch qua nhiều DAO |
| 4 | [Kiểu dữ liệu và tổng kết](04-types-and-summary.md) | Tiền, ngày giờ, múi giờ, enum, tổng kết module |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các bài thực hành, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | DAO, ánh xạ và exception, mục 1 đến 8 |
| `images/02-page.png` | Phạm vi giao dịch, kiểu dữ liệu, tổng kết, mục 9 đến 15 |

## Kiến thức cần có

- Toàn bộ các phần trước của module, đặc biệt [giao dịch](../../03-transactions/notes/README.md) và [connection pool](../../05-connection-pooling/notes/README.md).
- [Lambda và functional interface](../../../../01-java-core/docs/20-lambdas-and-functional-interfaces/notes/README.md), [record](../../../../01-java-core/docs/17-enums-and-records/notes/README.md), [Optional](../../../../01-java-core/docs/22-optional/notes/README.md).

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Tự viết lại DAO cho một bảng khác, rồi so sánh với ví dụ.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
