# Notes: Kiến trúc Spring Security

Ghi chú chi tiết cho phần 01-architecture, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Filter và chuỗi filter](01-filters-and-chains.md) | Filter servlet, `DelegatingFilterProxy`, `FilterChainProxy`, `SecurityFilterChain` |
| 2 | [SecurityContext và Authentication](02-security-context.md) | `SecurityContextHolder`, đối tượng `Authentication`, user ẩn danh, ThreadLocal |
| 3 | [Luồng xác thực](03-authentication-flow.md) | `AuthenticationManager`, `ProviderManager`, `AuthenticationProvider`, entry point, xử lý lỗi |
| 4 | [Nhiều chain và filter tự viết](04-multiple-chains-and-filters.md) | `securityMatcher`, `@Order`, filter chạy hai lần, lỗi `/error` giữa hai chain |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các file nên viết, cách chạy, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Filter, context và luồng xác thực, mục 1 đến 12 |
| `images/02-page.png` | Nhiều chain và filter tự viết, mục 13 đến 26 |

## Kiến thức cần có

- Đã xong [phần 00](../../00-introduction/notes/README.md): bean `SecurityFilterChain`, danh sách filter, log DEBUG.
- Biết `@Component`, `@Bean`, `@Order` của Spring Framework.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Ở ghi chú 2, viết một endpoint in ra đối tượng `Authentication` và gọi nó khi đăng nhập, khi ẩn danh.
3. Ở ghi chú 4, tự tạo lỗi filter chạy hai lần và lỗi 302 của API trước khi đọc cách sửa.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
