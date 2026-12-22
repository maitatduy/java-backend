# Notes: Kiểm thử bảo mật

Ghi chú chi tiết cho phần 06-testing-security, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Security trong lát cắt MVC](01-security-in-webmvctest.md) | `spring-security-test`, `@WebMvcTest` dùng cấu hình nào, import cấu hình thật |
| 2 | [Giả lập user](02-mock-users.md) | `@WithMockUser`, `user()`, `httpBasic()`, `csrf()`, user mặc định của test |
| 3 | [Test method security](03-method-security-tests.md) | `@SpringBootTest` gọi service, không có user, `@PostAuthorize` |
| 4 | [Chiến lược test bảo mật](04-security-test-strategy.md) | Ma trận endpoint và user, 401 và 403, không tắt security trong test |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các file nên viết, cách chạy, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Slice test và mock user, mục 1 đến 15 |
| `images/02-page.png` | Method security và chiến lược, mục 16 đến 30 |

## Kiến thức cần có

- Đã xong [phần 04](../../04-authorization/notes/README.md): quy tắc URL, method security.
- [Phần 06 module 13](../../../../13-spring-boot-rest-api/docs/06-testing-rest-apis/notes/README.md): `@WebMvcTest`, MockMvc, `@SpringBootTest`.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Viết test cho cấu hình của phần 04 trước, sau đó cố ý làm sai một quy tắc để chắc test bắt được.
3. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
