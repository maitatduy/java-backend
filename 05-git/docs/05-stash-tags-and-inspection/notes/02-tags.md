# 2. tag

## Mục lục

1. [Tag là gì](#21-tag-là-gì)
2. [Lightweight và annotated](#22-lightweight-và-annotated)
3. [Liệt kê và xem tag](#23-liệt-kê-và-xem-tag)
4. [Push tag](#24-push-tag)
5. [Checkout một phiên bản và describe](#25-checkout-một-phiên-bản-và-describe)
6. [Đặt tên phiên bản](#26-đặt-tên-phiên-bản)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 Tag là gì

Tag là một tên **cố định** gắn vào một commit, thường đánh dấu bản phát hành như `v1.0.0`.

| | Nhánh | Tag |
|---|---|---|
| Di chuyển khi commit | Có | Không |
| Dùng để | Phát triển tiếp | Đánh dấu một thời điểm |

---

## 2.2 Lightweight và annotated

```text
git tag v1.0-light HEAD~2
git tag -a v1.0.0 HEAD~1 -m "First stable release"
```

Kiểm tra loại đối tượng, kết quả thật:

```text
$ git cat-file -t v1.0-light
commit
$ git cat-file -t v1.0.0
tag
```

| Loại | Bản chất | Lưu thêm |
|---|---|---|
| Lightweight | Chỉ là tên trỏ thẳng vào commit | Không |
| Annotated, `-a` | Một đối tượng tag riêng | Người tạo, ngày, message, có thể ký |

Bản phát hành nên dùng annotated. Lightweight hợp với đánh dấu tạm trên máy.

Tạo trùng tên, kết quả thật:

```text
$ git tag v1.0.0
fatal: tag 'v1.0.0' already exists
```

---

## 2.3 Liệt kê và xem tag

```text
$ git tag -l "v1.*"
v1.0-light
v1.0.0
$ git log --oneline --decorate
58e7357 (HEAD -> main, origin/main) Release work 3
bb3f439 (tag: v1.0.0) Release work 2
89d9a9e Release work 1
```

Xem tag annotated, kết quả thật:

```text
$ git show v1.0.0 --no-patch
tag v1.0.0
Tagger: An Nguyen <an@example.com>
Date:   Sat Dec 19 02:16:45 2026 +0700

First stable release

commit bb3f43904ae6af746c43927565410e5503e7bd48
Author: An Nguyen <an@example.com>
...
    Release work 2
```

Với tag lightweight, `git show` in thẳng commit, không có phần `Tagger`.

---

## 2.4 Push tag

`git push` thường **không** đẩy tag. Kết quả thật sau khi tạo `v1.1.0`:

```text
$ git push
Everything up-to-date
```

Máy chủ vẫn chưa có `v1.1.0`. Các cách đẩy tag:

| Lệnh | Đẩy |
|---|---|
| `git push origin v1.0.0` | Một tag |
| `git push origin --tags` | Mọi tag, kể cả lightweight |
| `git push --follow-tags` | Commit, kèm tag annotated trỏ vào commit được đẩy |

Kết quả thật:

```text
$ git push origin v1.0.0
To ../server.git
 * [new tag]         v1.0.0 -> v1.0.0
$ git push --follow-tags
To ../server.git
 * [new tag]         v1.1.0 -> v1.1.0
```

Bật mặc định: `git config --global push.followTags true`.

Xóa tag, kết quả thật:

```text
$ git tag -d v1.0-light
Deleted tag 'v1.0-light' (was 89d9a9e)
$ git push origin --delete v1.0-light
To ../server.git
 - [deleted]         v1.0-light
```

Đừng xóa rồi tạo lại tag đã công bố với commit khác: ai đã fetch sẽ giữ tag cũ, hai bên thấy hai phiên bản khác nhau cùng tên.

---

## 2.5 Checkout một phiên bản và describe

Xem lại code của bản `v1.0.0`, kết quả thật:

```text
$ git checkout v1.0.0
Note: switching to 'v1.0.0'.

You are in 'detached HEAD' state. ...
HEAD is now at bb3f439 Release work 2
```

Muốn sửa lỗi trên bản cũ thì tạo nhánh: `git switch -c hotfix/1.0.1 v1.0.0`.

`git describe` cho biết commit hiện tại cách tag gần nhất bao xa, kết quả thật:

```text
$ git describe
v1.0.0-1-g58e7357
```

Đọc: tag `v1.0.0`, thêm `1` commit, commit hiện tại `58e7357`, chữ `g` nghĩa là git. Hay dùng làm số phiên bản khi build.

---

## 2.6 Đặt tên phiên bản

Semantic Versioning, dạng `MAJOR.MINOR.PATCH`:

| Tăng | Khi |
|---|---|
| `MAJOR`, ví dụ `2.0.0` | Thay đổi không tương thích ngược |
| `MINOR`, ví dụ `1.1.0` | Thêm tính năng, vẫn tương thích |
| `PATCH`, ví dụ `1.0.1` | Sửa lỗi |

Tiền tố `v` như `v1.0.0` là quy ước phổ biến. GitHub Releases dựa trên tag.

---

## 2.7 Câu hỏi ôn tập

1. Tag khác nhánh thế nào?
2. Lightweight và annotated khác nhau thế nào? Kiểm tra bằng lệnh gì?
3. `git push` có đẩy tag không? Kể ba cách đẩy tag.
4. `--tags` và `--follow-tags` khác nhau thế nào?
5. Vì sao không nên xóa rồi tạo lại tag đã công bố?
6. Checkout một tag thì ở trạng thái gì? Sửa lỗi trên bản cũ thế nào?
7. Đọc `v1.0.0-1-g58e7357`.
8. Khi nào tăng MAJOR, MINOR, PATCH?
