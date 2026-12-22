# Notes: Giới thiệu Spring Data JPA

Ghi chú chi tiết cho phần 00-introduction, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Vì sao cần Spring Data JPA](01-why-spring-data-jpa.md) | ORM là gì, JPA, Hibernate và Spring Data khác nhau thế nào, đánh đổi so với JDBC |
| 2 | [Entity đầu tiên](02-first-entity.md) | `@Entity`, `@Id`, `@GeneratedValue`, `@Column`, constructor rỗng, câu DDL Hibernate sinh ra |
| 3 | [Cấu hình](03-configuration.md) | Các bean có sẵn, `ddl-auto`, nạp `data.sql` sau Hibernate, xem câu SQL, `open-in-view` |
| 4 | [Repository đầu tiên](04-first-repository.md) | `JpaRepository`, mỗi method sinh ra câu SQL nào, `save` với đối tượng mới và cũ, `deleteById` |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các file nên viết, cách chạy, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | JPA, entity và DDL, mục 1 đến 15 |
| `images/02-page.png` | Cấu hình và repository, mục 16 đến 32 |

## Môi trường thử

Mọi kết quả ghi là "Kết quả thật" trong module này được chạy trên:

- Spring Boot 3.5.16, kéo theo Spring Framework 6.2.19, Spring Data JPA của bản phát hành 2025.0 và Hibernate ORM 6.6.53.Final.
- H2 2.4.240 chạy trong bộ nhớ.
- Java 17.

Những chỗ PostgreSQL hoặc MySQL cư xử khác được ghi chú là theo tài liệu, chưa chạy thử trong module này.

## Dữ liệu mẫu

Cùng ý tưởng với Module 14 Spring JDBC, thêm bảng danh mục:

| Bảng | Dữ liệu |
|---|---|
| `categories` | Phụ kiện, Màn hình |
| `customers` | Nguyễn Văn An, Trần Thị Bình |
| `products` | Bàn phím 450 000, Chuột 200 000, Màn hình 3 200 000, có cột `version` |
| `orders` | Đơn 1 của An trạng thái `NEW`, đơn 2 của Bình trạng thái `PAID` |
| `order_items` | Đơn 1 có bàn phím và 2 chuột, đơn 2 có màn hình |

## Kiến thức cần có

- [SQL](../../../../00-sql/docs/00-introduction/notes/README.md): `SELECT`, `JOIN`, khóa ngoại, giao dịch.
- [JDBC](../../../../07-jdbc/docs/00-introduction/notes/README.md): `Connection`, `PreparedStatement`, giao dịch.
- [Spring Framework](../../../../12-spring-framework/docs/00-introduction/notes/README.md): bean, tiêm phụ thuộc, proxy.
- Module 14 Spring JDBC: `JdbcClient`, `@Transactional`, `DataAccessException`, `@JdbcTest`. Module này so sánh với nó ở nhiều chỗ.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Ở ghi chú 1, đặt một repository JDBC cạnh một repository JPA để thấy phần nào biến mất.
3. Ở ghi chú 2, đọc câu DDL Hibernate sinh ra và đối chiếu với từng annotation.
4. Ở ghi chú 3, bật ghi lại câu SQL và giữ nó bật trong suốt module.
5. Ở ghi chú 4, đoán trước câu SQL của từng method rồi mới chạy.
6. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
