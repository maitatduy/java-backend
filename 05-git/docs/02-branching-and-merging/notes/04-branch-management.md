# 4. Quản lý nhánh

## Mục lục

1. [Liệt kê nhánh](#41-liệt-kê-nhánh)
2. [Nhánh đã merge và chưa merge](#42-nhánh-đã-merge-và-chưa-merge)
3. [Xóa nhánh](#43-xóa-nhánh)
4. [Đổi tên nhánh](#44-đổi-tên-nhánh)
5. [Đặt tên nhánh](#45-đặt-tên-nhánh)
6. [Câu hỏi ôn tập](#46-câu-hỏi-ôn-tập)

---

## 4.1 Liệt kê nhánh

| Lệnh | Hiển thị |
|---|---|
| `git branch` | Nhánh cục bộ |
| `git branch -v` | Kèm commit cuối của mỗi nhánh |
| `git branch -a` | Cả nhánh trên máy chủ, phần 03 |
| `git branch --show-current` | Chỉ tên nhánh hiện tại |

---

## 4.2 Nhánh đã merge và chưa merge

Kết quả thật:

```text
$ git branch --merged
  feature/cart
  feature/login
  feature/report
  fix/typo
* main

$ git branch --no-merged
  feature/search
```

- `--merged`: mọi commit của nhánh đã có trong nhánh hiện tại, xóa an toàn.
- `--no-merged`: nhánh còn commit chưa được merge.

---

## 4.3 Xóa nhánh

Nhánh đã merge, kết quả thật:

```text
$ git branch -d feature/login
Deleted branch feature/login (was 9b4745e).
```

Nhánh chưa merge, Git chặn lại:

```text
$ git branch -d feature/search
error: the branch 'feature/search' is not fully merged
hint: If you are sure you want to delete it, run 'git branch -D feature/search'
```

Chắc chắn bỏ thì dùng `-D`:

```text
$ git branch -D feature/search
Deleted branch feature/search (was 455297f).
```

- Xóa nhánh chỉ xóa **con trỏ**. Các commit đã merge vẫn nằm trong `main`.
- Lỡ `-D` nhầm: dòng kết quả có mã `455297f`, chạy `git branch feature/search 455297f` để tạo lại.
- Không xóa được nhánh đang đứng. Kết quả thật của `git branch -d main` khi đang ở `main`: `error: cannot delete branch 'main' used by worktree at '...'`. Chuyển sang nhánh khác trước.

---

## 4.4 Đổi tên nhánh

Kết quả thật của `git branch -m feature/report feature/reports` rồi `git branch`:

```text
  feature/cart
  feature/reports
  fix/typo
* main
```

Đổi tên nhánh hiện tại: `git branch -m ten-moi`. Ví dụ đổi `master` thành `main`: `git branch -m main`.

---

## 4.5 Đặt tên nhánh

| Tiền tố | Dùng cho | Ví dụ |
|---|---|---|
| `feature/` | Tính năng mới | `feature/login` |
| `fix/`, `bugfix/` | Sửa lỗi | `fix/order-total-rounding` |
| `hotfix/` | Sửa khẩn trên production | `hotfix/payment-timeout` |
| `chore/` | Việc lặt vặt, cập nhật thư viện | `chore/upgrade-junit` |
| `docs/` | Tài liệu | `docs/git-notes` |

- Chữ thường, nối bằng dấu gạch ngang, không dấu cách, không dấu tiếng Việt.
- Có thể kèm mã ticket: `feature/SHOP-123-login`.
- Nhánh **sống ngắn**: vài ngày, merge xong thì xóa. Nhánh càng lâu càng nhiều xung đột.

---

## 4.6 Câu hỏi ôn tập

1. Xem commit cuối của mọi nhánh thế nào?
2. `--merged` và `--no-merged` liệt kê những gì?
3. `-d` và `-D` khác nhau thế nào?
4. Xóa nhánh có xóa commit không?
5. Lỡ xóa nhầm nhánh chưa merge, khôi phục thế nào?
6. Đổi tên nhánh hiện tại thế nào?
7. Kể bốn tiền tố tên nhánh và quy tắc đặt tên.
