# 1. Stage và commit

## Mục lục

1. [Các cách git add](#11-các-cách-git-add)
2. [Chọn từng đoạn với add -p](#12-chọn-từng-đoạn-với-add--p)
3. [Viết message commit](#13-viết-message-commit)
4. [Commit nhỏ và đúng một việc](#14-commit-nhỏ-và-đúng-một-việc)
5. [Sửa commit vừa tạo](#15-sửa-commit-vừa-tạo)
6. [Câu hỏi ôn tập](#16-câu-hỏi-ôn-tập)

---

## 1.1 Các cách git add

| Lệnh | Đưa vào staging area |
|---|---|
| `git add Order.java` | Một file |
| `git add src/` | Mọi thay đổi trong thư mục |
| `git add .` | Mọi thay đổi trong thư mục hiện tại trở xuống |
| `git add -A` | Mọi thay đổi trong cả repository, kể cả file bị xóa |
| `git add -p` | Từng đoạn thay đổi, hỏi lần lượt |

Repository có `a/x.txt`, `b/y.txt`, `root.txt`. Sửa hai file đầu, xóa file cuối, rồi đứng trong thư mục `a` chạy `git add .`, kết quả thật:

```text
M  a/x.txt
 M b/y.txt
 D root.txt
```

Chỉ thay đổi trong `a` được stage. Chạy `git add -A`, kết quả thật:

```text
M  a/x.txt
M  b/y.txt
D  root.txt
```

Đứng ở gốc repository thì `git add .` và `git add -A` cho cùng kết quả.

Trước khi `git add .`, luôn chạy `git status` để không đưa nhầm file rác, file chứa mật khẩu.

---

## 1.2 Chọn từng đoạn với add -p

File `Notes.txt` có hai chỗ sửa: dòng 1 sửa lỗi, dòng 12 thêm lệnh in debug. Chỉ muốn commit phần sửa lỗi:

```text
$ git add -p
@@ -1,4 +1,4 @@
-line 1
+line 1 FIX BUG
 line 2
(1/2) Stage this hunk [y,n,q,a,d,k,K,j,J,g,/,e,p,P,?]? y
@@ -9,4 +9,4 @@ line 8
-line 12
+line 12 DEBUG PRINT
(2/2) Stage this hunk [y,n,q,a,d,K,J,g,/,e,p,P,?]? n
```

Kết quả thật sau đó:

```text
$ git status -s
MM Notes.txt
```

Đoạn sửa lỗi đã vào staging area, đoạn debug vẫn ở working tree.

| Phím | Nghĩa |
|---|---|
| `y` | Stage đoạn này |
| `n` | Bỏ qua đoạn này |
| `q` | Dừng |
| `s` | Tách đoạn thành các đoạn nhỏ hơn nếu được |
| `?` | Trợ giúp |

---

## 1.3 Viết message commit

```text
Fix rounding of order total

Total was truncated instead of rounded when discount
produced a fractional value. Use HALF_UP rounding.
```

| Quy tắc | Lý do |
|---|---|
| Dòng đầu ngắn, khoảng 50 ký tự | `log --oneline` và GitHub hiển thị dòng này |
| Thể mệnh lệnh: `Fix`, `Add`, `Remove` | Đọc như "commit này sẽ Fix ..." |
| Dòng trống rồi mới đến phần thân | Git tách tiêu đề và thân bằng dòng trống |
| Thân giải thích **vì sao** | Code đã cho biết **cái gì** |

Tránh `update`, `fix`, `wip`, `asdf`. Phần 06 giới thiệu quy ước Conventional Commits.

Commit có phần thân thì bỏ `-m` để Git mở trình soạn thảo, hoặc dùng nhiều `-m`: `git commit -m "Tiêu đề" -m "Phần thân"`.

---

## 1.4 Commit nhỏ và đúng một việc

| Commit lớn trộn nhiều việc | Commit nhỏ đúng một việc |
|---|---|
| Khó review | Review nhanh |
| Có lỗi phải hoàn tác cả khối | Hoàn tác đúng phần lỗi |
| Message chung chung | Message chính xác |
| Khó tìm commit gây lỗi | Tìm commit lỗi dễ |

Dấu hiệu nên tách: message có chữ "và", ví dụ "Add login and fix typo and update README".

---

## 1.5 Sửa commit vừa tạo

Quên thêm một file vào commit vừa tạo:

```text
$ git log --oneline -1
258dd21 Remove keep.log
$ git add Forgot.java
$ git commit --amend -m "Remove keep.log and add Forgot"
[main 47c1408] Remove keep.log and add Forgot
 Date: Sat Dec 19 01:58:59 2026 +0700
 2 files changed, 1 insertion(+), 1 deletion(-)
 create mode 100644 Forgot.java
 delete mode 100644 logs/keep.log
```

- `--amend` **thay** commit cuối bằng commit mới: mã đổi từ `258dd21` sang `47c1408`.
- Chỉ sửa message: `git commit --amend -m "Message mới"`.
- Giữ nguyên message: `git commit --amend --no-edit`.
- **Không amend** commit đã push lên nhánh người khác dùng chung, vì lịch sử của bạn sẽ khác lịch sử trên máy chủ. Phần 04 nói kỹ.

---

## 1.6 Câu hỏi ôn tập

1. `git add .` và `git add -A` khác nhau thế nào?
2. Khi nào dùng `git add -p`? Phím `y`, `n`, `q` nghĩa là gì?
3. Sau khi `add -p` chỉ một phần, `git status -s` hiện gì?
4. Kể bốn quy tắc viết message commit.
5. Vì sao nên commit nhỏ và đúng một việc?
6. `commit --amend` làm gì với mã commit?
7. Khi nào không được amend?
