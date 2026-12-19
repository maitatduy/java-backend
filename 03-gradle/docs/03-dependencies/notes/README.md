# Notes: Quản lý phụ thuộc

Ghi chú chi tiết cho phần 03-dependencies của module Gradle, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Configuration](01-configurations.md) | `implementation`, `api`, `compileOnly`, `runtimeOnly`, `testImplementation`, `annotationProcessor`, classpath, so với scope Maven |
| 2 | [Version catalog](02-version-catalog.md) | `libs.versions.toml`, `versions`, `libraries`, `bundles`, `plugins`, cách đặt tên alias |
| 3 | [Giải quyết xung đột](03-conflict-resolution.md) | Bản cao nhất thắng, `dependencies`, `dependencyInsight`, `strictly`, `constraints`, `exclude`, `failOnVersionConflict` |
| 4 | [Platform và locking](04-platforms-and-locking.md) | `platform`, BOM, `enforcedPlatform`, `java-platform`, dependency locking |
| 5 | [Thực hành](05-practice.md) | Cấu trúc thư mục, các dự án nên tạo, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Configuration, version catalog, mục 1 đến 10 |
| `images/02-page.png` | Xung đột phiên bản, platform, locking, mục 11 đến 20 |

## Kiến thức cần có

- [Quản lý phụ thuộc của Maven](../../../../02-maven/docs/02-dependencies/notes/README.md): tọa độ, scope, phụ thuộc bắc cầu, BOM.
- [Plugin và repository](../../01-build-scripts/notes/04-plugins-and-repositories.md) của Gradle.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Mỗi khi thêm hoặc đổi phụ thuộc, chạy `gradle dependencies --configuration compileClasspath` để xem cây.
4. Tạo hai thư viện nhỏ dùng hai phiên bản khác nhau của cùng một thư viện, so sánh kết quả với Maven.
5. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
