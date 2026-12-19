# Notes: Điều kiện và extension

Ghi chú chi tiết cho phần 04-conditions-and-extensions của module JUnit, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Assumption](01-assumptions.md) | `assumeTrue`, `assumingThat`, trạng thái aborted |
| 2 | [Chạy có điều kiện](02-conditional-execution.md) | Hệ điều hành, phiên bản Java, biến môi trường, system property |
| 3 | [Timeout và thư mục tạm](03-timeout-and-tempdir.md) | `@Timeout`, `@TempDir` |
| 4 | [Extension](04-extensions.md) | `@ExtendWith`, `@RegisterExtension`, callback, `ParameterResolver` |
| 5 | [Thực hành](05-practice.md) | Cấu trúc thư mục, các dự án nên tạo, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Assumption, điều kiện, timeout, thư mục tạm, mục 1 đến 10 |
| `images/02-page.png` | Extension, mục 11 đến 20 |

## Kiến thức cần có

- [Vòng đời và tổ chức test](../../02-lifecycle-and-organization/notes/README.md): `@Disabled`, `TestInfo`.
- [Interface](../../../../01-java-core/docs/13-abstraction-and-interfaces/notes/README.md): extension là các interface callback.
- [File IO](../../../../01-java-core/docs/24-file-io/notes/README.md): `Path`, `Files`.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Viết một extension đo thời gian, gắn vào vài lớp test của bạn.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
