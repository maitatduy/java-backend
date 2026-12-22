# Notes: Kiểm thử REST API

Ghi chú chi tiết cho phần 06-testing-rest-apis, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [@WebMvcTest và MockMvc](01-webmvctest.md) | Test lát cắt web, MockMvc gửi request giả, `@MockitoBean`, những gì được nạp và không được nạp |
| 2 | [Kiểm tra response](02-assertions.md) | `status`, `header`, `content`, `jsonPath`, kiểm tra lỗi và ProblemDetail, `verify` |
| 3 | [@SpringBootTest và máy chủ thật](03-springboottest.md) | Cổng ngẫu nhiên, `TestRestTemplate`, `RestClient`, trạng thái dùng chung giữa các test |
| 4 | [Context và chiến lược test](04-context-and-strategy.md) | Bộ nhớ đệm context, cái giá của `@MockitoBean`, kim tự tháp test, nên test gì ở tầng nào |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các file nên viết, cách chạy, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | @WebMvcTest và MockMvc, mục 1 đến 12 |
| `images/02-page.png` | @SpringBootTest và chiến lược, mục 13 đến 25 |

## Kiến thức cần có

- Đã xong [phần 04](../../04-exception-handling/notes/README.md) và [phần 05](../../05-api-design/notes/README.md): ProblemDetail, mã trạng thái.
- JUnit 5 và Mockito cơ bản, xem module 04-junit.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Ở ghi chú 1, cố ý bỏ `@MockitoBean` để thấy lỗi, rồi thêm lại.
3. Ở ghi chú 2, viết một test sai giá trị trước để đọc thông báo lỗi của `jsonPath`, sau đó mới sửa cho đúng.
4. Ở ghi chú 4, ghi lại thời gian chạy của từng lớp test và tìm xem context nào được dùng lại.
5. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
