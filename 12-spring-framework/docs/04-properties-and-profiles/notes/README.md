# Notes: Properties và Profile

Ghi chú chi tiết cho phần 04-properties-and-profiles, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Cấu hình bên ngoài](01-externalized-configuration.md) | File properties, @PropertySource, @Value, giá trị mặc định, bí mật |
| 2 | [Environment và SpEL](02-environment-and-spel.md) | Environment, PropertySource, thứ tự ưu tiên, SpEL, Resource |
| 3 | [Profile](03-profiles.md) | @Profile, bật profile, biểu thức profile, file theo profile |
| 4 | [Bean có điều kiện](04-conditional-beans.md) | @Conditional, Condition tự viết, quan hệ với @Profile và Spring Boot |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các file nên viết, cách chạy, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Properties, @Value, Environment và SpEL, mục 1 đến 10 |
| `images/02-page.png` | Profile và bean có điều kiện, mục 11 đến 20 |

## Kiến thức cần có

- Đã xong phần 03, đặc biệt mục `BeanFactoryPostProcessor`.
- Biết biến môi trường và tham số `-D` của lệnh `java`.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Tạo file `app.properties` và đọc cùng một key bằng `@Value` và `Environment`.
3. Truyền cùng một key bằng file, biến môi trường và `-D` để tự kiểm chứng thứ tự ưu tiên.
4. Chạy cùng một ứng dụng với profile `dev` rồi `prod`, quan sát bean nào được tạo.
5. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
