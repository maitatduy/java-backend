# Notes: Kiểm thử

Ghi chú chi tiết cho phần 06-testing, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [@DataJpaTest](01-data-jpa-test.md) | Nạp những gì, CSDL nhúng thay thế, `data.sql`, rollback sau mỗi test |
| 2 | [TestEntityManager và bộ đệm](02-test-entity-manager.md) | Test không chạm CSDL, `persistFlushFind`, `flush` và `clear` |
| 3 | [Test xanh nhưng sai](03-false-positives.md) | Cập nhật không bao giờ flush, nạp lười bị che, ngoại lệ không được dịch |
| 4 | [Chiến lược test](04-testing-strategy.md) | H2 hay CSDL thật, `@DataJpaTest` hay `@SpringBootTest`, test số câu SQL |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các file nên viết, cách chạy, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | DataJpaTest và TestEntityManager, mục 1 đến 18 |
| `images/02-page.png` | Test xanh sai và chiến lược, mục 19 đến 36 |

## Môi trường thử

Như [phần 00](../../00-introduction/notes/README.md). Các test dùng `@DataJpaTest` trên dữ liệu mẫu. Module chưa có Docker nên phần CSDL thật trong container chỉ mô tả theo tài liệu.

## Kiến thức cần có

- [Module 04 JUnit](../../../../04-junit/docs/00-introduction/notes/README.md): JUnit 5, AssertJ.
- [Phần 04](../../04-persistence-context/notes/README.md): persistence context, flush.
- Module 14 Spring JDBC phần 06: `@JdbcTest`, rollback sau test.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Ở ghi chú 1, in số bean và URL của `DataSource` trong một test.
3. Ở ghi chú 2, đếm câu SQL khi đọc lại một entity vừa lưu.
4. Ở ghi chú 3, viết một test xanh cho đoạn code sai, rồi sửa test cho đỏ.
5. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
