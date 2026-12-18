# Notes: Profile và resources

Ghi chú chi tiết cho phần 07-profiles-and-resources của module Maven, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Profile](01-profiles.md) | Profile là gì, khai báo, bật tắt bằng `-P`, những gì đặt được trong profile, `help:active-profiles` |
| 2 | [Kích hoạt profile](02-profile-activation.md) | `activeByDefault` và cái bẫy của nó, kích hoạt theo property, biến môi trường, JDK, hệ điều hành, file, profile trong `settings.xml` |
| 3 | [Resource filtering](03-resource-filtering.md) | Thay biến trong resources, nguồn giá trị và thứ tự ưu tiên, file nhị phân bị hỏng, tách thư mục lọc và không lọc |
| 4 | [Profile Maven và cấu hình Spring](04-maven-profiles-vs-spring-config.md) | Thời điểm build và thời điểm chạy, filtering trong Spring Boot, một artifact cho mọi môi trường, khi nào nên dùng profile |
| 5 | [Thực hành](05-practice.md) | Cấu trúc thư mục, các dự án nên tạo, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Profile và kích hoạt, mục 1 đến 10 |
| `images/02-page.png` | Resource filtering, profile Maven và cấu hình Spring, mục 11 đến 20 |

## Kiến thức cần có

- [Property](../../01-pom-basics/notes/03-properties.md): các loại property và cách tham chiếu.
- [settings.xml](../../03-repositories/notes/04-settings-xml.md): nơi đặt profile cá nhân.
- [maven-resources-plugin](../../05-plugins/notes/02-compiler-and-resources.md): chép resources.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Với mỗi profile tự tạo, chạy `mvn help:active-profiles` để biết chắc nó có được bật hay không.
4. Bật filtering rồi mở file trong `target/classes` để thấy kết quả thay biến.
5. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
