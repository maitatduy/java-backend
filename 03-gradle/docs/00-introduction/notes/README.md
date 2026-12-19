# Notes: Giới thiệu Gradle

Ghi chú chi tiết cho phần 00-introduction của module Gradle, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Gradle là gì](01-what-is-gradle.md) | Build tool dựa trên task, Kotlin DSL, so sánh với Maven, khi nào chọn Gradle |
| 2 | [Cài đặt Gradle](02-installing-gradle.md) | JDK, tải và giải nén, biến môi trường, `gradle --version`, thư mục `~/.gradle`, Gradle trong IntelliJ |
| 3 | [Dự án đầu tiên](03-first-project.md) | `gradle init`, cấu trúc thư mục, đọc `settings.gradle.kts` và `build.gradle.kts`, `build`, `run`, đọc log build |
| 4 | [Wrapper, daemon và ba giai đoạn build](04-wrapper-daemon-and-build-phases.md) | `gradlew`, file của wrapper, Gradle Daemon, giai đoạn khởi tạo, cấu hình, thực thi |
| 5 | [Thực hành](05-practice.md) | Cấu trúc thư mục, các dự án nên tạo, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Gradle là gì, cài đặt, dự án đầu tiên, mục 1 đến 10 |
| `images/02-page.png` | Đọc log build, wrapper, daemon, ba giai đoạn build, mục 11 đến 20 |

## Kiến thức cần có

- Java Core: package, class, method `main`.
- [Build tool là gì](../../../../02-maven/docs/00-introduction/notes/01-what-is-a-build-tool.md) ở module Maven.
- [Quản lý phụ thuộc](../../../../02-maven/docs/02-dependencies/notes/README.md) của Maven: tọa độ GAV, Maven Central, scope.
- Dùng được terminal: `cd`, `ls` hoặc `dir`, biến môi trường.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Cài Gradle và tạo được dự án đầu tiên bằng `gradle init` trước khi sang phần 01.
4. Với mỗi khái niệm, đặt cạnh khái niệm tương ứng của Maven đã học để so sánh.
5. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
