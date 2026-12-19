# Notes: Vòng đời và tổ chức test

Ghi chú chi tiết cho phần 02-lifecycle-and-organization của module JUnit, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Vòng đời test](01-test-lifecycle.md) | `@BeforeEach`, `@AfterEach`, `@BeforeAll`, `@AfterAll`, mỗi test một instance |
| 2 | [Instance theo lớp](02-test-instance-per-class.md) | `@TestInstance(PER_CLASS)`, lỗi `@BeforeAll` không static |
| 3 | [Đặt tên và lồng nhau](03-naming-and-nesting.md) | `@DisplayName`, `@DisplayNameGeneration`, `@Nested`, `TestInfo` |
| 4 | [Tag, tắt và thứ tự](04-tags-disabled-and-order.md) | `@Tag`, `@Disabled`, `@TestMethodOrder`, quy tắc tìm lớp test |
| 5 | [Thực hành](05-practice.md) | Cấu trúc thư mục, các dự án nên tạo, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Vòng đời, instance, mục 1 đến 10 |
| `images/02-page.png` | Đặt tên, lồng nhau, tag, thứ tự, mục 11 đến 20 |

## Kiến thức cần có

- [Assertion](../../01-assertions/notes/README.md).
- [Static và final](../../../../01-java-core/docs/14-static-and-final/notes/README.md): vì sao `@BeforeAll` phải static.
- [Lớp và đối tượng](../../../../01-java-core/docs/09-classes-and-objects/notes/README.md): lớp lồng và lớp trong.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Thêm `System.out.println` vào constructor và mọi phương thức vòng đời, chạy để tự thấy thứ tự.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
