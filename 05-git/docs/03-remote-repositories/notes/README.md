# Notes: Repository từ xa

Ghi chú chi tiết cho phần 03-remote-repositories của module Git, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Remote và nhánh theo dõi](01-remotes.md) | `remote add`, `origin`, `origin/main`, `branch -a`, `remote show` |
| 2 | [Push và upstream](02-push-and-upstream.md) | `push -u`, `branch -vv`, đẩy và xóa nhánh trên máy chủ, `--prune` |
| 3 | [Fetch và pull](03-fetch-and-pull.md) | Ahead, behind, diverged, pull fast-forward, merge, rebase |
| 4 | [Push bị từ chối và xác thực](04-rejected-push-and-auth.md) | `fetch first`, `non-fast-forward`, `--force-with-lease`, HTTPS, SSH |
| 5 | [Thực hành](05-practice.md) | Cấu trúc thư mục, các bài thực hành, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Remote, push, upstream, mục 1 đến 10 |
| `images/02-page.png` | Fetch, pull, push bị từ chối, xác thực, mục 11 đến 20 |

## Kiến thức cần có

- [Nhánh](../../02-branching-and-merging/notes/01-branches.md): nhánh là con trỏ, `HEAD`.
- [Merge](../../02-branching-and-merging/notes/02-merging.md): fast-forward và merge ba chiều.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Tạo một bare repository làm máy chủ và hai bản clone đóng vai hai người, như trong ghi chú. Không cần tài khoản GitHub.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
