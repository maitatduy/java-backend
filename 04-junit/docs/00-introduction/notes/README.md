# Notes: Giới thiệu JUnit

Ghi chú chi tiết cho phần 00-introduction của module JUnit, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Vì sao cần kiểm thử tự động](01-why-automated-testing.md) | Unit test, kim tự tháp kiểm thử, lợi ích và giới hạn |
| 2 | [Kiến trúc JUnit 6](02-junit-architecture.md) | Platform, Jupiter, Vintage, phiên bản, yêu cầu Java |
| 3 | [Cài đặt và test đầu tiên](03-setup-and-first-test.md) | Maven, Gradle, console launcher, viết và chạy test |
| 4 | [Đọc kết quả test](04-reading-test-results.md) | Trạng thái test, failure và error, thông báo lỗi |
| 5 | [Thực hành](05-practice.md) | Cấu trúc thư mục, các dự án nên tạo, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Vì sao kiểm thử, kiến trúc JUnit, mục 1 đến 10 |
| `images/02-page.png` | Cài đặt, test đầu tiên, đọc kết quả, mục 11 đến 20 |

## Kiến thức cần có

- [Lớp và đối tượng](../../../../01-java-core/docs/09-classes-and-objects/notes/README.md).
- [Ngoại lệ](../../../../01-java-core/docs/15-exceptions/notes/README.md): JUnit báo test hỏng bằng ngoại lệ.
- [Lambda](../../../../01-java-core/docs/20-lambdas-and-functional-interfaces/notes/README.md): dùng nhiều trong `assertThrows`, `assertAll`.
- [Vòng đời build của Maven](../../../../02-maven/docs/04-build-lifecycle/notes/README.md): pha `test`.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Tạo một dự án Maven nhỏ, viết test cho một lớp `Calculator`, cố tình làm hỏng một test để đọc thông báo lỗi.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
