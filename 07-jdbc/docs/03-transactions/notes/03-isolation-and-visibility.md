# 3. Mức cô lập và khả năng nhìn thấy

## Mục lục

1. [Thay đổi chưa commit là của riêng giao dịch](#31-thay-đổi-chưa-commit-là-của-riêng-giao-dịch)
2. [Các mức cô lập](#32-các-mức-cô-lập)
3. [Đặt mức cô lập trong JDBC](#33-đặt-mức-cô-lập-trong-jdbc)
4. [Cô lập không chống được mọi lỗi](#34-cô-lập-không-chống-được-mọi-lỗi)
5. [Câu hỏi ôn tập](#35-câu-hỏi-ôn-tập)

---

## 3.1 Thay đổi chưa commit là của riêng giao dịch

Hai kết nối cùng mở tới một cơ sở dữ liệu. Kết nối thứ nhất tắt autocommit và đặt số dư A về 0 nhưng chưa commit. Kết quả thật:

```text
uncommitted change, seen by same connection: A=0 B=500 | by other connection: A=1000 B=500
after commit, other connection sees: A=0 B=500
```

```text
kết nối 1:  UPDATE A = 0 ─────────── commit ─────────
                 │ thấy A=0                │
kết nối 2:  ─────┼── thấy A=1000 ──────────┼── thấy A=0
```

Kết nối thực hiện thay đổi thấy ngay giá trị mới. Kết nối khác chỉ thấy sau khi commit. Nhờ vậy không ai đọc được số dư tạm thời của một giao dịch có thể bị rollback.

---

## 3.2 Các mức cô lập

Chuẩn SQL định nghĩa bốn mức, mức càng cao càng chặn được nhiều hiện tượng nhưng càng nhiều chờ đợi:

| Mức | Hằng số JDBC | Đọc dữ liệu chưa commit | Đọc lại cùng dòng ra giá trị khác |
|---|---|---|---|
| `READ UNCOMMITTED` | `TRANSACTION_READ_UNCOMMITTED` | Có thể | Có thể |
| `READ COMMITTED` | `TRANSACTION_READ_COMMITTED` | Không | Có thể |
| `REPEATABLE READ` | `TRANSACTION_REPEATABLE_READ` | Không | Không |
| `SERIALIZABLE` | `TRANSACTION_SERIALIZABLE` | Không | Không, kèm chặn thêm dòng ma |

Kết quả ở mục 1.2 cho thấy mặc định của H2 là `READ COMMITTED`, đúng với thí nghiệm ở mục 3.1. Mỗi cơ sở dữ liệu có mặc định riêng và cách cài đặt riêng cho từng mức, nên kiểm tra tài liệu của hệ bạn dùng.

---

## 3.3 Đặt mức cô lập trong JDBC

```java
c.setTransactionIsolation(Connection.TRANSACTION_SERIALIZABLE);
int level = c.getTransactionIsolation();
```

Đặt trước khi bắt đầu giao dịch. Phần lớn ứng dụng giữ mặc định và xử lý các trường hợp đặc biệt bằng khóa hoặc câu lệnh nguyên tử, ghi chú 4.

---

## 3.4 Cô lập không chống được mọi lỗi

Ở `READ COMMITTED`, hai giao dịch cùng đọc tồn kho 10, cùng tính ra 9, cùng ghi 9. Không giao dịch nào đọc dữ liệu chưa commit, nhưng một lần bán đã biến mất. Đây là lỗi **mất cập nhật**, ghi chú 4 đo bằng thí nghiệm thật.

---

## 3.5 Câu hỏi ôn tập

1. Kết nối khác có thấy thay đổi chưa commit không? Còn chính kết nối thực hiện?
2. Vì sao không cho đọc dữ liệu chưa commit là quan trọng?
3. Kể bốn mức cô lập theo chuẩn SQL.
4. Mức cô lập mặc định của H2 là gì? Bạn biết điều đó bằng cách nào?
5. Đặt mức cô lập bằng method nào, vào lúc nào?
6. `READ COMMITTED` có chống được mất cập nhật không?
