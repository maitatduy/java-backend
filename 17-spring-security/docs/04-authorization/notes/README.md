# Notes: Phân quyền

Ghi chú chi tiết cho phần 04-authorization, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Phân quyền theo URL](01-url-authorization.md) | `authorizeHttpRequests`, thứ tự quy tắc, phương thức HTTP, lỗi `anyRequest` không đứng cuối |
| 2 | [Role và authority](02-roles-and-authorities.md) | Tiền tố `ROLE_`, `hasRole` và `hasAuthority`, quyền chi tiết, phân cấp role |
| 3 | [Phân quyền theo method](03-method-security.md) | `@EnableMethodSecurity`, `@PreAuthorize`, `@PostAuthorize`, tham số, gọi nội bộ |
| 4 | [Lỗi phân quyền hay gặp](04-authorization-pitfalls.md) | Đọc dữ liệu của người khác, advice nuốt lỗi 403, 403 hay 404, kiểm tra ở tầng dữ liệu |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các file nên viết, cách chạy, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Quy tắc URL, role và authority, mục 1 đến 13 |
| `images/02-page.png` | Method security và lỗi phân quyền, mục 14 đến 28 |

## Kiến thức cần có

- Đã xong [phần 03](../../03-authentication-mechanisms/notes/README.md): đăng nhập, 401 và 403.
- [Phần 04 module 13](../../../../13-spring-boot-rest-api/docs/04-exception-handling/notes/README.md): `@RestControllerAdvice` bắt mọi ngoại lệ.
- AOP và proxy của [Spring Framework](../../../../12-spring-framework/docs/05-aop/notes/README.md).

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Dựng bốn user với quyền khác nhau và lập bảng ai gọi được endpoint nào trước khi viết quy tắc.
3. Ở ghi chú 3, tự tạo lỗi gọi nội bộ để thấy `@PreAuthorize` bị bỏ qua.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
