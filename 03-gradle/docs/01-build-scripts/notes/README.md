# Notes: Build script

Ghi chú chi tiết cho phần 01-build-scripts của module Gradle, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Các file của một build](01-build-files.md) | `settings.gradle.kts`, `build.gradle.kts`, `gradle.properties`, init script, đối tượng `Settings` và `Project` |
| 2 | [Kotlin DSL](02-kotlin-dsl.md) | Kotlin cần biết để đọc build script, lambda có receiver, gán property, so sánh với Groovy DSL, lỗi biên dịch script |
| 3 | [Property](03-properties.md) | `group`, `version`, `gradle.properties`, `-P`, biến môi trường, `providers`, extra property, thứ tự ưu tiên |
| 4 | [Plugin và repository](04-plugins-and-repositories.md) | Khối `plugins`, plugin core và plugin cộng đồng, `pluginManagement`, `repositories`, `mavenLocal` |
| 5 | [Thực hành](05-practice.md) | Cấu trúc thư mục, các dự án nên tạo, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Các file của build, Kotlin DSL, mục 1 đến 10 |
| `images/02-page.png` | Property, plugin, repository, mục 11 đến 20 |

## Kiến thức cần có

- [Dự án đầu tiên](../../00-introduction/notes/03-first-project.md): cấu trúc build do `gradle init` sinh ra.
- [Ba giai đoạn build](../../00-introduction/notes/04-wrapper-daemon-and-build-phases.md): cấu hình và thực thi.
- Đọc được cú pháp Java cơ bản. Không cần biết Kotlin trước.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Mở build script trong IntelliJ, bấm giữ Ctrl và click vào từng hàm để xem nó thuộc về đối tượng nào.
4. Thử mọi cách truyền property ở ghi chú 3 và in giá trị ra để thấy thứ tự ưu tiên.
5. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
