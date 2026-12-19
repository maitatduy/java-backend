# Notes: Hiệu năng build

Ghi chú chi tiết cho phần 06-build-performance của module Gradle, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Đo trước khi tối ưu](01-measuring.md) | `--profile`, `--info`, build scan, đọc dòng `actionable tasks` |
| 2 | [Build cache](02-build-cache.md) | `FROM-CACHE`, cache cục bộ, `@CacheableTask`, cache từ xa |
| 3 | [Configuration cache](03-configuration-cache.md) | Lưu và dùng lại đồ thị task, khi nào bị làm mới, lỗi tương thích |
| 4 | [Daemon, song song và tinh chỉnh](04-daemon-parallel-and-tuning.md) | Bộ nhớ daemon, `--parallel`, theo dõi file, danh sách kiểm tra |
| 5 | [Thực hành](05-practice.md) | Cấu trúc thư mục, các dự án nên tạo, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Đo hiệu năng, build cache, mục 1 đến 10 |
| `images/02-page.png` | Configuration cache, daemon, song song, mục 11 đến 20 |

## Kiến thức cần có

- [Incremental build](../../02-tasks/notes/03-incremental-build.md): `inputs`, `outputs`, `UP-TO-DATE`.
- [Ba giai đoạn build](../../00-introduction/notes/04-wrapper-daemon-and-build-phases.md): configuration và execution.
- [Dự án nhiều project](../../05-multi-project/notes/README.md).

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Chọn một build nhiều project, đo thời gian `clean build` trước khi bật từng tính năng, ghi lại bảng so sánh.
4. Mỗi lần build có task chạy lại bất ngờ, đọc lý do bằng `--info` trước khi đoán.
5. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
