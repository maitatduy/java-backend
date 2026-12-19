# Notes: Task

Ghi chú chi tiết cho phần 02-tasks của module Gradle, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Định nghĩa task](01-defining-tasks.md) | `tasks.register`, `group`, `description`, `doFirst`, `doLast`, `register` và `create`, tên viết tắt |
| 2 | [Phụ thuộc và thứ tự](02-dependencies-and-ordering.md) | `dependsOn`, `finalizedBy`, `mustRunAfter`, `shouldRunAfter`, `onlyIf`, `enabled`, task vòng đời |
| 3 | [Incremental build](03-incremental-build.md) | `inputs`, `outputs`, `UP-TO-DATE`, lý do chạy lại, `--rerun`, task class tự viết |
| 4 | [Các kiểu task có sẵn](04-built-in-task-types.md) | `Copy`, `Sync`, `Zip`, `Delete`, `Exec`, cấu hình mọi task cùng kiểu |
| 5 | [Thực hành](05-practice.md) | Cấu trúc thư mục, các dự án nên tạo, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Định nghĩa task, phụ thuộc và thứ tự, mục 1 đến 10 |
| `images/02-page.png` | Incremental build, các kiểu task có sẵn, mục 11 đến 20 |

## Kiến thức cần có

- [Ba giai đoạn build](../../00-introduction/notes/04-wrapper-daemon-and-build-phases.md): cấu hình và thực thi.
- [Kotlin DSL](../../01-build-scripts/notes/02-kotlin-dsl.md): lambda có receiver, không dùng `project` trong `doLast`.
- [Property](../../01-build-scripts/notes/03-properties.md): `providers.gradleProperty`.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Tạo một build trống không có plugin, tự viết các task trong ghi chú và chạy với `--console=plain` để thấy rõ từng dòng `> Task`.
4. Chạy mỗi task hai lần để quan sát `UP-TO-DATE`, rồi sửa đầu vào và chạy với `--info` để đọc lý do.
5. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
