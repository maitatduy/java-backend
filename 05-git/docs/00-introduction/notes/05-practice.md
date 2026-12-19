# 5. Thực hành

## Mục lục

1. [Cấu trúc thư mục gợi ý](#51-cấu-trúc-thư-mục-gợi-ý)
2. [Nội dung từng phần](#52-nội-dung-từng-phần)
3. [Lỗi thường gặp](#53-lỗi-thường-gặp)
4. [Thử nhanh với dòng lệnh](#54-thử-nhanh-với-dòng-lệnh)
5. [Bài tập](#55-bài-tập)
6. [Tự kiểm tra](#56-tự-kiểm-tra)

---

## 5.1 Cấu trúc thư mục gợi ý

Mỗi bài thực hành Git là một repository riêng. Đặt chúng **bên ngoài** repository chứa tài liệu này để không tạo repository lồng nhau.

```text
git-practice/
└── 00-introduction/
    ├── theory/
    │   ├── shop/                   repository theo dõi App.java qua các trạng thái
    │   └── shop-copy/              bản clone của shop
    └── exercises/
        ├── ex01-install-check/
        ├── ex02-identity/
        ├── ex03-local-config/
        ├── ex04-first-commit/
        ├── ex05-status-journey/
        ├── ex06-short-status/
        ├── ex07-two-commits/
        ├── ex08-clone/
        ├── ex09-explore-dot-git/
        └── ex10-find-bug/
```

---

## 5.2 Nội dung từng phần

| Phần | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `theory/shop` | Ghi chú 3, 4 | Đủ bốn trạng thái file, `status -s` có `MM` và `??` |
| `theory/shop-copy` | Ghi chú 4 | Cùng mã commit với `shop`, `origin` trỏ về `shop` |

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `Author identity unknown` | Chưa cấu hình tên, email | `git config --global user.name`, `user.email` |
| `fatal: not a git repository` | Đứng ngoài repository | `cd` vào đúng thư mục, hoặc `git init` |
| Commit thiếu file vừa sửa | Sửa sau khi `add` | `git status`, `add` lại rồi commit |
| `commit -a` không thêm file mới | File untracked | `git add` file mới trước |
| `nothing added to commit but untracked files present` | Chưa `add` gì | `git add` |
| Nhánh tên `master` thay vì `main` | Chưa đặt `init.defaultBranch` | Cấu hình, hoặc `git branch -m main` |
| Mọi thư mục con đều hiện trong `git status` của thư mục cha | `git init` nhầm ở thư mục home | Xóa thư mục `.git` tạo nhầm |
| Kẹt trong màn hình `git log` | Trình xem trang | Nhấn `q` |
| Mở trình soạn thảo lạ khi commit | Quên `-m` | Đặt `core.editor`, hoặc dùng `-m` |

---

## 5.4 Thử nhanh với dòng lệnh

```text
git --version
git config --list --show-origin
git init demo && cd demo
git status -s
git log --oneline
```

---

## 5.5 Bài tập

1. **Kiểm tra cài đặt**: in phiên bản Git, đường dẫn của file cấu hình global.

2. **Danh tính**: cấu hình tên, email global. Kiểm tra bằng `git config --list --show-origin`.

3. **Cấu hình local**: trong một repository, đặt email khác email global. Commit, rồi xem `git log` để thấy email nào được dùng.

4. **Commit đầu tiên**: tạo repository `todo`, commit `README.md`. Giải thích từng phần dòng kết quả của `git commit`.

5. **Hành trình của file**: cho `Task.java` đi qua untracked, staged, unmodified, modified. Chụp lại `git status` ở mỗi bước.

6. **Status rút gọn**: tạo tình huống để `git status -s` hiện đủ `A `, ` M`, `MM`, `??`.

7. **Hai commit từ năm file**: sửa năm file cho hai việc khác nhau, dùng staging area để tạo hai commit riêng.

8. **Clone**: clone repository `todo` sang `todo-copy`. So sánh `git log --oneline` của hai bên.

9. **Khám phá `.git`**: đọc `HEAD`, `refs/heads/main`, `config`. Commit thêm một lần, xem file nào thay đổi.

10. **Tìm bug**: một bạn gõ chuỗi lệnh sau và than "commit không có file Order.java". Tìm năm vấn đề:

```text
cd ~
git init
mkdir shop && cd shop
echo "class Order {}" > Order.java
git commit -a -m "them order"
git config user.name "Binh"
git commit -m "them order"
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Vì sao cần quản lý phiên bản, tập trung và phân tán, Git và GitHub.
- Cấu hình danh tính, ba cấp cấu hình, `init.defaultBranch`.
- Ba vùng làm việc, bốn trạng thái file, đọc `git status` và `git status -s`.
- `init`, `add`, `commit`, `log`, `clone`, các mục chính trong `.git`.
