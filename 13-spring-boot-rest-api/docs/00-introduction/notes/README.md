# Notes: Giới thiệu Spring Boot

Ghi chú chi tiết cho phần 00-introduction, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Spring Boot là gì](01-what-is-spring-boot.md) | Vấn đề của Spring thuần, starter, auto-configuration, server nhúng, file jar chạy được |
| 2 | [Cấu trúc dự án](02-project-structure.md) | Spring Initializr, `pom.xml` với parent, lớp main, `@SpringBootApplication`, vị trí package |
| 3 | [Auto-configuration](03-auto-configuration.md) | Điều kiện `@Conditional`, báo cáo `--debug`, thay bean mặc định, loại bỏ một cấu hình |
| 4 | [Cấu hình và chạy ứng dụng](04-configuration-and-running.md) | `application.properties` và YAML, thứ tự ưu tiên, profile, cổng, lỗi khởi động, actuator |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các file nên viết, cách chạy, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Boot, starter và cấu trúc, mục 1 đến 12 |
| `images/02-page.png` | Auto-config và cấu hình, mục 13 đến 25 |

## Môi trường thử

Mọi kết quả ghi là "Kết quả thật" trong module này được chạy trên:

- Spring Boot 3.5.16, kéo theo Spring Framework 6.2.19, Tomcat 10.1.55, Jackson 2.21.4.
- Java 17.
- Gọi API bằng `curl`.

Spring Boot 4 đã ra mắt và đổi một số chi tiết. Những chỗ khác biệt quan trọng được ghi chú là theo tài liệu, chưa chạy thử trong module này.

## Kiến thức cần có

- [Spring Framework](../../../../12-spring-framework/docs/00-introduction/notes/README.md): IoC container, bean, `@Configuration`, `@Bean`, profile.
- [Maven](../../../../02-maven/docs/00-introduction/notes/README.md): `pom.xml`, phụ thuộc, `mvn package`.
- Biết HTTP ở mức dùng trình duyệt. Phần 01 sẽ nói kỹ hơn.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Tạo dự án theo ghi chú 2 và chạy được `GET /hello` trước khi đọc tiếp.
3. Ở ghi chú 3, chạy ứng dụng với `--debug` và tự đọc báo cáo điều kiện.
4. Ở ghi chú 4, cố ý gây lỗi trùng cổng và lỗi tiếng Việt trong file cấu hình để quen với chúng.
5. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
