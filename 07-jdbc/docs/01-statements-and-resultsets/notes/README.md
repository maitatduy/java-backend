# Notes: Statement và ResultSet

Ghi chú chi tiết cho phần 01-statements-and-resultsets của module JDBC, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Ba cách thực thi câu SQL](01-executing-sql.md) | `execute`, `executeUpdate`, `executeQuery`, giá trị trả về |
| 2 | [Đọc ResultSet](02-reading-resultsets.md) | Con trỏ, đọc theo nhãn và chỉ số, alias, lỗi khi không có dòng |
| 3 | [NULL, kiểu dữ liệu và metadata](03-nulls-types-metadata.md) | `wasNull`, `getObject` với class, `BigDecimal`, `LocalDate`, `ResultSetMetaData` |
| 4 | [Tài nguyên và lỗi](04-resources-and-errors.md) | Vòng đời `Statement` và `ResultSet`, SQLState vi phạm ràng buộc |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các bài thực hành, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Thực thi SQL và đọc ResultSet, mục 1 đến 9 |
| `images/02-page.png` | NULL, kiểu dữ liệu, tài nguyên và lỗi, mục 10 đến 19 |

## Kiến thức cần có

- [Nhập môn JDBC](../../00-introduction/notes/README.md): driver, URL, chương trình đầu tiên.
- Kiểu wrapper và autoboxing trong Java.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Chạy lại mọi ví dụ với H2, đổi dữ liệu và quan sát kết quả.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
