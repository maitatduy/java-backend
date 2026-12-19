# Notes: Bên trong Git và thực hành tốt

Ghi chú chi tiết cho phần 07-internals-and-best-practices của module Git, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Đối tượng Git](01-objects.md) | blob, tree, commit, tag, `hash-object`, `cat-file` |
| 2 | [Ref và pack](02-refs-and-packs.md) | `HEAD`, nhánh là một file, `packed-refs`, `gc` |
| 3 | [Hook](03-hooks.md) | `pre-commit`, `commit-msg`, `--no-verify`, `core.hooksPath` |
| 4 | [Xuống dòng, secret và thực hành tốt](04-line-endings-secrets-best-practices.md) | `autocrlf`, `.gitattributes`, lỡ commit mật khẩu, danh sách thói quen tốt |
| 5 | [Thực hành](05-practice.md) | Cấu trúc thư mục, các bài thực hành, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Đối tượng, ref, pack, mục 1 đến 10 |
| `images/02-page.png` | Hook, xuống dòng, secret, thực hành tốt, mục 11 đến 20 |

## Kiến thức cần có

- [Ba vùng làm việc](../../00-introduction/notes/03-three-areas.md).
- [Nhánh là con trỏ](../../02-branching-and-merging/notes/01-branches.md).
- [Conventional Commits](../../06-collaboration-workflows/notes/03-commit-messages.md).

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Mở thư mục `.git` của một repository mới tạo, chạy từng lệnh `cat-file` trong ghi chú và đối chiếu.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
