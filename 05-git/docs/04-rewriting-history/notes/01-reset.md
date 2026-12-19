# 1. reset

## Mục lục

1. [reset làm gì](#11-reset-làm-gì)
2. [--soft](#12---soft)
3. [--mixed](#13---mixed)
4. [--hard](#14---hard)
5. [So sánh ba chế độ](#15-so-sánh-ba-chế-độ)
6. [Khi nào dùng reset](#16-khi-nào-dùng-reset)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 reset làm gì

`git reset <commit>` **dời nhánh hiện tại** về một commit khác. Các commit phía sau không còn thuộc nhánh nữa. Chế độ quyết định staging area và working tree có bị đổi theo không.

Ví dụ: repository có bốn commit, mỗi commit thêm một dòng vào `Log.txt`.

```text
80fa138 Commit 4
b0666e3 Commit 3
9917b98 Commit 2
7e24692 Commit 1
```

---

## 1.2 --soft

Kết quả thật:

```text
$ git reset --soft HEAD~1
$ git log --oneline -1
b0666e3 Commit 3
$ git status -s
M  Log.txt
```

Nhánh lùi một commit. Thay đổi của `Commit 4` **vẫn nằm trong staging area**, sẵn sàng commit lại. Dùng để gộp vài commit cuối thành một, hoặc viết lại message.

---

## 1.3 --mixed

Chế độ mặc định khi không ghi cờ. Kết quả thật:

```text
$ git reset HEAD~1
Unstaged changes after reset:
M	Log.txt
$ git status -s
 M Log.txt
```

Thay đổi ra khỏi staging area nhưng **vẫn còn trong working tree**. Dùng khi muốn chia lại commit, `add` từng phần khác đi.

---

## 1.4 --hard

Kết quả thật:

```text
$ git reset --hard HEAD~1
HEAD is now at b0666e3 Commit 3
$ git status -s
                      (sạch)
$ tail -1 Log.txt
line 3
```

Staging area và working tree bị ghi đè theo commit đích. Dòng `line 4` biến mất khỏi file.

- Commit bị bỏ vẫn cứu được bằng `reflog` trong một thời gian, ghi chú 4.
- **Thay đổi chưa commit** thì mất vĩnh viễn.
- Chạy `git status` trước `--hard`. Có gì chưa commit muốn giữ thì commit hoặc stash trước.

---

## 1.5 So sánh ba chế độ

| Chế độ | Nhánh | Staging area | Working tree | Mất dữ liệu? |
|---|---|---|---|---|
| `--soft` | Dời | Giữ | Giữ | Không |
| `--mixed`, mặc định | Dời | Đặt lại theo commit đích | Giữ | Không |
| `--hard` | Dời | Đặt lại | Đặt lại | Thay đổi chưa commit |

```text
                     nhánh    staging    working tree
 git reset --soft      ✓
 git reset --mixed     ✓         ✓
 git reset --hard      ✓         ✓           ✓
```

Dấu `✓` là vùng bị đặt lại theo commit đích.

---

## 1.6 Khi nào dùng reset

| Tình huống | Lệnh |
|---|---|
| Gộp ba commit cuối chưa push thành một | `git reset --soft HEAD~3`, rồi `git commit` |
| Chia commit cuối thành nhiều commit | `git reset HEAD~1`, rồi `add -p` từng phần |
| Bỏ hẳn commit cuối chưa push | `git reset --hard HEAD~1` |
| Đưa nhánh về giống hệt máy chủ | `git fetch`, `git reset --hard origin/main` |
| Bỏ `add` một file | `git reset file`, tương đương `git restore --staged file` |
| Hoàn tác commit **đã push** | Không dùng reset, dùng `git revert` ở ghi chú 2 |

---

## 1.7 Câu hỏi ôn tập

1. `git reset` dời cái gì?
2. Sau `reset --soft HEAD~1`, thay đổi của commit cuối nằm ở đâu?
3. Chế độ mặc định của `reset` là gì? Thay đổi nằm ở đâu sau đó?
4. `reset --hard` làm mất gì? Cái gì còn cứu được?
5. Gộp ba commit cuối thành một bằng `reset` thế nào?
6. Đưa nhánh về giống hệt máy chủ thế nào?
7. Vì sao không dùng `reset` cho commit đã push?
