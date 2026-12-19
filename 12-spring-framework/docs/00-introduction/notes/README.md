# Notes: Giới thiệu Spring Framework

Ghi chú chi tiết cho phần 00-introduction, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Spring là gì](01-what-is-spring.md) | Vấn đề Spring giải quyết, IoC container, bean, lịch sử phiên bản |
| 2 | [Module và hệ sinh thái](02-modules-and-ecosystem.md) | Các module chính, Spring Framework và Spring Boot, các dự án Spring khác |
| 3 | [ApplicationContext](03-application-context.md) | BeanFactory, ApplicationContext, các cách tạo context, lấy bean, đóng context |
| 4 | [Tạo dự án và lỗi thường gặp](04-project-setup-and-errors.md) | Maven, phụ thuộc, bean đầu tiên, đọc stack trace của Spring |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các file nên viết, cách chạy, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Spring là gì, các module, hệ sinh thái, mục 1 đến 10 |
| `images/02-page.png` | ApplicationContext và bean đầu tiên, mục 11 đến 20 |

## Kiến thức cần có

- Java Core: class, interface, constructor, annotation, generic.
- Biết dùng Maven ở mức cơ bản: `pom.xml`, `mvn compile`.
- Dùng được IDE để chạy method `main`.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Tạo dự án ở ghi chú số 4 và chạy được bean đầu tiên trước khi đọc phần sau.
4. Cố ý gây lỗi như quên `@Component` để quen với exception của Spring.
5. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
