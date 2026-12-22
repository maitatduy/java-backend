# Notes: Giới thiệu Spring Security

Ghi chú chi tiết cho phần 00-introduction, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Khái niệm bảo mật](01-security-concepts.md) | Xác thực, phân quyền, 401 và 403, principal, các mối đe dọa chính |
| 2 | [Hành vi mặc định](02-default-behavior.md) | Thêm starter, mật khẩu sinh tự động, 401 hay 302, trang đăng nhập, header bảo mật |
| 3 | [Cấu hình đầu tiên](03-first-configuration.md) | User qua thuộc tính, bean `SecurityFilterChain`, danh sách filter, log DEBUG |
| 4 | [Bất ngờ đầu tiên](04-first-surprises.md) | POST bị 401 vì CSRF, trang `/error`, 404 thành 401, cách đọc log để tìm nguyên nhân |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các file nên viết, cách chạy, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Khái niệm và mặc định, mục 1 đến 14 |
| `images/02-page.png` | Cấu hình đầu tiên và CSRF, mục 15 đến 28 |

## Môi trường thử

Mọi kết quả ghi là "Kết quả thật" trong module này được chạy trên:

- Spring Boot 3.5.16, kéo theo Spring Security 6.5.11, Spring Framework 6.2.19, Tomcat 10.1.55.
- Java 17.
- Gọi API bằng `curl`, test bằng `spring-security-test`.

Spring Boot 4 đi kèm Spring Security 7 và đổi một số chi tiết. Những chỗ đó được ghi chú là theo tài liệu, chưa chạy thử trong module này.

## Kiến thức cần có

- [Spring Boot REST API](../../../../13-spring-boot-rest-api/docs/00-introduction/notes/README.md): controller, xử lý lỗi, ProblemDetail, test với MockMvc.
- Servlet ở mức biết filter, session và cookie là gì. Ghi chú 1 của phần 01 nhắc lại phần cần thiết.
- HTTP: header, mã trạng thái, cookie.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Ở ghi chú 2, thêm starter vào một ứng dụng có sẵn và tự gọi lại các endpoint cũ bằng `curl`.
3. Ở ghi chú 4, bật log DEBUG của Spring Security và đọc từng dòng cho một request bị từ chối.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
