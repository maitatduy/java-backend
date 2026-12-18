# Notes: Plugin

Ghi chú chi tiết cho phần 05-plugins của module Maven, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Cấu hình plugin](01-configuring-plugins.md) | Khai báo plugin, khóa phiên bản, `configuration`, `pluginManagement`, phụ thuộc của plugin |
| 2 | [Compiler và resources](02-compiler-and-resources.md) | Phiên bản Java, tham số `javac`, annotation processor như Lombok và MapStruct, resources plugin |
| 3 | [Plugin kiểm thử](03-testing-plugins.md) | Surefire và quy tắc đặt tên test, failsafe cho test tích hợp, JaCoCo đo độ phủ |
| 4 | [Plugin đóng gói và chạy](04-packaging-plugins.md) | Manifest của jar, fat jar bằng shade, assembly, Spring Boot, jar mã nguồn, exec, war |
| 5 | [Thực hành](05-practice.md) | Cấu trúc thư mục, các dự án nên tạo, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Cấu hình plugin, compiler, kiểm thử, mục 1 đến 10 |
| `images/02-page.png` | Đóng gói, fat jar, chạy ứng dụng, mục 11 đến 20 |

## Kiến thức cần có

- [Vòng đời build](../../04-build-lifecycle/notes/README.md): phase, goal, binding, execution.
- [Scope](../../02-dependencies/notes/02-dependency-scopes.md): thư viện nào được đóng gói.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Với mỗi plugin, chạy `mvn help:describe -Dplugin=... -Ddetail` để xem đủ tham số.
4. Tạo cả ba loại fat jar ở ghi chú 4, mở bằng `jar tf` để so sánh bên trong.
5. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
