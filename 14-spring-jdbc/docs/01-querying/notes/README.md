# Notes: Đọc dữ liệu với JdbcTemplate

Ghi chú chi tiết cho phần 01-querying, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Các method đọc dữ liệu](01-query-methods.md) | `queryForObject`, `queryForList`, `queryForMap`, `query`, chọn method theo hình dạng kết quả |
| 2 | [RowMapper](02-row-mappers.md) | Lambda, `BeanPropertyRowMapper`, `DataClassRowMapper` cho record, cột thiếu, chuyển kiểu |
| 3 | [ResultSetExtractor và RowCallbackHandler](03-result-extractors.md) | Gom một đơn hàng nhiều dòng, xử lý từng dòng không giữ danh sách, so sánh ba kiểu callback |
| 4 | [Không có dòng, null và stream](04-empty-results-and-streams.md) | Không tìm thấy, `Optional`, `null` và unboxing, `queryForStream` và rò kết nối |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các file nên viết, cách chạy, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Method đọc và RowMapper, mục 1 đến 13 |
| `images/02-page.png` | Extractor, Optional và stream, mục 14 đến 26 |

## Môi trường thử

Như [phần 00](../../00-introduction/notes/README.md): Spring Boot 3.5.16, Spring Framework 6.2.19, H2 2.4.240, Java 17, cùng bộ dữ liệu mẫu 2 khách hàng, 3 sản phẩm, 2 đơn hàng.

## Kiến thức cần có

- [Phần 00](../../00-introduction/notes/README.md): `JdbcTemplate`, dữ liệu mẫu, bật log SQL.
- [JDBC phần 01](../../../../07-jdbc/docs/01-statements-and-resultsets/notes/README.md): `ResultSet`, các getter, `wasNull`.
- [SQL phần 06](../../../../00-sql/docs/06-joins/notes/README.md): `JOIN`, đặc biệt `LEFT JOIN`.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Ở ghi chú 1, với mỗi truy vấn hãy tự hỏi kết quả có bao nhiêu dòng, bao nhiêu cột, rồi mới chọn method.
3. Ở ghi chú 2, cố ý đặt sai một bí danh cột để thấy `BeanPropertyRowMapper` im lặng.
4. Ở ghi chú 3, tự viết extractor gom đơn hàng trước khi đọc lời giải.
5. Ở ghi chú 4, chạy thí nghiệm stream không đóng với pool 1 kết nối.
6. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
