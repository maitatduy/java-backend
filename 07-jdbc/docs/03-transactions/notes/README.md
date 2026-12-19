# Notes: Giao dịch

Ghi chú chi tiết cho phần 03-transactions của module JDBC, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Autocommit và tính nguyên tử](01-autocommit-and-atomicity.md) | Chế độ mặc định, chuyển tiền bị mất tiền, ACID |
| 2 | [Commit, rollback và savepoint](02-commit-rollback-savepoint.md) | Khuôn mẫu giao dịch, ràng buộc làm rollback, đóng kết nối giữa chừng, savepoint |
| 3 | [Mức cô lập và khả năng nhìn thấy](03-isolation-and-visibility.md) | Thay đổi chưa commit, các mức cô lập, mặc định của H2 |
| 4 | [Đồng thời và khóa](04-concurrency-and-locking.md) | Mất cập nhật, câu `UPDATE` nguyên tử, `SELECT ... FOR UPDATE`, chờ khóa |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các bài thực hành, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Autocommit, commit, rollback, savepoint, mục 1 đến 9 |
| `images/02-page.png` | Cô lập, mất cập nhật và khóa, mục 10 đến 17 |

## Kiến thức cần có

- [PreparedStatement](../../02-prepared-statements/notes/README.md).
- [Đa luồng](../../../../01-java-core/docs/25-multithreading/notes/README.md): `ExecutorService`, `CountDownLatch`, race condition.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Chạy lại thí nghiệm chuyển tiền và bán hàng đồng thời, đổi số luồng và quan sát kết quả.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
