# 2. Cài đặt và cấu hình

## Mục lục

1. [Cài đặt Git](#21-cài-đặt-git)
2. [Commit khi chưa có danh tính](#22-commit-khi-chưa-có-danh-tính)
3. [Cấu hình danh tính](#23-cấu-hình-danh-tính)
4. [Ba cấp cấu hình](#24-ba-cấp-cấu-hình)
5. [Nhánh mặc định](#25-nhánh-mặc-định)
6. [Tra cứu trợ giúp](#26-tra-cứu-trợ-giúp)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 Cài đặt Git

| Hệ điều hành | Cách cài |
|---|---|
| Windows | Bộ cài từ `git-scm.com`, kèm Git Bash |
| macOS | `xcode-select --install` hoặc `brew install git` |
| Ubuntu, Debian | `sudo apt install git` |

Kiểm tra, kết quả thật trên máy viết tài liệu:

```text
$ git --version
git version 2.56.0.windows.2
```

---

## 2.2 Commit khi chưa có danh tính

Mỗi commit ghi tên và email tác giả. Chưa cấu hình mà commit, kết quả thật:

```text
Author identity unknown

*** Please tell me who you are.

Run

  git config --global user.email "you@example.com"
  git config --global user.name "Your Name"

to set your account's default identity.
Omit --global to set the identity only in this repository.

fatal: unable to auto-detect email address (got 'ten-may@TEN-MAY-TINH.(none)')
```

Phần trong dấu nháy đơn ở dòng cuối là tên người dùng và tên máy, đã được thay bằng chữ giữ chỗ.

---

## 2.3 Cấu hình danh tính

```text
git config --global user.name "An Nguyen"
git config --global user.email "an@example.com"
```

Kiểm tra, kết quả thật:

```text
$ git config --list --show-origin
file:C:/Users/.../.gitconfig    user.name=An Nguyen
file:C:/Users/.../.gitconfig    user.email=an@example.com
```

- Email nên trùng email tài khoản GitHub để commit được gắn với tài khoản.
- Không muốn lộ email thật, GitHub cung cấp email dạng `...@users.noreply.github.com`.

---

## 2.4 Ba cấp cấu hình

| Cấp | Cờ | File | Áp dụng cho |
|---|---|---|---|
| System | `--system` | Trong thư mục cài Git | Mọi người dùng trên máy |
| Global | `--global` | `~/.gitconfig` | Mọi repository của bạn |
| Local | `--local` hoặc không ghi | `.git/config` trong repository | Chỉ repository đó |

Cấp hẹp hơn ghi đè cấp rộng hơn: local thắng global, global thắng system. Ví dụ dùng email công ty cho repository công việc:

```text
cd du-an-cong-ty
git config user.email "an@congty.vn"
```

Đọc một giá trị: `git config user.name`. Giá trị chưa đặt thì lệnh không in gì và trả mã thoát 1.

---

## 2.5 Nhánh mặc định

Git 2.56 vẫn đặt tên nhánh đầu tiên là `master` và in gợi ý. Kết quả thật của `git init` khi chưa cấu hình:

```text
hint: Using 'master' as the name for the initial branch. This default branch name
hint: will change to "main" in Git 3.0. To configure the initial branch name
hint: to use in all of your new repositories, which will suppress this warning,
hint: call:
hint:
hint: 	git config --global init.defaultBranch <name>
```

GitHub và phần lớn dự án mới dùng `main`:

```text
git config --global init.defaultBranch main
```

Kết quả thật sau khi cấu hình: `git init` không còn gợi ý, `git status` in `On branch main`.

---

## 2.6 Tra cứu trợ giúp

| Lệnh | Hiển thị |
|---|---|
| `git help commit` | Tài liệu đầy đủ của lệnh |
| `git commit -h` | Tóm tắt các tùy chọn ngay trong terminal |
| `git help -a` | Danh sách mọi lệnh |

Kết quả thật của `git commit -h`:

```text
usage: git commit [-a | --interactive | --patch] [-s] [-v] [-u[<mode>]] [--amend]
                  [--dry-run] [(-c | -C | --squash) <commit> | --fixup [(amend|reword):]<commit>]
                  [-F <file> | -m <msg>] [--reset-author] [--allow-empty]
```

---

## 2.7 Câu hỏi ôn tập

1. Kiểm tra phiên bản Git bằng lệnh nào?
2. Commit khi chưa cấu hình danh tính thì sao?
3. Cấu hình tên và email cho mọi repository thế nào?
4. Kể ba cấp cấu hình và file tương ứng. Cấp nào thắng?
5. Dùng email khác cho một repository riêng thế nào?
6. Đổi nhánh mặc định thành `main` thế nào?
7. `git help commit` và `git commit -h` khác nhau thế nào?
