# Notes: Kiểm thử tầng truy cập dữ liệu

Ghi chú chi tiết cho phần 06-testing, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [@JdbcTest](01-jdbc-test-slice.md) | Lát cắt JDBC so với `@SpringBootTest`, thay CSDL bằng CSDL nhúng, `@Import`, bộ nhớ đệm context |
| 2 | [Dữ liệu test với @Sql](02-sql-and-test-data.md) | `@Sql`, pha chạy, `@Commit` làm bẩn test sau, `TestTransaction`, cách dựng dữ liệu |
| 3 | [Giao dịch trong test](03-test-transactions.md) | Test tự rollback, giao dịch của test che lỗi rollback và lỗi gọi trong cùng lớp, tắt giao dịch của test |
| 4 | [Chiến lược kiểm thử](04-test-strategy.md) | Test gì ở tầng nào, H2 khác CSDL thật ở đâu, Testcontainers, test nhanh và ổn định |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các file nên viết, cách chạy, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | @JdbcTest và dữ liệu test, mục 1 đến 16 |
| `images/02-page.png` | Giao dịch trong test và chiến lược, mục 17 đến 31 |

## Môi trường thử

Như [phần 00](../../00-introduction/notes/README.md): Spring Boot 3.5.16, Spring Framework 6.2.19, H2 2.4.240, Java 17, JUnit 5 qua `spring-boot-starter-test`.

## Kiến thức cần có

- [JUnit](../../../../04-junit/docs/00-introduction/notes/README.md): vòng đời test, assertion.
- [Spring Boot REST API phần 06](../../../../13-spring-boot-rest-api/docs/06-testing-rest-apis/notes/README.md): `@WebMvcTest`, `@SpringBootTest`, bộ nhớ đệm context.
- [Phần 04](../../04-transactions/notes/README.md): giao dịch, proxy, quy tắc rollback.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Ở ghi chú 1, đếm số bean của `@JdbcTest` và `@SpringBootTest`.
3. Ở ghi chú 2, chạy các test theo thứ tự cố định và theo dõi số dòng giữa các test.
4. Ở ghi chú 3, chạy cùng một test có và không có giao dịch của test, so kết quả.
5. Ở ghi chú 4, liệt kê những điểm H2 khác CSDL bạn dùng thật.
6. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
