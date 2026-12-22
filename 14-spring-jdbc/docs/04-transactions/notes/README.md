# Notes: Giao dịch với @Transactional

Ghi chú chi tiết cho phần 04-transactions, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [@Transactional cơ bản](01-transactional-basics.md) | Không có giao dịch thì sao, proxy, một kết nối cho cả giao dịch, đọc log của transaction manager |
| 2 | [Quy tắc rollback](02-rollback-rules.md) | Runtime và checked exception, `rollbackFor`, bắt ngoại lệ bên trong, `UnexpectedRollbackException` |
| 3 | [Bẫy của proxy](03-proxy-pitfalls.md) | Gọi method trong cùng lớp, method `private`, `readOnly` không chặn ghi, `timeout` |
| 4 | [Propagation, isolation và TransactionTemplate](04-propagation-and-isolation.md) | `REQUIRED`, `REQUIRES_NEW`, `NESTED`, `MANDATORY`, isolation, giao dịch viết bằng code, cạn pool vì `REQUIRES_NEW` |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các file nên viết, cách chạy, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | @Transactional và quy tắc rollback, mục 1 đến 15 |
| `images/02-page.png` | Bẫy proxy và propagation, mục 16 đến 32 |

## Môi trường thử

Như [phần 00](../../00-introduction/notes/README.md): Spring Boot 3.5.16, Spring Framework 6.2.19, H2 2.4.240, Java 17. Transaction manager là `JdbcTransactionManager` do Spring Boot tạo. Mọi thí nghiệm bật log `org.springframework.jdbc.support.JdbcTransactionManager` mức `DEBUG`.

## Kiến thức cần có

- [JDBC phần 03](../../../../07-jdbc/docs/03-transactions/notes/README.md): auto-commit, commit, rollback, savepoint, isolation.
- [Spring Framework phần 05](../../../../12-spring-framework/docs/05-aop/notes/README.md): proxy và AOP, vì `@Transactional` là một aspect.
- [Phần 02](../../02-updates-and-named-parameters/notes/README.md): batch có một dòng lỗi.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Ở ghi chú 1, bật log của transaction manager và đọc từng dòng cho một method.
3. Ở ghi chú 2, đoán trước kết quả của từng thí nghiệm rồi mới chạy.
4. Ở ghi chú 3, in `TransactionSynchronizationManager.isActualTransactionActive()` ở mọi chỗ bạn nghĩ là có giao dịch.
5. Ở ghi chú 4, chạy `REQUIRES_NEW` với pool 1 kết nối.
6. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
