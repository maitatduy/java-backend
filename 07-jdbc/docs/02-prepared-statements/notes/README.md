# Notes: PreparedStatement

Ghi chú chi tiết cho phần 02-prepared-statements của module JDBC, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [SQL injection](01-sql-injection.md) | Ghép chuỗi SQL, tấn công đăng nhập, vì sao nguy hiểm |
| 2 | [PreparedStatement cơ bản](02-prepared-basics.md) | Dấu `?`, setter, dùng lại, lỗi thiếu tham số |
| 3 | [Khóa tự sinh và NULL](03-generated-keys-and-nulls.md) | `RETURN_GENERATED_KEYS`, `setNull`, `= NULL` khác `IS NULL` |
| 4 | [SQL động an toàn](04-dynamic-sql.md) | Mệnh đề `IN`, `LIKE` và ký tự thoát, tên bảng và cột, danh sách cho phép |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các bài thực hành, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | SQL injection và PreparedStatement, mục 1 đến 10 |
| `images/02-page.png` | Khóa tự sinh, NULL và SQL động, mục 11 đến 19 |

## Kiến thức cần có

- [Statement và ResultSet](../../01-statements-and-resultsets/notes/README.md).
- Biết `WHERE`, `LIKE`, `IN` trong SQL.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Tự chạy lại thí nghiệm SQL injection trên H2 của chính bạn, không thử trên hệ thống của người khác.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
