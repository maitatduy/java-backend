# 4. Hoàn tác thay đổi cục bộ

## Mục lục

1. [Bỏ thay đổi trong working tree](#41-bỏ-thay-đổi-trong-working-tree)
2. [Bỏ file khỏi staging area](#42-bỏ-file-khỏi-staging-area)
3. [Lấy lại file từ commit cũ](#43-lấy-lại-file-từ-commit-cũ)
4. [Xóa và đổi tên file](#44-xóa-và-đổi-tên-file)
5. [Bảng chọn lệnh](#45-bảng-chọn-lệnh)
6. [Câu hỏi ôn tập](#46-câu-hỏi-ôn-tập)

---

## 4.1 Bỏ thay đổi trong working tree

Lỡ sửa hỏng `Order.java`, chưa `add`. Kết quả thật:

```text
$ git status -s
 M Order.java
$ git restore Order.java
$ git status -s
                      (không in gì, file trở về bản trong staging area)
```

**Cẩn thận**: thay đổi chưa commit bị bỏ đi **vĩnh viễn**, Git không lưu nó ở đâu cả.

Lệnh cũ tương đương là `git checkout -- Order.java`. Git 2.23 tách `checkout` thành `restore` cho file và `switch` cho nhánh để dễ hiểu hơn.

---

## 4.2 Bỏ file khỏi staging area

Lỡ `add` một file chưa muốn commit. Kết quả thật:

```text
$ git status -s
M  Order.java
$ git restore --staged Order.java
$ git status -s
 M Order.java
```

File ra khỏi staging area nhưng thay đổi **vẫn còn** trong working tree. Lệnh này an toàn.

Lệnh cũ tương đương: `git reset HEAD Order.java`. `git status` của file mới, chưa có commit nào, gợi ý `git rm --cached` thay vì `restore --staged`.

---

## 4.3 Lấy lại file từ commit cũ

Lấy `Order.java` từ commit `Add Order`, sáu commit trước. Kết quả thật:

```text
$ git restore --source=HEAD~6 Order.java
$ cat Order.java
public class Order {
    int total = 0;
}
$ git status -s
 M Order.java
```

File trong working tree trở về bản cũ, lịch sử không đổi. Muốn giữ bản cũ thì commit, không muốn thì `git restore Order.java`.

| Cờ | Ghi vào |
|---|---|
| Không cờ | Working tree |
| `--staged` | Staging area |
| `--staged --worktree` | Cả hai |

---

## 4.4 Xóa và đổi tên file

| Lệnh | Tác dụng |
|---|---|
| `git rm file` | Xóa khỏi thư mục và stage việc xóa |
| `git rm --cached file` | Chỉ bỏ theo dõi, giữ file trên máy |
| `git mv cu moi` | Đổi tên và stage việc đổi tên |

Kết quả thật:

```text
$ git mv src/A.java src/Customer.java
$ git status -s
R  src/A.java -> src/Customer.java

$ git rm -q logs/keep.log
$ git status -s
D  logs/keep.log
```

Đổi tên bằng trình quản lý file rồi `git add -A` cũng được: Git tự nhận ra đổi tên khi nội dung gần giống nhau.

---

## 4.5 Bảng chọn lệnh

| Muốn | Lệnh | Mất dữ liệu? |
|---|---|---|
| Bỏ sửa đổi chưa `add` | `git restore file` | Có |
| Bỏ `add` nhưng giữ sửa đổi | `git restore --staged file` | Không |
| Lấy file từ commit cũ | `git restore --source=<commit> file` | Mất sửa đổi hiện tại của file đó |
| Thêm file vào commit vừa tạo | `git add file`, `git commit --amend --no-edit` | Không |
| Bỏ theo dõi nhưng giữ file | `git rm --cached file` | Không |
| Hoàn tác commit đã có | `git revert`, `git reset` | Phần 04 |

Trước mọi lệnh có thể mất dữ liệu, chạy `git status` và `git diff` để chắc mình bỏ đúng thứ cần bỏ.

---

## 4.6 Câu hỏi ôn tập

1. `git restore file` làm gì? Có lấy lại được thay đổi đã bỏ không?
2. `git restore --staged file` làm gì với thay đổi trong working tree?
3. Lấy một file từ ba commit trước thế nào? Lịch sử có đổi không?
4. `git rm` và `git rm --cached` khác nhau thế nào?
5. `R` trong `git status -s` nghĩa là gì?
6. Lệnh `checkout` cũ được tách thành hai lệnh nào?
7. Lệnh nào trong ghi chú này có thể làm mất dữ liệu?
