# Notes: Thiết kế test và thực hành tốt

Ghi chú chi tiết cho phần 07-test-design-and-best-practices của module JUnit, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Cấu trúc một test tốt](01-test-structure.md) | Arrange Act Assert, một hành vi mỗi test, đặt tên, nguyên tắc FIRST |
| 2 | [Kim tự tháp test và test double](02-test-pyramid-and-doubles.md) | Unit, integration, end-to-end, fake hay mock, test giòn |
| 3 | [TDD](03-tdd.md) | Red, green, refactor qua một ví dụ chạy thật |
| 4 | [Test flaky](04-flaky-tests.md) | Trạng thái dùng chung, thứ tự, thời gian, cách sửa |
| 5 | [Thực hành](05-practice.md) | Cấu trúc thư mục, các dự án nên tạo, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Cấu trúc test, kim tự tháp, test double, mục 1 đến 10 |
| `images/02-page.png` | TDD và test flaky, mục 11 đến 20 |

## Kiến thức cần có

- [Mockito](../../05-mockito/notes/README.md): mock, stub, verify.
- [Chạy song song](../../06-build-tools-and-coverage/notes/04-coverage-pitfalls-and-parallel.md): `junit-platform.properties`, `@ResourceLock`.
- [Date Time API](../../../../01-java-core/docs/23-date-time-api/notes/README.md): `Clock`, `LocalDate`.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Lấy một lớp test cũ của bạn, sửa lại theo Arrange Act Assert và nguyên tắc FIRST.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
