# 2. Xem thay đổi

## Mục lục

1. [git diff](#21-git-diff)
2. [Đọc một diff](#22-đọc-một-diff)
3. [diff --staged](#23-diff---staged)
4. [git show](#24-git-show)
5. [Lọc lịch sử với git log](#25-lọc-lịch-sử-với-git-log)
6. [Câu hỏi ôn tập](#26-câu-hỏi-ôn-tập)

---

## 2.1 git diff

| Lệnh | So sánh |
|---|---|
| `git diff` | Working tree với staging area |
| `git diff --staged` | Staging area với commit gần nhất |
| `git diff HEAD` | Working tree với commit gần nhất |
| `git diff HEAD~1 HEAD` | Hai commit |
| `git diff --stat` | Chỉ thống kê số dòng |

`HEAD` là commit hiện tại, `HEAD~1` là commit cha, `HEAD~2` là commit ông.

---

## 2.2 Đọc một diff

Sửa `total` và thêm `status` trong `Order.java`, kết quả thật của `git diff`:

```text
diff --git a/Order.java b/Order.java
index a0481aa..f061593 100644
--- a/Order.java
+++ b/Order.java
@@ -1,3 +1,4 @@
 public class Order {
-    int total = 0;
+    int total = 100;
+    String status = "NEW";
 }
```

| Phần | Nghĩa |
|---|---|
| `a/Order.java`, `b/Order.java` | Bản cũ và bản mới |
| `index a0481aa..f061593` | Mã nội dung cũ và mới |
| `@@ -1,3 +1,4 @@` | Bản cũ từ dòng 1, dài 3 dòng. Bản mới từ dòng 1, dài 4 dòng |
| Dòng bắt đầu bằng `-` | Bị xóa |
| Dòng bắt đầu bằng `+` | Được thêm |
| Dòng bắt đầu bằng dấu cách | Ngữ cảnh, không đổi |

Sửa một dòng hiện thành một dòng `-` và một dòng `+`.

---

## 2.3 diff --staged

Sau khi `git add Order.java`, kết quả thật:

```text
$ git diff
                      (không in gì)
$ git diff --staged
diff --git a/Order.java b/Order.java
...
+    String status = "NEW";
```

`git diff` rỗng không có nghĩa là không có gì để commit. Nó chỉ nói working tree giống staging area. Xem **chính xác những gì sắp commit** bằng `git diff --staged`.

---

## 2.4 git show

`git show` hiện thông tin và diff của một commit. Kết quả thật của `git show --oneline HEAD`:

```text
bfc186a Set default total and status
diff --git a/Order.java b/Order.java
index a0481aa..f061593 100644
...
```

Thống kê thay vì diff, kết quả thật của `git log --stat -1`:

```text
commit bfc186a6c13953c51feea5ec78785433b91ff4f9
Author: An Nguyen <an@example.com>
Date:   Sat Dec 19 01:58:42 2026 +0700

    Set default total and status

 Order.java | 3 ++-
 1 file changed, 2 insertions(+), 1 deletion(-)
```

---

## 2.5 Lọc lịch sử với git log

Repository có bảy commit. Kết quả thật:

```text
$ git log --oneline -n 2
47c1408 Remove keep.log and add Forgot
67776d9 Rename A to Customer

$ git log --oneline -- Order.java
bfc186a Set default total and status
97a4f31 Add Order

$ git log --oneline --grep="Order"
97a4f31 Add Order

$ git log --format="%h %an %ar %s" -3
47c1408 An Nguyen 7 seconds ago Remove keep.log and add Forgot
67776d9 An Nguyen 7 seconds ago Rename A to Customer
1b1314f An Nguyen 9 seconds ago Stop tracking app.properties
```

| Tùy chọn | Lọc hoặc hiển thị |
|---|---|
| `-n 2` | Hai commit mới nhất |
| `-- Order.java` | Commit có sửa file này |
| `--grep="Order"` | Message chứa chuỗi, phân biệt hoa thường, thêm `-i` để không phân biệt |
| `--author="Binh"` | Theo tác giả, không có thì không in gì |
| `--since="2 weeks ago"` | Theo thời gian |
| `-p` | Kèm diff của từng commit |
| `--stat` | Kèm thống kê |
| `--format` | Tự chọn định dạng: `%h` mã ngắn, `%an` tác giả, `%ar` thời gian tương đối, `%s` tiêu đề |
| `--graph --all` | Vẽ nhánh, dùng nhiều ở phần 02 |

`--grep="Order"` không tìm thấy `Set default total and status` dù commit đó sửa `Order.java`, vì nó tìm trong **message**, không tìm trong code. Tìm trong code dùng `git log -S`, ở phần 05.

---

## 2.6 Câu hỏi ôn tập

1. `git diff`, `git diff --staged`, `git diff HEAD` so sánh những gì?
2. Đọc dòng `@@ -1,3 +1,4 @@`.
3. Vì sao `git diff` rỗng mà vẫn có thay đổi chờ commit?
4. Xem diff của một commit cũ thế nào?
5. Liệt kê các commit có sửa một file.
6. `--grep` tìm trong đâu?
7. Viết lệnh in mã ngắn, tác giả và tiêu đề của năm commit gần nhất.
