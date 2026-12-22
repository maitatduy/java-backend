# Notes: Cấp token

Ghi chú chi tiết cho phần 01-issuing-tokens, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Thư viện và khóa](01-dependencies-and-keys.md) | Starter resource server, Nimbus, khóa HS256 từ cấu hình, độ dài khóa |
| 2 | [JwtEncoder](02-jwt-encoder.md) | `JwtClaimsSet`, `JwsHeader`, `NimbusJwtEncoder`, lỗi khi tạo claim |
| 3 | [Endpoint cấp token](03-token-endpoint.md) | Hai chain, `/auth/token` dùng Basic, định dạng response |
| 4 | [RSA và kid](04-rsa-and-kid.md) | Cặp khóa RSA, `JWKSource`, nhiều khóa, endpoint JWKS |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các file nên viết, cách chạy, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Thư viện, khóa và JwtEncoder, mục 1 đến 14 |
| `images/02-page.png` | Endpoint cấp token, RSA và kid, mục 15 đến 28 |

## Kiến thức cần có

- Đã xong [phần 00](../../00-introduction/notes/README.md): cấu trúc JWT, HS256 và RS256.
- Module 17 Spring Security: nhiều `SecurityFilterChain`, `UserDetailsService`, HTTP Basic.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Viết endpoint cấp token với HS256 trước, giải mã token vừa cấp, sau đó chuyển sang RS256.
3. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
