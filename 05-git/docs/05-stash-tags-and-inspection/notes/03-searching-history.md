# 3. Tìm trong lịch sử

## Mục lục

1. [Repository ví dụ](#31-repository-ví-dụ)
2. [Lọc theo message, tác giả, file, thời gian](#32-lọc-theo-message-tác-giả-file-thời-gian)
3. [Tìm theo nội dung code](#33-tìm-theo-nội-dung-code)
4. [Lịch sử của một đoạn code](#34-lịch-sử-của-một-đoạn-code)
5. [Xem file ở một commit cũ](#35-xem-file-ở-một-commit-cũ)
6. [Câu hỏi ôn tập](#36-câu-hỏi-ôn-tập)

---

## 3.1 Repository ví dụ

```text
c960d5a Bulk discount          Binh Tran
b0c44f4 Add Tax                Binh Tran
891ffa1 Prepare discount       An Nguyen
a4ea40c Add Price              An Nguyen
```

`Price.java` hiện tại:

```java
class Price {
    static int total(int qty, int unit) {
        int discount = qty > 10 ? 5 : 0;
        return qty * unit - discount;
    }
}
```

---

## 3.2 Lọc theo message, tác giả, file, thời gian

Kết quả thật:

```text
$ git log --oneline -i --grep=discount
c960d5a Bulk discount
891ffa1 Prepare discount
$ git log --oneline --author=Binh
c960d5a Bulk discount
b0c44f4 Add Tax
$ git log --oneline -- Price.java
c960d5a Bulk discount
891ffa1 Prepare discount
a4ea40c Add Price
```

| Cờ | Lọc theo |
|---|---|
| `--grep=chu` | Message, thêm `-i` để không phân biệt hoa thường |
| `--author=ten` | Tác giả |
| `-- duong/dan` | Commit có đụng file hoặc thư mục |
| `--since="2 weeks ago"`, `--until=...` | Thời gian |
| `--format="%h %an %ar %s"` | Định dạng tùy chọn |

Kết quả thật của định dạng tùy chọn:

```text
c960d5a Binh Tran 29 seconds ago Bulk discount
b0c44f4 Binh Tran 29 seconds ago Add Tax
```

Đếm commit theo người, kết quả thật:

```text
$ git shortlog -sn HEAD
     2	An Nguyen
     2	Binh Tran
```

---

## 3.3 Tìm theo nội dung code

Câu hỏi thường gặp: dòng `qty > 10` xuất hiện từ commit nào? Message không nhắc tới nó, nên `--grep` vô ích. Dùng **pickaxe**, kết quả thật:

```text
$ git log --oneline -S "qty > 10"
c960d5a Bulk discount
```

Thêm `-p` để xem luôn diff:

```text
-        int discount = 0;
+        int discount = qty > 10 ? 5 : 0;
```

`-S` và `-G` khác nhau tinh tế. Kết quả thật với cùng từ `discount`:

```text
$ git log --oneline -S discount
891ffa1 Prepare discount
$ git log --oneline -G discount
c960d5a Bulk discount
891ffa1 Prepare discount
```

| Cờ | Bắt commit khi |
|---|---|
| `-S chuoi` | **Số lần** chuỗi xuất hiện thay đổi: thêm mới hoặc xóa hẳn |
| `-G regex` | Có dòng thêm hoặc xóa khớp regex |

`Bulk discount` chỉ sửa một dòng có sẵn chữ `discount`, số lần xuất hiện không đổi, nên `-S` bỏ qua. `-G` thì bắt được.

---

## 3.4 Lịch sử của một đoạn code

`-L` theo dõi một khoảng dòng qua các commit, kết quả thật:

```text
$ git log --oneline -L 3,3:Price.java
c960d5a Bulk discount
891ffa1 Prepare discount
a4ea40c Add Price
```

Mỗi commit kèm diff chỉ của dòng đó.

Có thể đưa tên hàm thay cho số dòng, nhưng Git cần biết file là Java. Không cấu hình gì, kết quả thật:

```text
$ git log -L :total:Price.java
fatal: -L parameter 'total' starting at line 1: no match
```

Thêm dòng `*.java diff=java` vào file `.gitattributes` thì lệnh trên cho đúng ba commit như ví dụ số dòng.

---

## 3.5 Xem file ở một commit cũ

Không cần checkout, kết quả thật:

```text
$ git show HEAD~2:Price.java
class Price {
    static int total(int qty, int unit) {
        int discount = 0;
        return qty * unit - discount;
    }
}
```

| Lệnh | Tác dụng |
|---|---|
| `git show commit:duong/dan` | In file ở commit đó |
| `git diff v1.0.0..main --stat` | Những file đổi giữa hai phiên bản |
| `git restore --source=HEAD~2 Price.java` | Lấy bản cũ ghi đè vào working tree |

---

## 3.6 Câu hỏi ôn tập

1. Lọc commit theo message, tác giả, file bằng cờ nào?
2. Vì sao `--grep` không tìm được commit thêm dòng `qty > 10`?
3. `-S` và `-G` khác nhau thế nào? Vì sao `-S discount` bỏ qua `Bulk discount`?
4. `-L` dùng để làm gì?
5. Xem một file ở commit cũ mà không checkout thế nào?
6. Đếm số commit theo người bằng lệnh nào?
