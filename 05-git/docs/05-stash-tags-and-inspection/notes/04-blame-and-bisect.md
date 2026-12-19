# 4. blame và bisect

## Mục lục

1. [blame](#41-blame)
2. [Dùng blame đúng cách](#42-dùng-blame-đúng-cách)
3. [bisect là gì](#43-bisect-là-gì)
4. [bisect thủ công](#44-bisect-thủ-công)
5. [bisect tự động](#45-bisect-tự-động)
6. [Câu hỏi ôn tập](#46-câu-hỏi-ôn-tập)

---

## 4.1 blame

`git blame` cho biết **mỗi dòng** được sửa lần cuối bởi commit nào, ai, khi nào. Kết quả thật:

```text
$ git blame Price.java
^a4ea40c (An Nguyen 2026-12-19 02:17:13 +0700 1) class Price {
^a4ea40c (An Nguyen 2026-12-19 02:17:13 +0700 2)     static int total(int qty, int unit) {
c960d5af (Binh Tran 2026-12-19 02:17:13 +0700 3)         int discount = qty > 10 ? 5 : 0;
891ffa17 (An Nguyen 2026-12-19 02:17:13 +0700 4)         return qty * unit - discount;
^a4ea40c (An Nguyen 2026-12-19 02:17:13 +0700 5)     }
^a4ea40c (An Nguyen 2026-12-19 02:17:13 +0700 6) }
```

- Dấu `^` trước mã: dòng có từ commit đầu tiên.
- Chỉ xem vài dòng: `git blame -L 3,4 Price.java`.

---

## 4.2 Dùng blame đúng cách

- Mục đích là tìm **commit** để đọc message và hiểu lý do, không phải tìm người để trách.
- Từ mã trong blame, `git show c960d5a` cho biết toàn bộ thay đổi đi cùng.
- Blame chỉ cho lần sửa **cuối**. Commit đổi định dạng hàng loạt sẽ che lịch sử thật. Thử thật: commit `Reformat` đổi thụt lề, dòng 3 chuyển sang tên commit đó:

```text
$ git blame -L 3,3 Price.java
62e7370 (An Nguyen ... 3) 	    int discount = qty > 10 ? 5 : 0;
$ git blame --ignore-rev HEAD -L 3,3 Price.java
c960d5a (Binh Tran ... 3) 	    int discount = qty > 10 ? 5 : 0;
```

- Bỏ qua lâu dài: liệt kê các commit đó trong file `.git-blame-ignore-revs` và đặt `blame.ignoreRevsFile`.
- IntelliJ, VS Code, GitHub đều hiển thị blame ngay cạnh code.

---

## 4.3 bisect là gì

Bản `v1.0` chạy đúng, hôm nay lỗi, ở giữa có hai mươi commit. `git bisect` **tìm kiếm nhị phân**: chọn commit ở giữa, bạn báo tốt hay xấu, Git loại một nửa. Với `n` commit chỉ cần khoảng `log2(n)` lần kiểm tra.

Repository thử: hai mươi commit, `Commit 13` đổi `rate=10` thành `rate=100` trong `Config.txt`.

---

## 4.4 bisect thủ công

Kết quả thật:

```text
$ git bisect start
$ git bisect bad
$ git bisect good v1.0
Bisecting: 9 revisions left to test after this (roughly 3 steps)
[91d74d5...] Commit 10
```

Git checkout `Commit 10`. Kiểm tra, thấy đúng:

```text
$ git bisect good
Bisecting: 4 revisions left to test after this (roughly 2 steps)
[fc7803b...] Commit 15
$ git bisect bad
[6bf0212...] Commit 12
$ git bisect good
[213a711...] Commit 14
$ git bisect bad
[765aed5...] Commit 13
$ git bisect bad
765aed57ddee4a78e31628c03f2c7a7e605b177a is the first 'bad' commit
```

Năm lần kiểm tra cho hai mươi commit. Xong thì quay về:

```text
$ git bisect reset
Switched to branch 'main'
```

| Lệnh | Tác dụng |
|---|---|
| `git bisect skip` | Commit này không kiểm tra được, ví dụ không build |
| `git bisect log` | Xem các bước đã báo |
| `git bisect reset` | Kết thúc, về nhánh ban đầu |

---

## 4.5 bisect tự động

Viết một script trả mã thoát `0` khi tốt, khác `0` khi xấu:

```sh
#!/bin/sh
grep -q "rate=10$" Config.txt
```

Kết quả thật:

```text
$ git bisect start HEAD v1.0
$ git bisect run ./check.sh
...
765aed57ddee4a78e31628c03f2c7a7e605b177a is the first 'bad' commit
commit 765aed57ddee4a78e31628c03f2c7a7e605b177a
Author: An Nguyen <an@example.com>

    Commit 13

 Config.txt | 2 +-
 W13.txt    | 1 +
bisect found first 'bad' commit
```

Trong dự án Java, script thường là một lệnh test:

```text
git bisect run ./gradlew test --tests PriceTest
git bisect run mvn -q test -Dtest=PriceTest
```

- Mã thoát `125` nghĩa là bỏ qua commit này. Thử thật với script trả `125` ở `Commit 10`: bisect vẫn tìm ra `Commit 13`, và `git bisect log` ghi `# skip: [91d74d5...] Commit 10`.
- Bisect hiệu quả khi mỗi commit nhỏ và đều build được. Commit gộp cả trăm file thì tìm ra cũng khó biết dòng nào gây lỗi.

---

## 4.6 Câu hỏi ôn tập

1. `git blame` cho biết gì? Dấu `^` nghĩa là gì?
2. Mục đích đúng của blame là gì?
3. Bỏ qua commit đổi định dạng hàng loạt khi blame thế nào?
4. Bisect dựa trên thuật toán gì? Hai mươi commit cần khoảng bao nhiêu lần kiểm tra?
5. Kể các bước bisect thủ công.
6. Script cho `bisect run` phải trả mã thoát thế nào?
7. Vì sao commit nhỏ giúp bisect hiệu quả?
