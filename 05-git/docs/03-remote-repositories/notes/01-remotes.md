# 1. Remote và nhánh theo dõi

## Mục lục

1. [Remote là gì](#11-remote-là-gì)
2. [Dựng máy chủ thử trên máy](#12-dựng-máy-chủ-thử-trên-máy)
3. [Thêm remote](#13-thêm-remote)
4. [Nhánh theo dõi remote](#14-nhánh-theo-dõi-remote)
5. [Xem chi tiết remote](#15-xem-chi-tiết-remote)
6. [Câu hỏi ôn tập](#16-câu-hỏi-ôn-tập)

---

## 1.1 Remote là gì

Remote là một bản repository **ở nơi khác**: GitHub, GitLab, máy chủ công ty, hay một thư mục khác trên máy. Mỗi remote có một tên ngắn và một URL.

| Dạng URL | Ví dụ |
|---|---|
| HTTPS | `https://github.com/an/shop.git` |
| SSH | `git@github.com:an/shop.git` |
| Đường dẫn | `../server.git` |

Tên quen thuộc nhất là `origin`, do `git clone` tự đặt. Fork dự án người khác thường có thêm `upstream` trỏ về bản gốc.

---

## 1.2 Dựng máy chủ thử trên máy

Không cần tài khoản GitHub để học. Một **bare repository** đóng vai máy chủ:

```text
$ git init --bare server.git
$ ls server.git
HEAD config description hooks info objects refs
```

Bare repository chỉ có phần `.git`, **không có working tree**. Máy chủ Git như GitHub lưu repository ở dạng này. Không ai sửa file trực tiếp trên đó, chỉ push và fetch.

Ghi chú này dùng ba thư mục:

```text
t07/
├── server.git/     máy chủ
├── an/             máy của An
└── binh/           máy của Bình, clone từ server.git
```

---

## 1.3 Thêm remote

An đã có repository cục bộ. Push khi chưa có remote, kết quả thật:

```text
$ git push
fatal: No configured push destination.
Either specify the URL from the command-line or configure a remote repository using

    git remote add <name> <url>
```

Thêm remote:

```text
$ git remote add origin ../server.git
$ git remote -v
origin	../server.git (fetch)
origin	../server.git (push)
```

| Lệnh | Tác dụng |
|---|---|
| `git remote -v` | Liệt kê remote và URL |
| `git remote add ten url` | Thêm |
| `git remote rename cu moi` | Đổi tên |
| `git remote set-url origin url` | Đổi URL, ví dụ từ HTTPS sang SSH |
| `git remote remove ten` | Xóa |

Trên GitHub, sau khi tạo repository trống, trang hướng dẫn chính là hai lệnh `git remote add origin ...` và `git push -u origin main`.

---

## 1.4 Nhánh theo dõi remote

Sau khi push hoặc fetch, Git tạo các nhánh dạng `origin/main` gọi là **remote-tracking branch**. Chúng là bản ghi nhớ "lần cuối nói chuyện với máy chủ, nhánh `main` ở đó trỏ vào đâu".

Kết quả thật trên máy An sau khi có nhánh `feature/search` trên máy chủ:

```text
$ git branch -a
* main
  remotes/origin/HEAD -> origin/main
  remotes/origin/feature/search
  remotes/origin/main
```

- `main` là nhánh của bạn. `origin/main` là ảnh chụp nhánh trên máy chủ.
- Không commit trực tiếp lên `origin/main`. Chỉ `fetch` mới cập nhật nó.
- `origin/main` **không tự cập nhật**: máy chủ đã có commit mới nhưng chưa `fetch` thì `origin/main` vẫn cũ.

Chuyển sang nhánh chỉ có trên máy chủ, Git tự tạo nhánh cục bộ theo dõi nó. Kết quả thật:

```text
$ git switch feature/search
Switched to a new branch 'feature/search'
branch 'feature/search' set up to track 'origin/feature/search'.
```

---

## 1.5 Xem chi tiết remote

Kết quả thật:

```text
$ git remote show origin
* remote origin
  Fetch URL: ../server.git
  Push  URL: ../server.git
  HEAD branch: main
  Remote branch:
    main tracked
  Local branch configured for 'git pull':
    main merges with remote main
  Local ref configured for 'git push':
    main pushes to main (local out of date)
```

`local out of date`: máy chủ có commit mà nhánh cục bộ chưa có. Lệnh này hỏi máy chủ thật nên chậm hơn `git branch -vv` ở ghi chú 2.

---

## 1.6 Câu hỏi ôn tập

1. Remote là gì? Kể ba dạng URL.
2. `origin` và `upstream` thường trỏ tới đâu?
3. Bare repository khác repository thường thế nào? Vì sao máy chủ dùng bare?
4. Thêm, đổi URL, xóa remote bằng lệnh nào?
5. `main` và `origin/main` khác nhau thế nào? Khi nào `origin/main` được cập nhật?
6. `git branch -a` hiện gì?
7. Chuyển sang nhánh chỉ có trên máy chủ thì Git làm gì?
