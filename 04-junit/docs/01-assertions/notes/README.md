# Notes: Assertion

Ghi chú chi tiết cho phần 01-assertions của module JUnit, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Assertion cơ bản](01-basic-assertions.md) | `assertEquals`, `assertTrue`, `assertNull`, `assertSame`, số thực, mảng, danh sách |
| 2 | [Ngoại lệ và thời gian](02-exceptions-and-timeouts.md) | `assertThrows`, `assertThrowsExactly`, `assertDoesNotThrow`, `assertTimeout` |
| 3 | [Gom assertion và thông báo lỗi](03-grouping-and-messages.md) | `assertAll`, thông báo tùy chọn, thông báo dạng lambda, `fail` |
| 4 | [AssertJ](04-assertj.md) | `assertThat` dạng chuỗi, collection, ngoại lệ, soft assertion, so sánh đệ quy |
| 5 | [Thực hành](05-practice.md) | Cấu trúc thư mục, các dự án nên tạo, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Assertion của Jupiter, mục 1 đến 10 |
| `images/02-page.png` | AssertJ, mục 11 đến 20 |

## Kiến thức cần có

- [Giới thiệu JUnit](../../00-introduction/notes/README.md): `@Test`, đọc kết quả test.
- [Ngoại lệ](../../../../01-java-core/docs/15-exceptions/notes/README.md).
- [Collection](../../../../01-java-core/docs/19-collections/notes/README.md) và [record](../../../../01-java-core/docs/17-enums-and-records/notes/README.md): `equals` quyết định kết quả `assertEquals`.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Với mỗi assertion, cố tình viết một lần cho hỏng để đọc thông báo lỗi.
4. Viết lại cùng một test bằng Jupiter và bằng AssertJ, so sánh thông báo lỗi.
5. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
