# Notes: Dự án nhiều project

Ghi chú chi tiết cho phần 05-multi-project của module Gradle, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Cấu trúc và settings](01-structure-and-settings.md) | `include`, đường dẫn project, `gradle projects`, repository dùng chung, `RepositoriesMode` |
| 2 | [Phụ thuộc giữa các project](02-project-dependencies.md) | `project(":x")`, `api` và `implementation` giữa project, thứ tự build, phụ thuộc vòng |
| 3 | [Convention plugin](03-convention-plugins.md) | `allprojects`, `subprojects` và vì sao tránh, `buildSrc`, `build-logic`, precompiled script plugin |
| 4 | [Chạy task trong build nhiều project](04-running-tasks.md) | Đường dẫn task, chạy từ thư mục con, chạy song song, so với reactor của Maven |
| 5 | [Thực hành](05-practice.md) | Cấu trúc thư mục, các dự án nên tạo, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Cấu trúc, settings, phụ thuộc giữa project, mục 1 đến 10 |
| `images/02-page.png` | Convention plugin, chạy task, mục 11 đến 20 |

## Kiến thức cần có

- [Các file của một build](../../01-build-scripts/notes/01-build-files.md): vai trò của `settings.gradle.kts`.
- [Configuration](../../03-dependencies/notes/01-configurations.md): `api` và `implementation`.
- [Multi-module của Maven](../../../../02-maven/docs/06-multi-module/notes/README.md): để so sánh với reactor.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Tách một dự án một project thành ba project `common`, `service`, `api`, giữ cho `gradle build` vẫn chạy.
4. Gom mọi cấu hình lặp lại vào một convention plugin, sau đó mỗi `build.gradle.kts` chỉ còn vài dòng.
5. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
