# 1. Autocommit và tính nguyên tử

## Mục lục

1. [Giao dịch là gì](#11-giao-dịch-là-gì)
2. [Autocommit mặc định bật](#12-autocommit-mặc-định-bật)
3. [Chuyển tiền bị mất tiền](#13-chuyển-tiền-bị-mất-tiền)
4. [ACID](#14-acid)
5. [Câu hỏi ôn tập](#15-câu-hỏi-ôn-tập)

---

## 1.1 Giao dịch là gì

Giao dịch là một nhóm câu lệnh được xử lý như **một khối**: hoặc tất cả có hiệu lực, hoặc không câu nào có hiệu lực.

Ví dụ kinh điển: chuyển 300 từ tài khoản A sang B gồm hai câu `UPDATE`:

```sql
UPDATE account SET balance = balance - 300 WHERE id = 'A';
UPDATE account SET balance = balance + 300 WHERE id = 'B';
```

Nếu câu thứ nhất chạy xong mà câu thứ hai không chạy, 300 biến mất khỏi hệ thống.

---

## 1.2 Autocommit mặc định bật

Kết quả thật khi hỏi trạng thái một kết nối mới:

```text
default autoCommit=true, isolation=2 (READ_COMMITTED=2)
```

Với `autoCommit=true`, **mỗi câu lệnh là một giao dịch riêng** và được commit ngay khi chạy xong. Hai câu `UPDATE` ở trên là hai giao dịch độc lập.

---

## 1.3 Chuyển tiền bị mất tiền

Code chuyển tiền ném exception giữa hai câu `UPDATE`, mô phỏng lỗi mạng hoặc lỗi logic:

```java
debit.setLong(1, amount); debit.setString(2, from); debit.executeUpdate();
if (crash) throw new IllegalStateException("crash between debit and credit");
credit.setLong(1, amount); credit.setString(2, to); credit.executeUpdate();
```

Kết quả thật, ban đầu A=1000 và B=500:

```text
autocommit + crash: A=700 B=500  <- 300 vanished
```

A đã bị trừ và đã commit. B chưa được cộng. Tổng tiền từ 1500 còn 1200. Ghi chú 2 sửa lỗi này.

---

## 1.4 ACID

| Tính chất | Nghĩa | Trong ví dụ chuyển tiền |
|---|---|---|
| Atomicity, nguyên tử | Tất cả hoặc không gì cả | Không có trạng thái "đã trừ mà chưa cộng" |
| Consistency, nhất quán | Mọi ràng buộc luôn đúng sau giao dịch | `CHECK (balance >= 0)` không bao giờ bị vi phạm |
| Isolation, cô lập | Giao dịch đang chạy không làm phiền giao dịch khác | Người khác không thấy số dư tạm thời, ghi chú 3 |
| Durability, bền vững | Đã commit thì không mất, kể cả khi mất điện | Cơ sở dữ liệu ghi xuống đĩa trước khi báo commit xong |

Cơ sở dữ liệu cung cấp ACID, nhưng chỉ cho các câu lệnh **nằm trong cùng một giao dịch**. Gom câu lệnh vào giao dịch là việc của lập trình viên.

---

## 1.5 Câu hỏi ôn tập

1. Giao dịch là gì? Cho một ví dụ cần giao dịch.
2. Kết nối JDBC mới có `autoCommit` bằng bao nhiêu?
3. Với autocommit bật, hai câu `UPDATE` liên tiếp là mấy giao dịch?
4. Vì sao thí nghiệm chuyển tiền làm mất 300?
5. Giải thích bốn tính chất ACID bằng ví dụ chuyển tiền.
6. Ai chịu trách nhiệm gom câu lệnh vào một giao dịch?
