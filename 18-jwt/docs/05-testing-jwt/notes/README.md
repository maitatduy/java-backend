# Notes: Kiểm thử JWT

Ghi chú chi tiết cho phần 05-testing-jwt, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Post processor jwt](01-jwt-post-processor.md) | `jwt()` trong `@WebMvcTest`, token mặc định của test, đặt claim |
| 2 | [Quyền trong test](02-authorities-in-tests.md) | `authorities`, claim `roles` bị bỏ qua, dùng lại converter thật |
| 3 | [Test với token thật](03-real-token-tests.md) | `@SpringBootTest`, ký token thật, token hỏng, thu hồi |
| 4 | [Chiến lược test JWT](04-jwt-test-strategy.md) | `jwt()` bỏ qua những gì, chia việc giữa hai loại test |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các file nên viết, cách chạy, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Post processor jwt và quyền, mục 1 đến 15 |
| `images/02-page.png` | Token thật và chiến lược, mục 16 đến 29 |

## Kiến thức cần có

- Đã xong [phần 02](../../02-resource-server/notes/README.md) và [phần 03](../../03-refresh-and-revocation/notes/README.md).
- Module 17 Spring Security phần 06: `@WebMvcTest` với security, `@WithMockUser`, `@Import` cấu hình thật.
- [Phần 06 module 13](../../../../13-spring-boot-rest-api/docs/06-testing-rest-apis/notes/README.md): MockMvc, `@SpringBootTest`.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Viết test bằng `jwt()` trước, rồi viết cùng kiểm tra bằng token thật và so sánh điều mỗi test chứng minh.
3. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
