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
├── 02-branching-and-merging/
├── 03-remote-repositories/
└── 04-rewriting-history/
    ├── theory/
    │   ├── reset-lab/              bốn commit nối vào Log.txt, thử ba chế độ reset
    │   ├── revert-lab/             revert thường, revert xung đột, revert merge
    │   └── rebase-lab/             rebase lên main, xung đột, rebase -i, autosquash
    └── exercises/
        ├── ex01-reset-modes/
        ├── ex02-squash-with-reset/
        ├── ex03-revert-pushed/
        ├── ex04-revert-merge/
        ├── ex05-cherry-pick-hotfix/
        ├── ex06-rebase-onto-main/
        ├── ex07-rebase-conflict/
        ├── ex08-interactive-cleanup/
        ├── ex09-reflog-rescue/
        └── ex10-find-bug/
```

---

## 5.2 Nội dung từng phần

| Phần | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `reset-lab` | Ghi chú 1, 4 | `status -s` sau từng chế độ, cứu commit bằng reflog |
| `revert-lab` | Ghi chú 2 | Commit "Revert ...", xung đột khi revert, `-m 1` |
| `rebase-lab` | Ghi chú 3, 4 | Mã commit đổi, `--continue`, `-i`, `--autosquash`, `ORIG_HEAD` |

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| Mất code sau `reset --hard` | Có thay đổi chưa commit | `status` trước, commit hoặc stash; commit đã có thì tìm trong reflog |
| Push bị từ chối sau reset, amend, rebase | Đã viết lại lịch sử đã push | Nhánh dùng chung: dùng `revert`. Nhánh riêng: `--force-with-lease` |
| `is a merge but no -m option was given` | Revert merge commit | `git revert -m 1 <merge>` |
| `could not revert ...` | Commit sau sửa gần chỗ đó | Giải quyết, `add`, `revert --continue` |
| `could not apply ...` khi rebase | Xung đột | Giải quyết, `add`, `rebase --continue`, hoặc `--abort` |
| Giải quyết xung đột lặp đi lặp lại khi rebase | Nhiều commit cùng đụng một chỗ | Gộp commit trước, hoặc merge thay vì rebase |
| Rebase xong thấy sai | Chọn nhầm lệnh, giải quyết xung đột sai | `git reset --hard ORIG_HEAD` |
| Sửa dòng `pick` nhưng rebase không làm gì | Lưu sai file hoặc đóng trình soạn thảo mà không lưu | Mở lại, lưu đúng danh sách việc |
| Commit trùng nội dung ở hai nhánh | Lạm dụng cherry-pick | Merge thay vì cherry-pick |

---

## 5.4 Thử nhanh với dòng lệnh

```text
git reset --soft HEAD~3
git revert --no-edit HEAD
git cherry-pick -x <commit>
git rebase -i --autosquash main
git reflog -10
git reset --hard ORIG_HEAD
```

---

## 5.5 Bài tập

1. **Ba chế độ reset**: lặp lại ghi chú 1 trên repository của bạn, chụp `git status -s` và `git log --oneline` sau mỗi chế độ.

2. **Gộp commit bằng reset**: tạo bốn commit "wip", gộp thành một commit có message tốt bằng `reset --soft`.

3. **Revert commit đã push**: dùng bộ `server.git`, An và Bình ở phần 03. An revert một commit đã push, Bình pull về mà không gặp lỗi.

4. **Revert merge**: merge `--no-ff` một nhánh tính năng, rồi gỡ cả tính năng bằng một lệnh revert.

5. **Cherry-pick bản sửa lỗi**: sửa lỗi trên `main`, chép sang nhánh `release/1.0` với `-x`.

6. **Rebase lên main**: tạo nhánh có ba commit, `main` có hai commit mới. Rebase và vẽ lịch sử trước và sau.

7. **Xung đột khi rebase**: tạo xung đột ở hai trong ba commit. Giải quyết lần lượt, thử cả `--skip` và `--abort`.

8. **Dọn commit**: tạo sáu commit lộn xộn có "wip", "fix typo", commit debug. Dùng `rebase -i` để còn hai commit sạch.

9. **Cứu commit**: tạo ba tình huống mất commit: `reset --hard`, `branch -D`, commit trong detached HEAD. Cứu cả ba bằng reflog.

10. **Tìm bug**: một bạn gõ chuỗi lệnh sau trên nhánh `main` dùng chung. Tìm năm vấn đề:

```text
git log --oneline -3
# a1 Add payment  b2 Bad config  c3 Add cart  (b2 đã push từ hôm qua)
git reset --hard HEAD~2
git push --force
git cherry-pick a1
git rebase -i HEAD~5
git push -f
```

Biết rằng: trong working tree đang có một file sửa dở chưa commit, và Bình đã pull `a1` về máy.

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- `reset --soft`, `--mixed`, `--hard`: vùng nào bị đặt lại, khi nào dùng.
- `revert` thường, xung đột, `-m 1`; `cherry-pick`, `-x`; reset hay revert.
- `rebase` lên `main`, xử lý xung đột, rebase tương tác, `fixup` và `--autosquash`, merge hay rebase.
- `reflog`, `ORIG_HEAD`, `fsck --lost-found`, những gì không cứu được, quy tắc vàng.
