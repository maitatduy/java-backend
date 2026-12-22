# Notes: Ngoại lệ, repository, khóa lạc quan và phân trang

Ghi chú chi tiết cho phần 05-exceptions-and-repositories, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Cây DataAccessException](01-data-access-exceptions.md) | Mỗi lỗi CSDL thành ngoại lệ nào, SQLState, transient và non-transient, nên bắt gì |
| 2 | [Thiết kế repository](02-repository-design.md) | Ranh giới repository và service, đổi lỗi kỹ thuật thành lỗi nghiệp vụ, kiểm tra số dòng bị ảnh hưởng |
| 3 | [Khóa lạc quan](03-optimistic-locking.md) | Mất cập nhật, cột `version`, `OptimisticLockingFailureException`, thử lại, so với khóa bi quan |
| 4 | [Phân trang](04-pagination.md) | `limit offset`, keyset, đo thời gian, trang bị trôi khi có dòng mới, đếm tổng |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các file nên viết, cách chạy, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Ngoại lệ và thiết kế repository, mục 1 đến 13 |
| `images/02-page.png` | Khóa lạc quan và phân trang, mục 14 đến 29 |

## Môi trường thử

Như [phần 00](../../00-introduction/notes/README.md): Spring Boot 3.5.16, Spring Framework 6.2.19, H2 2.4.240, Java 17. Bảng `products` có cột `version INT DEFAULT 0` và ràng buộc `CHECK price >= 0`.

## Kiến thức cần có

- [Phần 04](../../04-transactions/notes/README.md): `@Transactional`, quy tắc rollback.
- [JDBC phần 06](../../../../07-jdbc/docs/06-dao-and-best-practices/notes/README.md): DAO viết bằng JDBC thuần.
- [SQL phần 09](../../../../00-sql/docs/09-indexes-and-query-plans/notes/README.md): chỉ mục và `EXPLAIN`.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Ở ghi chú 1, gây từng loại lỗi và in chuỗi lớp cha của ngoại lệ.
3. Ở ghi chú 2, viết một repository hoàn chỉnh cho `products`.
4. Ở ghi chú 3, mở hai phiên đọc cùng một sản phẩm rồi cùng cập nhật.
5. Ở ghi chú 4, nạp 200 000 dòng và đo `offset` so với keyset.
6. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
