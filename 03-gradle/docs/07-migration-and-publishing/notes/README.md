# Notes: Chuyển đổi, phát hành và thực hành tốt

Ghi chú chi tiết cho phần 07-migration-and-publishing của module Gradle, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Chuyển từ Maven sang Gradle](01-migrating-from-maven.md) | `gradle init --type pom`, những gì bị chuyển sai, cách sửa |
| 2 | [Phát hành thư viện](02-publishing.md) | `maven-publish`, publication, repository, snapshot và release |
| 3 | [Gradle trên CI](03-ci.md) | Wrapper, GitHub Actions, cache trên CI |
| 4 | [Xử lý sự cố và thực hành tốt](04-troubleshooting-and-best-practices.md) | Đọc lỗi, các cờ chẩn đoán, danh sách thực hành tốt |
| 5 | [Thực hành](05-practice.md) | Cấu trúc thư mục, các dự án nên tạo, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Chuyển từ Maven, phát hành, mục 1 đến 10 |
| `images/02-page.png` | CI, xử lý sự cố, thực hành tốt, mục 11 đến 20 |

## Kiến thức cần có

- [Dự án nhiều project](../../05-multi-project/notes/README.md) và convention plugin.
- [Hiệu năng build](../../06-build-performance/notes/README.md): build cache, configuration cache.
- [Resource filtering của Maven](../../../../02-maven/docs/07-profiles-and-resources/notes/03-resource-filtering.md): để hiểu phần bị mất khi chuyển đổi.
- [Deploy và phát hành với Maven](../../../../02-maven/docs/08-release-and-best-practices/notes/README.md): để so sánh.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Lấy một dự án Maven nhiều module đã làm ở module 02, chuyển sang Gradle, so sánh từng file jar sinh ra.
4. Phát hành thư viện vào một thư mục trong `build`, mở pom sinh ra để kiểm tra.
5. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
