# Notes: Nhánh và merge

Ghi chú chi tiết cho phần 02-branching-and-merging của module Git, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Nhánh](01-branches.md) | Nhánh là con trỏ, `HEAD`, `switch`, detached HEAD |
| 2 | [Merge](02-merging.md) | Fast-forward, merge ba chiều, `--no-ff`, đọc `log --graph` |
| 3 | [Xung đột khi merge](03-merge-conflicts.md) | Dấu xung đột, giải quyết, `--abort`, `zdiff3`, `--ours`, `--theirs` |
| 4 | [Quản lý nhánh](04-branch-management.md) | Liệt kê, `--merged`, xóa, đổi tên, đặt tên nhánh |
| 5 | [Thực hành](05-practice.md) | Cấu trúc thư mục, các bài thực hành, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Nhánh và merge, mục 1 đến 10 |
| `images/02-page.png` | Xung đột và quản lý nhánh, mục 11 đến 20 |

## Kiến thức cần có

- [Stage và commit](../../01-basic-workflow/notes/01-staging-and-committing.md).
- [Xem thay đổi](../../01-basic-workflow/notes/02-viewing-changes.md): đọc diff, `log`.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Sau mỗi lệnh, chạy `git log --oneline --graph --all` để thấy các con trỏ nhánh di chuyển.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
