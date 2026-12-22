# Notes: Giới thiệu Spring JDBC

Ghi chú chi tiết cho phần 00-introduction, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Vì sao cần Spring JDBC](01-why-spring-jdbc.md) | Đoạn code lặp lại của JDBC thuần, mẫu template và callback, chuyển ngoại lệ, những gì Spring JDBC không làm |
| 2 | [DataSource và HikariCP](02-datasource-and-hikari.md) | Auto-configuration, URL tự sinh, cấu hình pool, cạn kết nối, các bean có sẵn |
| 3 | [Khởi tạo schema và dữ liệu](03-schema-and-data-init.md) | `schema.sql`, `data.sql`, `spring.sql.init.mode`, CSDL nhúng và CSDL thật, lỗi khi chạy script |
| 4 | [JdbcTemplate đầu tiên](04-first-jdbctemplate.md) | Đếm, đọc một giá trị, đọc danh sách, thêm sửa xóa, log câu SQL và tham số |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các file nên viết, cách chạy, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Spring JDBC, DataSource và pool, mục 1 đến 12 |
| `images/02-page.png` | Script khởi tạo và JdbcTemplate, mục 13 đến 26 |

## Môi trường thử

Mọi kết quả ghi là "Kết quả thật" trong module này được chạy trên:

- Spring Boot 3.5.16, kéo theo Spring Framework 6.2.19 và HikariCP 6.3.3.
- H2 2.4.240 chạy trong bộ nhớ.
- Java 17.

H2 tiện cho việc học vì không cần cài đặt. Những chỗ PostgreSQL hoặc MySQL cư xử khác được ghi chú là theo tài liệu, chưa chạy thử trong module này.

## Kiến thức cần có

- [JDBC](../../../../07-jdbc/docs/00-introduction/notes/README.md): `Connection`, `PreparedStatement`, `ResultSet`, giao dịch, pool kết nối.
- [SQL](../../../../00-sql/docs/00-introduction/notes/README.md): `SELECT`, `JOIN`, ràng buộc, giao dịch.
- [Spring Boot REST API](../../../../13-spring-boot-rest-api/docs/00-introduction/notes/README.md): cấu trúc dự án Spring Boot, auto-configuration, `application.properties`.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc ghi chú 1 và đặt đoạn JDBC thuần cạnh đoạn JdbcTemplate để thấy phần nào biến mất.
3. Ở ghi chú 2, cố ý làm cạn pool để thấy thông báo lỗi của Hikari.
4. Ở ghi chú 3, chạy ứng dụng hai lần với CSDL dạng file để gặp lỗi trùng dữ liệu.
5. Bật log SQL ở ghi chú 4 và giữ nó bật trong suốt module.
6. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
