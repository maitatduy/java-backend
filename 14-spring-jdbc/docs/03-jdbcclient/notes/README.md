# Notes: JdbcClient và truy vấn động

Ghi chú chi tiết cho phần 03-jdbcclient, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [JdbcClient cơ bản](01-jdbcclient-basics.md) | API dạng chuỗi gọi, `single`, `optional`, `list`, `set`, `stream`, tham số vị trí và tham số đặt tên |
| 2 | [Ánh xạ và ghi dữ liệu](02-mapping-and-writes.md) | Ánh xạ tự động sang record và lớp, dạng Map, `singleValue`, `update`, `KeyHolder`, `paramSource` |
| 3 | [Truy vấn động an toàn](03-dynamic-queries.md) | Bộ lọc tùy chọn, `LIKE` có thoát ký tự, sắp xếp theo danh sách cho phép, SQL injection qua `order by` |
| 4 | [Chọn API nào](04-choosing-an-api.md) | So sánh `JdbcTemplate`, `NamedParameterJdbcTemplate`, `JdbcClient`, cách tổ chức repository |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các file nên viết, cách chạy, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | JdbcClient, ánh xạ và ghi, mục 1 đến 14 |
| `images/02-page.png` | Truy vấn động và chọn API, mục 15 đến 30 |

## Môi trường thử

Như [phần 00](../../00-introduction/notes/README.md): Spring Boot 3.5.16, Spring Framework 6.2.19, H2 2.4.240, Java 17. `JdbcClient` có từ Spring Framework 6.1, tương ứng Spring Boot 3.2.

## Kiến thức cần có

- [Phần 01](../../01-querying/notes/README.md): `queryForObject`, `RowMapper`, `Optional`.
- [Phần 02](../../02-updates-and-named-parameters/notes/README.md): tham số đặt tên, `KeyHolder`.
- [JDBC phần 02](../../../../07-jdbc/docs/02-prepared-statements/notes/README.md): SQL injection và SQL động.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Ở ghi chú 1 và 2, viết lại vài truy vấn của phần 01 và 02 bằng `JdbcClient` để so độ dài.
3. Ở ghi chú 3, tự chạy thí nghiệm nối chuỗi vào `order by` trên một bảng thử và đếm số dòng còn lại.
4. Ở ghi chú 4, chọn một API cho cả dự án và giải thích lý do.
5. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
