# 2. Giao dịch và ACID

## Mục lục

1. [Vì sao cần giao dịch](#21-vì-sao-cần-giao-dịch)
2. [Bốn tính chất ACID](#22-bốn-tính-chất-acid)
3. [Chế độ tự xác nhận](#23-chế-độ-tự-xác-nhận)
4. [Chuyển tiền: COMMIT và ROLLBACK](#24-chuyển-tiền-commit-và-rollback)
5. [Lỗi giữa chừng](#25-lỗi-giữa-chừng)
6. [SAVEPOINT](#26-savepoint)
7. [Giao dịch trong Java](#27-giao-dịch-trong-java)
8. [Câu hỏi ôn tập](#28-câu-hỏi-ôn-tập)

---

## 2.1 Vì sao cần giao dịch

Chuyển 300 nghìn từ tài khoản An sang Bình cần hai câu lệnh: trừ tiền An, cộng tiền Bình. Nếu máy chủ sập giữa hai câu, 300 nghìn biến mất. Nếu hai người cùng chuyển tiền một lúc, số dư có thể sai.

**Giao dịch**, transaction, gom nhiều câu lệnh thành **một đơn vị**: hoặc tất cả có hiệu lực, hoặc không câu nào có hiệu lực. Phần 03 đã dùng giao dịch để sửa dữ liệu an toàn. Phần này đi sâu hơn.

Bảng dùng trong phần này:

```sql
CREATE TABLE account (
    id      INT PRIMARY KEY,
    owner   VARCHAR(20),
    balance INT NOT NULL CHECK (balance >= 0)
);
INSERT INTO account VALUES (1, 'An', 1000), (2, 'Bình', 500);
```

---

## 2.2 Bốn tính chất ACID

| Chữ | Tính chất | Nghĩa | Ví dụ chuyển tiền |
|---|---|---|---|
| A | Atomicity, nguyên tử | Tất cả hoặc không gì cả | Không có chuyện trừ An mà không cộng Bình |
| C | Consistency, nhất quán | Giao dịch đưa dữ liệu từ trạng thái hợp lệ sang trạng thái hợp lệ, mọi ràng buộc được giữ | `CHECK (balance >= 0)` không bị vi phạm |
| I | Isolation, cô lập | Các giao dịch chạy đồng thời không làm hỏng nhau | Hai lần chuyển cùng lúc cho kết quả đúng |
| D | Durability, bền vững | Đã `COMMIT` thì còn, kể cả khi mất điện ngay sau đó | Nhờ nhật ký ghi trước, write-ahead log |

Ba tính chất A, C, D hệ quản trị lo gần như trọn vẹn. Tính chất I thì có **mức độ**, đổi lại hiệu năng. Ghi chú 3 dành riêng cho nó.

---

## 2.3 Chế độ tự xác nhận

Mặc định, JDBC và hầu hết công cụ chạy ở chế độ **tự xác nhận**, autocommit: mỗi câu lệnh là một giao dịch riêng, tự `COMMIT` khi xong. Muốn gom nhiều câu, phải tắt nó hoặc mở giao dịch rõ ràng.

| Hệ | Bắt đầu giao dịch |
|---|---|
| Chuẩn SQL, PostgreSQL, MySQL | `START TRANSACTION` hoặc `BEGIN` |
| H2 | `SET AUTOCOMMIT FALSE`, sau đó mọi câu nằm trong giao dịch tới khi `COMMIT` hoặc `ROLLBACK` |
| JDBC | `connection.setAutoCommit(false)` |

---

## 2.4 Chuyển tiền: COMMIT và ROLLBACK

Các dòng có `[A]` chạy trong phiên A. Dòng không có nhãn chạy ở phiên khác. Kết quả thật:

```text
[A] > SET AUTOCOMMIT FALSE
ok
[A] > UPDATE account SET balance = balance - 300 WHERE id = 1
rows affected: 1
[A] > UPDATE account SET balance = balance + 300 WHERE id = 2
rows affected: 1
[A] > COMMIT
ok
> SELECT * FROM account ORDER BY id
ID | OWNER | BALANCE
---+-------+--------
1  | An    | 700
2  | Bình  | 800
(2 rows)
```

Tổng tiền trước và sau đều là 1500. Hai câu `UPDATE` dùng `balance = balance - 300` thay vì đọc số dư rồi ghi số mới, lý do sẽ rõ ở ghi chú 3.

---

## 2.5 Lỗi giữa chừng

Chuyển 2000 trong khi An chỉ có 700. Kết quả thật:

```text
[A] > UPDATE account SET balance = balance - 2000 WHERE id = 1
ERROR 23513: Check constraint violation: "CONSTRAINT_E4: "
[A] > ROLLBACK
ok
```

Ràng buộc `CHECK` chặn câu lệnh. Lưu ý: **câu lệnh** lỗi bị hủy, nhưng **giao dịch** vẫn đang mở. Ứng dụng phải tự `ROLLBACK`. PostgreSQL chặt hơn: sau một lỗi, mọi câu tiếp theo trong giao dịch đều bị từ chối cho tới khi `ROLLBACK`.

Trường hợp nguy hiểm hơn là **không có lỗi** mà vẫn sai. Chuyển 100 tới tài khoản không tồn tại. Kết quả thật:

```text
[A] > UPDATE account SET balance = balance - 100 WHERE id = 1
rows affected: 1
[A] > UPDATE account SET balance = balance + 100 WHERE id = 99
rows affected: 0
[A] > ROLLBACK
ok
> SELECT * FROM account ORDER BY id
ID | OWNER | BALANCE
---+-------+--------
1  | An    | 700
2  | Bình  | 800
(2 rows)
```

`UPDATE` không khớp dòng nào **không phải lỗi**, nó chỉ trả về 0 dòng. Nếu ứng dụng cứ thế `COMMIT`, 100 nghìn biến mất. Ứng dụng phải kiểm tra số dòng bị ảnh hưởng và `ROLLBACK` khi khác mong đợi. Ở đây phiên A đã `ROLLBACK` nên số dư giữ nguyên.

---

## 2.6 SAVEPOINT

**Điểm lưu**, savepoint, cho phép hủy một phần giao dịch. Kết quả thật:

```text
[A] > UPDATE account SET balance = balance - 50 WHERE id = 1
rows affected: 1
[A] > SAVEPOINT sp1
ok
[A] > UPDATE account SET balance = balance - 50 WHERE id = 2
rows affected: 1
[A] > ROLLBACK TO SAVEPOINT sp1
ok
[A] > COMMIT
ok
> SELECT * FROM account ORDER BY id
ID | OWNER | BALANCE
---+-------+--------
1  | An    | 650
2  | Bình  | 800
(2 rows)
```

Câu đầu tiên được giữ, câu sau điểm lưu bị hủy. Thực tế savepoint ít dùng trực tiếp. Spring dùng nó cho giao dịch lồng nhau với `Propagation.NESTED`.

---

## 2.7 Giao dịch trong Java

Mẫu chuẩn với JDBC:

```java
try (Connection c = dataSource.getConnection()) {
    c.setAutoCommit(false);
    try (PreparedStatement ps = c.prepareStatement(
            "UPDATE account SET balance = balance + ? WHERE id = ?")) {
        ps.setInt(1, -amount); ps.setInt(2, fromId);
        if (ps.executeUpdate() != 1) throw new IllegalStateException("from not found");
        ps.setInt(1, amount);  ps.setInt(2, toId);
        if (ps.executeUpdate() != 1) throw new IllegalStateException("to not found");
        c.commit();
    } catch (Exception e) {
        c.rollback();
        throw e;
    }
}
```

Với Spring, `@Transactional` trên phương thức service làm đúng việc này: mở giao dịch, `COMMIT` khi phương thức kết thúc bình thường, `ROLLBACK` khi có ngoại lệ unchecked.

Quy tắc cho giao dịch:

- **Ngắn**: chỉ chứa câu lệnh cơ sở dữ liệu. Đừng gọi API bên ngoài, gửi email hay chờ người dùng trong giao dịch. Giao dịch mở lâu giữ khóa lâu, chặn người khác.
- **Kiểm tra số dòng** bị ảnh hưởng ở các câu quan trọng.
- **Luôn kết thúc**: mọi nhánh đều phải `COMMIT` hoặc `ROLLBACK`.

---

## 2.8 Câu hỏi ôn tập

1. Giải thích bốn chữ ACID bằng ví dụ chuyển tiền.
2. Chế độ tự xác nhận là gì? Làm sao gom hai câu lệnh vào một giao dịch trong JDBC?
3. Một câu lệnh trong giao dịch bị lỗi ràng buộc. Giao dịch đó đã bị hủy chưa?
4. Vì sao `UPDATE` trả về 0 dòng lại nguy hiểm trong giao dịch chuyển tiền?
5. `SAVEPOINT` dùng để làm gì?
6. Vì sao không nên gọi API bên ngoài bên trong giao dịch?
