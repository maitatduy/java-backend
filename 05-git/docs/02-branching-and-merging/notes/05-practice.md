# 5. Thực hành

## Mục lục

1. [Cấu trúc thư mục gợi ý](#51-cấu-trúc-thư-mục-gợi-ý)
2. [Nội dung từng phần](#52-nội-dung-từng-phần)
3. [Lỗi thường gặp](#53-lỗi-thường-gặp)
4. [Thử nhanh với dòng lệnh](#54-thử-nhanh-với-dòng-lệnh)
5. [Bài tập](#55-bài-tập)
6. [Tự kiểm tra](#56-tự-kiểm-tra)

---

## 5.1 Cấu trúc thư mục gợi ý

```text
git-practice/
├── 00-introduction/
├── 01-basic-workflow/
└── 02-branching-and-merging/
    ├── theory/
    │   ├── shop-branches/          main, feature/login, feature/report, fix/typo
    │   └── conflict-lab/           hai nhánh cùng sửa App.java
    └── exercises/
        ├── ex01-branch-pointer/
        ├── ex02-switch-carry-changes/
        ├── ex03-detached-head/
        ├── ex04-fast-forward/
        ├── ex05-three-way/
        ├── ex06-no-ff-vs-ff-only/
        ├── ex07-resolve-conflict/
        ├── ex08-zdiff3/
        ├── ex09-cleanup-branches/
        └── ex10-find-bug/
```

---

## 5.2 Nội dung từng phần

| Phần | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `shop-branches` | Ghi chú 1, 2, 4 | Fast-forward, merge ba chiều, `--no-ff`, `--merged` |
| `conflict-lab` | Ghi chú 3 | Xung đột, `--abort`, giải quyết tay, `--theirs`, `zdiff3` |

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `Your local changes ... would be overwritten by checkout` | Thay đổi chưa commit xung đột với nhánh đích | Commit, `stash`, hoặc `restore` |
| Commit xong không thấy trên nhánh nào | Đang detached HEAD | `git branch ten <ma-commit>` |
| Merge nhầm chiều, `main` vào nhánh tính năng | Đứng sai nhánh | `git branch --show-current` trước khi merge |
| `CONFLICT (content)` | Hai nhánh sửa cùng chỗ | Sửa file, `add`, `commit` |
| Commit file còn `<<<<<<<` | Quên xóa dấu xung đột | Tìm dấu trước khi `add`, biên dịch và chạy test |
| `Not possible to fast-forward` | `--ff-only` khi nhánh đã tách | Merge thường, hoặc rebase ở phần 04 |
| `the branch ... is not fully merged` | Xóa nhánh còn commit chưa merge | Merge trước, hoặc `-D` nếu chắc chắn |
| `cannot delete branch ... used by worktree` | Đang đứng ở nhánh muốn xóa | Chuyển nhánh khác |
| Nhánh sống hàng tháng, merge toàn xung đột | Nhánh quá lâu | Nhánh ngắn, merge `main` vào thường xuyên |

---

## 5.4 Thử nhanh với dòng lệnh

```text
git switch -c feature/login
git log --oneline --graph --all
git merge --no-ff feature/login
git merge --abort
git branch --merged
git branch -d feature/login
```

---

## 5.5 Bài tập

1. **Con trỏ nhánh**: tạo nhánh, đọc file trong `.git/refs/heads`, commit hai lần và đọc lại để thấy con trỏ tiến lên.

2. **Thay đổi đi theo**: tạo tình huống chuyển nhánh mang theo thay đổi, và tình huống Git từ chối chuyển. Giải thích khác biệt.

3. **Detached HEAD**: chuyển tới một commit cũ, commit thêm, quay về `main`. Cứu commit đó bằng một nhánh mới.

4. **Fast-forward**: tạo nhánh, commit hai lần, merge vào `main` và chứng minh không có merge commit mới.

5. **Merge ba chiều**: tạo tình huống phải merge ba chiều, in hai commit cha của merge commit.

6. **--no-ff và --ff-only**: với cùng một nhánh, so sánh `log --graph` khi merge thường, `--no-ff`, và thử `--ff-only` khi nhánh đã tách.

7. **Giải quyết xung đột**: hai nhánh cùng sửa giá trong `Product.java`. Merge, giải quyết bằng cách giữ cả hai ý, biên dịch rồi commit.

8. **zdiff3**: lặp lại bài 7 với `merge.conflictStyle zdiff3`, giải thích phần giữa `|||||||` và `=======`.

9. **Dọn nhánh**: tạo năm nhánh, merge ba nhánh. Dùng `--merged` để xóa đúng ba nhánh đó bằng `-d`.

10. **Tìm bug**: một bạn muốn đưa `feature/cart` vào `main` và gõ chuỗi lệnh sau. Tìm năm vấn đề:

```text
git switch feature/cart
git merge main
# CONFLICT trong Cart.java, sửa vội rồi:
git add .
git commit -m "merge"
git branch -D main
git checkout 3fa2b1c
git commit -am "hotfix"
git switch feature/cart
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Nhánh là con trỏ, `HEAD`, `switch`, `switch -c`, chuyển nhánh khi có thay đổi, detached HEAD.
- Fast-forward, merge ba chiều, merge commit hai cha, `--no-ff`, `--ff-only`, đọc `log --graph`.
- Dấu xung đột, bốn bước giải quyết, `--abort`, `zdiff3`, `--ours`, `--theirs`.
- `--merged`, `-d` và `-D`, đổi tên nhánh, quy tắc đặt tên.
