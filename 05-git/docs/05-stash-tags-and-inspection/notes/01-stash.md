# 1. stash

## Mục lục

1. [Khi nào cần stash](#11-khi-nào-cần-stash)
2. [Cất và lấy lại](#12-cất-và-lấy-lại)
3. [File chưa theo dõi](#13-file-chưa-theo-dõi)
4. [Xem và quản lý danh sách stash](#14-xem-và-quản-lý-danh-sách-stash)
5. [pop bị xung đột](#15-pop-bị-xung-đột)
6. [Câu hỏi ôn tập](#16-câu-hỏi-ôn-tập)

---

## 1.1 Khi nào cần stash

Đang sửa dở `Cart.java` thì phải sang nhánh khác sửa lỗi gấp. Nhánh kia cũng sửa `Cart.java`, kết quả thật:

```text
$ git switch feature
error: Your local changes to the following files would be overwritten by checkout:
	Cart.java
Please commit your changes or stash them before you switch branches.
Aborting
```

Chưa muốn commit vì code chưa xong. `git stash` **cất tạm** thay đổi vào một ngăn riêng, trả working tree về sạch.

---

## 1.2 Cất và lấy lại

Kết quả thật:

```text
$ git stash
Saved working directory and index state WIP on main: 21b9713 Cart wip done
$ git switch feature
```

Xong việc bên kia, quay về và lấy lại:

| Lệnh | Tác dụng |
|---|---|
| `git stash pop` | Áp dụng lại và **xóa** khỏi danh sách |
| `git stash apply` | Áp dụng lại nhưng **giữ** trong danh sách |

Kết quả thật sau `apply`, mục vẫn còn:

```text
$ git stash list
stash@{0}: WIP on main: 21b9713 Cart wip done
```

`apply` hữu ích khi muốn áp dụng cùng thay đổi lên nhiều nhánh.

---

## 1.3 File chưa theo dõi

Mặc định stash **không** cất file mới chưa `add`. Kết quả thật:

```text
$ git status -s
 M Cart.java
?? New.java
$ git stash
Saved working directory and index state WIP on main: ed0cc70 Add cart
$ git status -s
?? New.java
```

`New.java` vẫn nằm lại. Cất cả file mới bằng `-u`, kèm tên dễ nhớ bằng `-m`:

```text
$ git stash -u -m "cart wip"
Saved working directory and index state On main: cart wip
```

| Cờ | Cất thêm |
|---|---|
| Không cờ | Chỉ file đã theo dõi |
| `-u` | File chưa theo dõi |
| `-a` | Cả file bị `.gitignore` bỏ qua |

Thử thật với `app.log` bị `.gitignore` bỏ qua: sau `stash -u` file vẫn còn, sau `stash -a` file biến mất, `pop` thì trở lại.

---

## 1.4 Xem và quản lý danh sách stash

```text
$ git stash list
stash@{0}: On main: cart wip
stash@{1}: WIP on main: ed0cc70 Add cart
```

Mục mới nhất là `stash@{0}`.

| Lệnh | Tác dụng |
|---|---|
| `git stash show stash@{1}` | Tóm tắt file thay đổi |
| `git stash show -p stash@{1}` | Xem diff đầy đủ |
| `git stash show --include-untracked` | Thấy cả file chưa theo dõi |
| `git stash pop stash@{1}` | Lấy một mục cụ thể |
| `git stash drop` | Xóa mục mới nhất |
| `git stash clear` | Xóa hết |
| `git stash branch ten` | Tạo nhánh mới từ commit lúc stash, áp dụng và xóa mục |

Kết quả thật của `show -p`:

```text
@@ -1 +1,2 @@
 class Cart {}
+// half done
```

Mục stash `0` chỉ có `New.java` chưa theo dõi, nên `git stash show stash@{0}` không in gì. Phải dùng `--include-untracked`:

```text
$ git stash show --include-untracked
 N2.java | 1 +
 1 file changed, 1 insertion(+)
```

---

## 1.5 pop bị xung đột

Áp stash cất trên `main` vào nhánh `feature`, nơi cùng dòng đã bị sửa khác đi. Kết quả thật:

```text
$ git stash pop
Auto-merging Cart.java
CONFLICT (content): Merge conflict in Cart.java
...
The stash entry is kept in case you need it again.
```

- Xử lý xung đột như merge, rồi `git add`.
- Mục stash **không bị xóa** khi có xung đột. Xong thì tự `git stash drop`.

Lời khuyên:

- Stash là chỗ cất **tạm**. Để lâu sẽ quên nó chứa gì, nên đặt tên bằng `-m`.
- Việc dở dang lâu hơn một buổi thì commit lên một nhánh riêng, sau đó dọn bằng `rebase -i`, an toàn hơn.

---

## 1.6 Câu hỏi ôn tập

1. Khi nào cần stash? Lỗi nào gợi ý dùng stash?
2. `pop` và `apply` khác nhau thế nào?
3. Stash mặc định có cất file chưa theo dõi không? Dùng cờ gì?
4. `stash@{0}` là mục mới nhất hay cũ nhất?
5. Xem diff của một mục stash thế nào?
6. `pop` bị xung đột thì mục stash có bị xóa không?
7. `git stash branch` làm gì?
