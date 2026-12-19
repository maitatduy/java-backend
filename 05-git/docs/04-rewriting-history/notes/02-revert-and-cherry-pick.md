# 2. revert và cherry-pick

## Mục lục

1. [revert](#21-revert)
2. [revert bị xung đột](#22-revert-bị-xung-đột)
3. [revert một merge commit](#23-revert-một-merge-commit)
4. [cherry-pick](#24-cherry-pick)
5. [reset hay revert](#25-reset-hay-revert)
6. [Câu hỏi ôn tập](#26-câu-hỏi-ôn-tập)

---

## 2.1 revert

`git revert <commit>` tạo một **commit mới** làm ngược lại commit cũ. Lịch sử cũ giữ nguyên.

```text
ee39b35 Add C
2561b5a Set price 100
33d2b39 Add A
```

Hoàn tác `Set price 100`, kết quả thật:

```text
$ git revert --no-edit HEAD~1
[main 5b40687] Revert "Set price 100"
 1 file changed, 1 deletion(-)
 delete mode 100644 Price.txt
$ git log --oneline -4
5b40687 Revert "Set price 100"
ee39b35 Add C
2561b5a Set price 100
33d2b39 Add A
```

- Commit cũ vẫn còn, có thêm commit "Revert ...".
- Không sửa lịch sử, nên **an toàn với commit đã push**: người khác chỉ việc pull.
- Bỏ `--no-edit` thì Git mở trình soạn thảo để bạn ghi thêm lý do hoàn tác.

---

## 2.2 revert bị xung đột

Commit sau sửa ngay cạnh chỗ commit cần hoàn tác thì revert có thể xung đột. `Log.txt` có bốn dòng, mỗi commit thêm một dòng. Hoàn tác `Commit 3`, kết quả thật:

```text
$ git revert --no-edit HEAD~1
CONFLICT (content): Merge conflict in Log.txt
error: could not revert b0666e3... Commit 3
hint: After resolving the conflicts, mark them with
hint: "git add/rm <pathspec>", then run
hint: "git revert --continue".
```

Xử lý giống xung đột merge: sửa file, `git add`, rồi `git revert --continue`. Bỏ cuộc thì `git revert --abort`.

---

## 2.3 revert một merge commit

Merge commit có hai cha, Git không biết phải quay về phía nào. Kết quả thật:

```text
$ git revert --no-edit HEAD
error: commit 9d141ab431868cad1dd92fc7bfa1905cba72f7d5 is a merge but no -m option was given.
fatal: revert failed
```

Chỉ định cha thứ nhất, tức nhánh nhận:

```text
$ git revert --no-edit -m 1 HEAD
[main 6020b89] Revert "Merge feat"
 1 file changed, 1 deletion(-)
 delete mode 100644 Feat.txt
```

Toàn bộ tính năng của nhánh `feat` bị gỡ bằng một commit. Đây là một lợi ích của merge `--no-ff` ở phần 02.

---

## 2.4 cherry-pick

`git cherry-pick <commit>` **chép** một commit từ nhánh khác sang nhánh hiện tại. Nhánh `hotfix` có `Fix crash` và `Other work`, chỉ muốn đưa `Fix crash` vào `main`. Kết quả thật:

```text
$ git cherry-pick hotfix~1
[main 2be5c0c] Fix crash
 1 file changed, 1 insertion(+)
 create mode 100644 Fix.txt
$ git log --oneline -1 hotfix~1
4173f55 Fix crash
```

Commit mới `2be5c0c` có cùng nội dung nhưng **khác mã** với `4173f55`.

Ghi lại nguồn gốc bằng `-x`, kết quả thật của message:

```text
Other work

(cherry picked from commit 577e03af151b2ae63dfd78c94699830b4ef3ae7c)
```

| Dùng khi | Ví dụ |
|---|---|
| Đưa bản sửa lỗi sang nhánh phát hành cũ | Sửa trên `main`, chép sang `release/1.2` |
| Lấy một commit từ nhánh bị bỏ | Nhánh thử nghiệm có một commit đáng giữ |

Đừng dùng cherry-pick thay cho merge thường xuyên: cùng thay đổi nằm ở hai commit khác mã, dễ gây xung đột về sau.

---

## 2.5 reset hay revert

| | `reset` | `revert` |
|---|---|---|
| Cách hoàn tác | Dời nhánh, bỏ commit | Thêm commit ngược lại |
| Lịch sử | Bị viết lại | Giữ nguyên |
| Commit chưa push | Dùng được | Dùng được |
| Commit đã push lên nhánh dùng chung | **Không** | Dùng cái này |
| Để lại dấu vết | Không | Có, biết ai hoàn tác, khi nào |

---

## 2.6 Câu hỏi ôn tập

1. `revert` hoàn tác bằng cách nào? Lịch sử có đổi không?
2. Vì sao `revert` an toàn với commit đã push?
3. Khi nào revert bị xung đột? Xử lý thế nào?
4. Vì sao revert merge commit cần `-m 1`?
5. `cherry-pick` làm gì? Commit mới có cùng mã không?
6. `-x` thêm gì vào message?
7. Khi nào dùng `reset`, khi nào dùng `revert`?
