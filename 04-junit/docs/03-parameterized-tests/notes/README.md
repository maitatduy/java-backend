# Notes: Test tham số hóa

Ghi chú chi tiết cho phần 03-parameterized-tests của module JUnit, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Test tham số hóa cơ bản](01-parameterized-basics.md) | `@ParameterizedTest`, `@ValueSource`, null và rỗng, `@EnumSource`, chuyển kiểu |
| 2 | [Dữ liệu dạng CSV](02-csv-sources.md) | `@CsvSource`, dấu nháy, text block, `@CsvFileSource`, tên hiển thị |
| 3 | [Dữ liệu từ phương thức](03-method-source.md) | `@MethodSource`, `Arguments`, đặt tên mặc định |
| 4 | [Test lặp và test động](04-repeated-and-dynamic-tests.md) | `@RepeatedTest`, `@TestFactory`, `DynamicTest` |
| 5 | [Thực hành](05-practice.md) | Cấu trúc thư mục, các dự án nên tạo, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Nguồn đơn giản và CSV, mục 1 đến 10 |
| `images/02-page.png` | Method source, test lặp, test động, mục 11 đến 20 |

## Kiến thức cần có

- [Vòng đời và tổ chức test](../../02-lifecycle-and-organization/notes/README.md).
- [Enum và record](../../../../01-java-core/docs/17-enums-and-records/notes/README.md).
- [Stream](../../../../01-java-core/docs/21-streams/notes/README.md): `@MethodSource` và test động trả về `Stream`.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Tìm một test có nhiều phương thức gần giống nhau, gộp lại thành một test tham số hóa.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
