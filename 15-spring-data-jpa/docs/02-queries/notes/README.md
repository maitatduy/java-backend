# Notes: Truy vấn

Ghi chú chi tiết cho phần 02-queries, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Truy vấn từ tên method](01-derived-queries.md) | Quy tắc đặt tên, các từ khóa, câu SQL sinh ra, `Optional` khi có hai dòng, sai tên lúc khởi động |
| 2 | [JPQL và truy vấn native](02-jpql-and-native.md) | `@Query`, JPQL khác SQL ở đâu, truy vấn native, khi nào dùng cái nào |
| 3 | [Projection](03-projections.md) | Interface, record, constructor expression, projection mở, kiểu trả về động |
| 4 | [Phân trang và cập nhật hàng loạt](04-paging-and-modifying.md) | `Pageable`, `Page`, `Slice`, `Sort`, `@Modifying`, dữ liệu cũ trong persistence context |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các file nên viết, cách chạy, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Tên method, JPQL và native, mục 1 đến 15 |
| `images/02-page.png` | Projection, phân trang và cập nhật, mục 16 đến 32 |

## Môi trường thử

Như [phần 00](../../00-introduction/notes/README.md), dùng dữ liệu mẫu: 3 sản phẩm, 2 danh mục. Mọi câu SQL được ghi lại bằng `SqlCapture`.

## Kiến thức cần có

- [Phần 00](../../00-introduction/notes/README.md): `JpaRepository`, xem câu SQL.
- [SQL phần 04](../../../../00-sql/docs/04-querying-basics/notes/README.md): `WHERE`, `ORDER BY`, `LIKE`.
- Module 14 Spring JDBC phần 05: phân trang `offset` và keyset.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Ở ghi chú 1, viết tên method rồi đoán câu SQL trước khi chạy.
3. Ở ghi chú 2, viết cùng một truy vấn bằng JPQL và bằng SQL native.
4. Ở ghi chú 3, so sánh các cột được `select` giữa entity và projection.
5. Ở ghi chú 4, tái hiện lỗi dữ liệu cũ sau cập nhật hàng loạt.
6. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
