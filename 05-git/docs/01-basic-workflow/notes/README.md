# Notes: Quy trình làm việc cơ bản

Ghi chú chi tiết cho phần 01-basic-workflow của module Git, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Stage và commit](01-staging-and-committing.md) | Các cách `add`, `add -p`, message tốt, `commit --amend` |
| 2 | [Xem thay đổi](02-viewing-changes.md) | `diff`, `diff --staged`, `show`, các tùy chọn của `log` |
| 3 | [.gitignore](03-gitignore.md) | Mẫu bỏ qua, phủ định, `check-ignore`, file đã được theo dõi |
| 4 | [Hoàn tác thay đổi cục bộ](04-undoing-local-changes.md) | `restore`, `restore --staged`, `--source`, `rm`, `mv` |
| 5 | [Thực hành](05-practice.md) | Cấu trúc thư mục, các bài thực hành, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Stage, commit, xem thay đổi, mục 1 đến 10 |
| `images/02-page.png` | .gitignore và hoàn tác, mục 11 đến 20 |

## Kiến thức cần có

- [Ba vùng làm việc](../../00-introduction/notes/03-three-areas.md): working tree, staging area, repository.
- [Repository đầu tiên](../../00-introduction/notes/04-first-repository.md): `init`, `add`, `commit`, `log`.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Với mỗi lệnh, chạy `git status` trước và sau để thấy lệnh đã chuyển file giữa các vùng thế nào.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
