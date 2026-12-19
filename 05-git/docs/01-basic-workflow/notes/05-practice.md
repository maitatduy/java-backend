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

```text
git-practice/
├── 00-introduction/
└── 01-basic-workflow/
    ├── theory/
    │   ├── order-history/          bảy commit quanh Order.java, dùng để luyện diff và log
    │   └── ignore-lab/             target, logs, .env và .gitignore với mẫu phủ định
    └── exercises/
        ├── ex01-add-scope/
        ├── ex02-add-patch/
        ├── ex03-good-messages/
        ├── ex04-amend/
        ├── ex05-read-diff/
        ├── ex06-log-filters/
        ├── ex07-java-gitignore/
        ├── ex08-untrack-file/
        ├── ex09-restore-everything/
        └── ex10-find-bug/
```

---

## 5.2 Nội dung từng phần

| Phần | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `order-history` | Ghi chú 1, 2, 4 | `diff`, `diff --staged`, `show`, `log` lọc theo file, `restore --source` |
| `ignore-lab` | Ghi chú 3 | `status --ignored`, `check-ignore -v`, `rm --cached` |

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `git diff` rỗng nhưng vẫn có thay đổi để commit | Đã `add` | `git diff --staged` |
| Commit lẫn file rác, file `.class` | `git add .` không xem trước | `git status` trước khi add, thêm `.gitignore` |
| File vẫn được theo dõi dù có trong `.gitignore` | Đã commit trước khi ignore | `git rm --cached`, commit |
| Thư mục vẫn hiện dù có mẫu bỏ qua file bên trong | Có file trong đó không khớp mẫu | `git check-ignore -v` |
| Mất thay đổi sau `git restore` | Bỏ thay đổi chưa commit là vĩnh viễn | Xem `git diff` trước khi restore |
| Commit message `update`, `fix` | Thiếu thông tin | Tiêu đề mệnh lệnh, thân giải thích vì sao |
| `--grep` không tìm thấy | Phân biệt hoa thường, hoặc tìm trong code | `-i`, hoặc `git log -S` |
| Đã push rồi mới amend | Lịch sử lệch với máy chủ | Commit mới thay vì amend |

---

## 5.4 Thử nhanh với dòng lệnh

```text
git status -s
git diff --staged --stat
git log --oneline -- Order.java
git check-ignore -v target/App.class
git restore --staged Order.java
```

---

## 5.5 Bài tập

1. **Phạm vi add**: tạo tình huống để `git add .` trong thư mục con và `git add -A` cho kết quả khác nhau.

2. **add -p**: sửa một file ở ba chỗ, stage hai chỗ bằng `add -p`, commit, rồi commit chỗ còn lại riêng.

3. **Message tốt**: viết lại năm message sau cho tốt: `update`, `fix bug`, `wip`, `changes`, `add login and fix typo`.

4. **Amend**: commit quên một file, sửa bằng `--amend --no-edit`. Ghi lại mã commit trước và sau.

5. **Đọc diff**: tạo một diff có thêm, xóa và sửa dòng. Giải thích từng dòng `@@`.

6. **Lọc log**: tạo mười commit, dùng `log` để liệt kê commit sửa một file, commit có chữ `fix` không phân biệt hoa thường, và in định dạng `%h %an %s`.

7. **.gitignore cho Java**: tạo dự án Maven có `target/`, `.idea/`, `app.log`, `.env`. Viết `.gitignore` và kiểm chứng bằng `status --ignored`.

8. **Bỏ theo dõi**: commit `application-local.properties`, rồi chuyển nó sang trạng thái bị bỏ qua mà không xóa khỏi máy.

9. **Hoàn tác đủ kiểu**: thực hiện mỗi dòng trong bảng ghi chú 4 mục 4.5 một lần, ghi lại `git status -s` trước và sau.

10. **Tìm bug**: một bạn gõ chuỗi lệnh sau. Tìm năm vấn đề:

```text
git add .
git commit -m "update"
echo ".env" >> .gitignore
git commit -am "ignore env"
git push
git commit --amend -m "Ignore env file"
git restore App.java
```

Biết rằng: `.env` chứa mật khẩu cơ sở dữ liệu và đã có trong commit `update`, `App.java` đang có hai giờ code chưa commit.

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- `add` các kiểu, `add -p`, viết message tốt, commit nhỏ, `--amend` và khi nào không dùng.
- Đọc diff, `diff` và `diff --staged`, `show`, các tùy chọn lọc của `log`.
- Cú pháp `.gitignore`, `check-ignore -v`, file đã được theo dõi, `.gitignore` cho Java.
- `restore`, `restore --staged`, `--source`, `rm`, `rm --cached`, `mv`, lệnh nào làm mất dữ liệu.
