# 4. Repository đầu tiên

## Mục lục

1. [Tạo repository](#41-tạo-repository)
2. [Commit đầu tiên](#42-commit-đầu-tiên)
3. [Xem lịch sử](#43-xem-lịch-sử)
4. [Clone một repository](#44-clone-một-repository)
5. [Bên trong thư mục .git](#45-bên-trong-thư-mục-git)
6. [Câu hỏi ôn tập](#46-câu-hỏi-ôn-tập)

---

## 4.1 Tạo repository

```text
$ git init shop
Initialized empty Git repository in C:/.../gl/t02/shop/.git/
```

- `git init` không có tên thư mục thì biến thư mục hiện tại thành repository.
- Toàn bộ dữ liệu Git nằm trong thư mục ẩn `.git`. Xóa `.git` là mất hết lịch sử, file trong working tree vẫn còn.
- Không tạo repository lồng trong repository khác.

---

## 4.2 Commit đầu tiên

```text
git add README.md
git commit -m "Add README"
```

Kết quả thật:

```text
[master (root-commit) ed53c9c] Add README
 1 file changed, 1 insertion(+)
 create mode 100644 README.md
```

| Phần | Nghĩa |
|---|---|
| `master` | Nhánh hiện tại, repository này tạo trước khi đặt `init.defaultBranch` |
| `root-commit` | Commit đầu tiên, không có commit cha |
| `ed53c9c` | Mã commit rút gọn |
| `1 insertion(+)` | Số dòng thêm |
| `create mode 100644` | File mới, quyền file thường |

Viết message ở thể mệnh lệnh, ngắn gọn, nói commit **làm gì**: `Add README`, `Fix total price rounding`. Phần 06 nói kỹ về quy ước commit.

---

## 4.3 Xem lịch sử

Kết quả thật của `git log`:

```text
commit 9953c44733833f8329ffacce384ff80696eca2cc
Author: An Nguyen <an@example.com>
Date:   Sat Dec 19 01:55:21 2026 +0700

    Add notes

commit a06a5adaba60b4e5dc012dd5686f439d7ac47798
Author: An Nguyen <an@example.com>
Date:   Sat Dec 19 01:55:16 2026 +0700

    Add App
```

Gọn hơn với `git log --oneline`:

```text
9953c44 Add notes
a06a5ad Add App
```

Commit mới nhất ở trên cùng. Lịch sử dài thì `git log` mở trình xem trang, nhấn `q` để thoát.

---

## 4.4 Clone một repository

```text
$ git clone shop shop-copy
Cloning into 'shop-copy'...
done.
```

Trong `shop-copy`, kết quả thật:

```text
$ git log --oneline
9953c44 Add notes
a06a5ad Add App
$ git remote -v
origin	C:/.../gl/t02/shop (fetch)
origin	C:/.../gl/t02/shop (push)
```

- Bản clone có **toàn bộ lịch sử**, cùng mã commit với bản gốc.
- Git tự đặt tên `origin` cho nơi đã clone.
- Với GitHub: `git clone https://github.com/<tai-khoan>/<repo>.git`.

---

## 4.5 Bên trong thư mục .git

Kết quả thật của `ls -a .git`:

```text
COMMIT_EDITMSG HEAD config description hooks index info logs objects refs
```

| Mục | Chứa |
|---|---|
| `HEAD` | Nhánh hiện tại, ví dụ `ref: refs/heads/main` |
| `config` | Cấu hình cấp local |
| `index` | Staging area |
| `objects` | Nội dung file, thư mục, commit |
| `refs/heads` | Mỗi nhánh một file chứa mã commit |
| `hooks` | Script chạy tự động, ví dụ trước khi commit |
| `logs` | Lịch sử di chuyển của nhánh, dùng cho `reflog` |

Không sửa tay các file này. Phần 07 xem kỹ bên trong `objects` và `refs`.

---

## 4.6 Câu hỏi ôn tập

1. `git init` và `git init shop` khác nhau thế nào?
2. Xóa thư mục `.git` thì mất gì, còn gì?
3. Đọc từng phần của dòng `[master (root-commit) ed53c9c] Add README`.
4. Viết message commit thế nào cho tốt?
5. `git log` và `git log --oneline` hiển thị gì? Thoát trình xem trang thế nào?
6. Bản clone có những gì? `origin` là gì?
7. File `HEAD` và thư mục `refs/heads` chứa gì?
