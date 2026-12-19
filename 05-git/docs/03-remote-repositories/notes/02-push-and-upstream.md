# 2. Push và upstream

## Mục lục

1. [Push lần đầu](#21-push-lần-đầu)
2. [Upstream](#22-upstream)
3. [Đọc kết quả push](#23-đọc-kết-quả-push)
4. [Đẩy nhánh tính năng](#24-đẩy-nhánh-tính-năng)
5. [Xóa nhánh trên máy chủ](#25-xóa-nhánh-trên-máy-chủ)
6. [Câu hỏi ôn tập](#26-câu-hỏi-ôn-tập)

---

## 2.1 Push lần đầu

Đã có remote nhưng `git push` không đối số, kết quả thật:

```text
fatal: The current branch main has no upstream branch.
To push the current branch and set the remote as upstream, use

    git push --set-upstream origin main

To have this happen automatically for branches without a tracking
upstream, see 'push.autoSetupRemote' in 'git help config'.
```

Push lần đầu kèm `-u`, viết tắt của `--set-upstream`:

```text
$ git push -u origin main
To ../server.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
```

Từ đó chỉ cần `git push` và `git pull`.

---

## 2.2 Upstream

Upstream là nhánh trên máy chủ mà nhánh cục bộ **liên kết** để push và pull mặc định. Kết quả thật:

```text
$ git branch -vv
* main fa02b4d [origin/main] Init
```

Phần trong ngoặc vuông là upstream, kèm tình trạng:

| Hiển thị | Nghĩa |
|---|---|
| `[origin/main]` | Bằng nhau |
| `[origin/main: ahead 1]` | Có 1 commit chưa push |
| `[origin/main: behind 2]` | Máy chủ có 2 commit bạn chưa có |
| `[origin/feature/search: gone]` | Nhánh trên máy chủ đã bị xóa |

Tình trạng này dựa trên lần `fetch` gần nhất, không hỏi máy chủ.

Để mọi nhánh mới tự đặt upstream khi push lần đầu:

```text
git config --global push.autoSetupRemote true
```

---

## 2.3 Đọc kết quả push

```text
To ../server.git
   fa02b4d..ed2372e  main -> main
```

| Phần | Nghĩa |
|---|---|
| `fa02b4d..ed2372e` | Nhánh trên máy chủ tiến từ commit cũ tới commit mới |
| `main -> main` | Nhánh cục bộ đẩy lên nhánh cùng tên |
| `* [new branch]` | Tạo nhánh mới trên máy chủ |
| `+ a..b (forced update)` | Push ép, ghi chú 4 |
| `! [rejected]` | Bị từ chối, ghi chú 4 |

---

## 2.4 Đẩy nhánh tính năng

Bình đẩy nhánh mới, kết quả thật:

```text
$ git push -u origin feature/search
To .../server.git
 * [new branch]      feature/search -> feature/search
branch 'feature/search' set up to track 'origin/feature/search'.
```

An `fetch` để thấy nhánh mới:

```text
$ git fetch
From ../server
   e540a35..4ca6ab1  main           -> origin/main
 * [new branch]      feature/search -> origin/feature/search
```

Trên GitHub, đẩy nhánh tính năng là bước đầu tiên để mở pull request, ở phần 06.

---

## 2.5 Xóa nhánh trên máy chủ

Merge xong thì xóa nhánh trên máy chủ. Kết quả thật:

```text
$ git push origin --delete feature/search
To .../server.git
 - [deleted]         feature/search
```

Trên máy An, `origin/feature/search` vẫn còn cho tới khi dọn:

```text
$ git fetch --prune
From ../server
 - [deleted]         (none)     -> origin/feature/search
$ git branch -vv
* feature/search be784d7 [origin/feature/search: gone] search
  main           e540a35 [origin/main: behind 2] X
```

- `--prune` xóa các `origin/...` không còn trên máy chủ.
- Nhánh **cục bộ** `feature/search` không bị xóa, chỉ hiện `gone`. Xóa bằng `git branch -d`.
- Bật tự dọn mỗi lần fetch: `git config --global fetch.prune true`.

---

## 2.6 Câu hỏi ôn tập

1. Vì sao `git push` lần đầu báo `has no upstream branch`? Sửa thế nào?
2. Upstream là gì? Xem upstream của các nhánh thế nào?
3. Giải thích `ahead 1`, `behind 2`, `gone`.
4. Đọc dòng `fa02b4d..ed2372e  main -> main`.
5. Đẩy nhánh `feature/search` lên máy chủ lần đầu thế nào?
6. Xóa nhánh trên máy chủ bằng lệnh nào?
7. `fetch --prune` xóa gì và không xóa gì?
