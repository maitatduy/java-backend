# 3. Xung đột khi merge

## Mục lục

1. [Khi nào có xung đột](#31-khi-nào-có-xung-đột)
2. [Nhận biết xung đột](#32-nhận-biết-xung-đột)
3. [Dấu xung đột trong file](#33-dấu-xung-đột-trong-file)
4. [Giải quyết xung đột](#34-giải-quyết-xung-đột)
5. [Hủy merge](#35-hủy-merge)
6. [Công cụ hỗ trợ](#36-công-cụ-hỗ-trợ)
7. [Câu hỏi ôn tập](#37-câu-hỏi-ôn-tập)

---

## 3.1 Khi nào có xung đột

Hai nhánh sửa **cùng một chỗ** trong cùng một file theo hai cách khác nhau. Git không biết chọn bản nào nên dừng lại hỏi bạn.

Không xung đột khi hai nhánh sửa hai file khác nhau, hoặc hai đoạn cách xa nhau trong cùng file.

Xung đột là chuyện bình thường khi làm nhóm, không phải lỗi.

---

## 3.2 Nhận biết xung đột

`main` đổi `App.java` thành `v1 main`, `feature/cart` đổi thành `v1 cart`. Kết quả thật:

```text
$ git merge feature/cart
Auto-merging App.java
CONFLICT (content): Merge conflict in App.java
Automatic merge failed; fix conflicts and then commit the result.
```

```text
$ git status
On branch main
You have unmerged paths.
  (fix conflicts and run "git commit")
  (use "git merge --abort" to abort the merge)

Unmerged paths:
  (use "git add <file>..." to mark resolution)
	both modified:   App.java
```

---

## 3.3 Dấu xung đột trong file

Kết quả thật của `cat App.java`:

```text
<<<<<<< HEAD
v1 main
=======
v1 cart
>>>>>>> feature/cart
```

| Dấu | Nghĩa |
|---|---|
| `<<<<<<< HEAD` | Bắt đầu phần của nhánh hiện tại |
| `=======` | Ranh giới |
| `>>>>>>> feature/cart` | Kết thúc phần của nhánh được merge |

Code Java có dấu này không biên dịch được, nên không bao giờ commit file còn dấu xung đột.

---

## 3.4 Giải quyết xung đột

1. Mở file, quyết định giữ bản nào, gộp cả hai, hay viết lại.
2. Xóa hết ba loại dấu.
3. `git add App.java` để đánh dấu đã giải quyết.
4. `git commit` để hoàn tất merge.

Kết quả thật sau khi sửa file thành `v1 main + cart` và `git add`:

```text
On branch main
All conflicts fixed but you are still merging.
  (use "git commit" to conclude merge)

Changes to be committed:
	modified:   App.java
```

```text
$ git commit --no-edit
[main 60195ca] Merge branch 'feature/cart'
```

Sau khi giải quyết, **biên dịch và chạy test** trước khi commit. Hết dấu xung đột chưa chắc code đã đúng.

---

## 3.5 Hủy merge

Chưa sẵn sàng giải quyết, quay về trạng thái trước khi merge:

```text
$ git merge --abort
$ git status -s
                      (sạch, như chưa merge)
```

---

## 3.6 Công cụ hỗ trợ

**Hiện cả bản gốc**. Kiểu mặc định chỉ hiện hai bên. Kiểu `zdiff3` hiện thêm bản ở commit chung, giúp hiểu mỗi bên đã đổi gì. Kết quả thật:

```text
<<<<<<< HEAD
B-x1
||||||| d0da954
A
=======
B-x2
>>>>>>> x2
```

Bản gốc là `A`, nhánh hiện tại đổi thành `B-x1`, nhánh kia đổi thành `B-x2`. Bật cho mọi repository: `git config --global merge.conflictStyle zdiff3`.

**Chọn hẳn một bên**:

| Lệnh | Giữ |
|---|---|
| `git checkout --ours file` | Bản của nhánh hiện tại |
| `git checkout --theirs file` | Bản của nhánh được merge |

Kết quả thật của `git checkout --theirs C.txt`:

```text
Updated 1 path from the index
B-x2
```

Vẫn phải `git add` và `git commit` sau đó.

**IDE**: IntelliJ IDEA và VS Code có màn hình giải quyết xung đột ba cột, bấm chọn từng đoạn. Dùng được, nhưng vẫn cần hiểu dấu xung đột để xử lý khi chỉ có terminal.

**Giảm xung đột**: merge `main` vào nhánh của mình thường xuyên, nhánh sống ngắn, commit nhỏ, không định dạng lại cả file khi chỉ sửa một dòng.

---

## 3.7 Câu hỏi ôn tập

1. Khi nào có xung đột? Khi nào không?
2. Nhận biết xung đột qua `git merge` và `git status` thế nào?
3. Giải thích ba dấu `<<<<<<<`, `=======`, `>>>>>>>`.
4. Bốn bước giải quyết xung đột.
5. Hủy merge đang xung đột thế nào?
6. `zdiff3` hiện thêm gì? Vì sao hữu ích?
7. `--ours` và `--theirs` giữ bản nào?
8. Kể ba cách giảm xung đột.
