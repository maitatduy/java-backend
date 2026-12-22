# Notes: Ghi dữ liệu và tham số đặt tên

Ghi chú chi tiết cho phần 02-updates-and-named-parameters, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [update và khóa sinh tự động](01-update-and-keys.md) | `update`, `KeyHolder`, chỉ định cột khóa, lỗi nhiều khóa, ngoại lệ khi vi phạm ràng buộc |
| 2 | [NamedParameterJdbcTemplate](02-named-parameters.md) | Tham số `:ten`, `Map`, `MapSqlParameterSource`, lấy tham số từ đối tượng, danh sách cho `IN` |
| 3 | [Batch update](03-batch-updates.md) | `batchUpdate` ba dạng, mảng kết quả, đo thời gian, lỗi giữa batch có và không có giao dịch |
| 4 | [SimpleJdbcInsert](04-simple-jdbc-insert.md) | Sinh câu `INSERT` từ metadata, cột lạ bị bỏ qua, `NULL` đè `DEFAULT`, `usingColumns` |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các file nên viết, cách chạy, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | update, khóa và tham số đặt tên, mục 1 đến 14 |
| `images/02-page.png` | Batch và SimpleJdbcInsert, mục 15 đến 29 |

## Môi trường thử

Như [phần 00](../../00-introduction/notes/README.md): Spring Boot 3.5.16, Spring Framework 6.2.19, H2 2.4.240, Java 17. Mỗi thí nghiệm ghi dữ liệu chạy trên một CSDL mới để kết quả không ảnh hưởng nhau.

## Kiến thức cần có

- [Phần 01](../../01-querying/notes/README.md): các method đọc dữ liệu, `RowMapper`.
- [JDBC phần 02](../../../../07-jdbc/docs/02-prepared-statements/notes/README.md): `PreparedStatement`, khóa sinh tự động.
- [JDBC phần 04](../../../../07-jdbc/docs/04-batch-and-performance/notes/README.md): batch và số lần đi tới CSDL.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Ở ghi chú 1, thử cả hai cách lấy khóa và đọc kỹ lỗi nhiều khóa.
3. Ở ghi chú 2, in câu SQL sau khi Spring thay tham số đặt tên để thấy danh sách được mở rộng.
4. Ở ghi chú 3, chạy batch có một dòng lỗi, có và không có giao dịch, rồi đếm dòng còn lại.
5. Ở ghi chú 4, thêm một cột lạ vào Map và xem `SimpleJdbcInsert` có báo gì không.
6. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
