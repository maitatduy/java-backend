# Notes: Stash, tag và tra cứu lịch sử

Ghi chú chi tiết cho phần 05-stash-tags-and-inspection của module Git, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [stash](01-stash.md) | Cất tạm thay đổi, `pop` và `apply`, file chưa theo dõi, xung đột |
| 2 | [tag](02-tags.md) | Lightweight và annotated, push tag, `describe`, checkout một phiên bản |
| 3 | [Tìm trong lịch sử](03-searching-history.md) | `log -S`, `-G`, `--grep`, `--author`, `-L`, `show rev:path` |
| 4 | [blame và bisect](04-blame-and-bisect.md) | Ai sửa dòng này, tìm commit gây lỗi bằng tìm kiếm nhị phân |
| 5 | [Thực hành](05-practice.md) | Cấu trúc thư mục, các bài thực hành, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | stash và tag, mục 1 đến 10 |
| `images/02-page.png` | Tìm trong lịch sử, blame, bisect, mục 11 đến 20 |

## Kiến thức cần có

- [Xem thay đổi](../../01-basic-workflow/notes/02-viewing-changes.md): `log`, `diff`, `show`.
- [Nhánh](../../02-branching-and-merging/notes/01-branches.md): detached HEAD.
- [Remote](../../03-remote-repositories/notes/02-push-and-upstream.md): push lên máy chủ.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Với `bisect`, tự tạo một repository hai mươi commit có một commit gây lỗi, như ghi chú 4.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
