# Notes: Hoàn tác và viết lại lịch sử

Ghi chú chi tiết cho phần 04-rewriting-history của module Git, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [reset](01-reset.md) | `--soft`, `--mixed`, `--hard`, khi nào dùng |
| 2 | [revert và cherry-pick](02-revert-and-cherry-pick.md) | Hoàn tác an toàn, revert merge commit, chép commit sang nhánh khác |
| 3 | [rebase](03-rebase.md) | Rebase lên `main`, xung đột, rebase tương tác, `--autosquash` |
| 4 | [reflog và quy tắc vàng](04-reflog-and-golden-rule.md) | Cứu commit bị mất, `ORIG_HEAD`, khi nào được viết lại lịch sử |
| 5 | [Thực hành](05-practice.md) | Cấu trúc thư mục, các bài thực hành, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | reset, revert, cherry-pick, mục 1 đến 10 |
| `images/02-page.png` | rebase, reflog, quy tắc vàng, mục 11 đến 20 |

## Kiến thức cần có

- [Merge](../../02-branching-and-merging/notes/02-merging.md) và [xung đột](../../02-branching-and-merging/notes/03-merge-conflicts.md).
- [Push bị từ chối](../../03-remote-repositories/notes/04-rejected-push-and-auth.md): vì sao không viết lại lịch sử đã push.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Luyện trên một repository thử. Trước mỗi lệnh nguy hiểm, ghi lại mã commit hiện tại để có đường lui.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
