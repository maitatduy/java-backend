# 4. Khóa và bế tắc

## Mục lục

1. [Khóa dòng khi ghi](#41-khóa-dòng-khi-ghi)
2. [Cập nhật nguyên tử](#42-cập-nhật-nguyên-tử)
3. [Khóa bi quan với FOR UPDATE](#43-khóa-bi-quan-với-for-update)
4. [NOWAIT và SKIP LOCKED](#44-nowait-và-skip-locked)
5. [Khóa lạc quan với cột version](#45-khóa-lạc-quan-với-cột-version)
6. [Bế tắc](#46-bế-tắc)
7. [Giao dịch dài và thay đổi cấu trúc](#47-giao-dịch-dài-và-thay-đổi-cấu-trúc)
8. [Câu hỏi ôn tập](#48-câu-hỏi-ôn-tập)

---

## 4.1 Khóa dòng khi ghi

Khi một giao dịch sửa một dòng, dòng đó bị **khóa ghi** tới khi giao dịch `COMMIT` hoặc `ROLLBACK`. Phiên khác vẫn **đọc** được phiên bản đã xác nhận nhờ MVCC, nhưng muốn **ghi** dòng đó thì phải chờ.

Khóa ở mức **dòng**, không phải cả bảng. Bảng có ba tài khoản, A đang sửa tài khoản 1. Kết quả thật, phiên B có thời gian chờ khóa 1,5 giây:

```text
[A] > UPDATE account SET balance = balance - 100 WHERE id = 1
rows affected: 1
[B] > UPDATE account SET balance = balance - 100 WHERE id = 2
rows affected: 1
[B] > SELECT id, balance FROM account ORDER BY id
ID | BALANCE
---+--------
1  | 1000
2  | 400
3  | 100
(3 rows)
```

B sửa tài khoản 2 ngay lập tức, và vẫn đọc được tài khoản 1 với giá trị 1000 đã xác nhận, không thấy thay đổi chưa xác nhận của A.

**Thời gian chờ khóa**: nếu chờ quá lâu, câu lệnh bị lỗi. H2 đặt bằng `SET LOCK_TIMEOUT` tính theo mili giây, MySQL bằng biến `innodb_lock_wait_timeout` tính theo giây, PostgreSQL bằng `lock_timeout`. Thông báo lỗi của H2 có chữ "table" nhưng khóa thực sự là khóa dòng, như thí nghiệm trên cho thấy.

---

## 4.2 Cập nhật nguyên tử

Cách chống mất cập nhật đơn giản nhất: để cơ sở dữ liệu tự đọc và ghi trong **một câu**. Kết quả thật, số dư ban đầu 1000:

```text
[A] > UPDATE account SET balance = balance - 100 WHERE id = 1
rows affected: 1
[B] > UPDATE account SET balance = balance - 200 WHERE id = 1
ERROR HYT00: Timeout trying to lock table "ACCOUNT"
[A] > COMMIT
ok
[B] > UPDATE account SET balance = balance - 200 WHERE id = 1
rows affected: 1
[B] > COMMIT
ok
[A] > SELECT balance FROM account WHERE id = 1
BALANCE
-------
700
(1 row)
```

B phải chờ khóa của A. Trong thí nghiệm, B chờ quá 1,5 giây nên báo hết giờ và chạy lại sau khi A xác nhận. Với thời gian chờ mặc định, B chỉ đơn giản chờ rồi chạy tiếp. Khi B chạy, `balance` là giá trị **mới nhất** 900, nên kết quả đúng 700.

Kết hợp với điều kiện để kiểm tra luôn quy tắc nghiệp vụ:

```sql
UPDATE account SET balance = balance - 200
WHERE id = 1 AND balance >= 200;
-- 0 dòng: không đủ tiền
```

Cách này nên dùng mọi khi có thể: tăng số lượng tồn kho, tăng lượt xem, trừ số dư.

---

## 4.3 Khóa bi quan với FOR UPDATE

Khi phải đọc dữ liệu về ứng dụng, tính toán phức tạp rồi mới ghi, dùng `SELECT ... FOR UPDATE`: đọc **và khóa** các dòng như thể đã sửa chúng. Kết quả thật:

```text
[A] > SELECT balance FROM account WHERE id = 1 FOR UPDATE
BALANCE
-------
700
(1 row)
[B] > SELECT balance FROM account WHERE id = 1
BALANCE
-------
700
(1 row)
[B] > SELECT balance FROM account WHERE id = 1 FOR UPDATE
ERROR HYT00: Timeout trying to lock table "ACCOUNT"
[A] > UPDATE account SET balance = balance - 100 WHERE id = 1
rows affected: 1
[A] > COMMIT
ok
[B] > SELECT balance FROM account WHERE id = 1 FOR UPDATE
BALANCE
-------
600
(1 row)
```

- `SELECT` thường của B không bị chặn.
- `SELECT ... FOR UPDATE` của B phải chờ A. Sau khi A xác nhận, B đọc được giá trị mới 600, không phải 700 cũ.

Gọi là **bi quan** vì giả định xung đột sẽ xảy ra nên khóa trước. Hợp với tình huống xung đột thường xuyên và giao dịch ngắn. Trong Spring Data JPA, tương ứng là `@Lock(LockModeType.PESSIMISTIC_WRITE)`.

---

## 4.4 NOWAIT và SKIP LOCKED

Hai biến thể của `FOR UPDATE`, A đang khóa tài khoản 1. Kết quả thật:

```text
[B] > SELECT id FROM account ORDER BY id FOR UPDATE SKIP LOCKED
ID
--
2
3
(2 rows)
[B] > SELECT id FROM account WHERE id = 1 FOR UPDATE NOWAIT
ERROR HYT00: Timeout trying to lock table "ACCOUNT"
```

| Biến thể | Hành vi | Dùng khi |
|---|---|---|
| `NOWAIT` | Dòng đang bị khóa thì báo lỗi, không chờ | Muốn báo người dùng "đang có người sửa" |
| `SKIP LOCKED` | Bỏ qua dòng đang bị khóa, lấy các dòng còn lại | **Hàng đợi công việc**: nhiều worker cùng lấy việc, mỗi người một việc khác nhau |

Mẫu hàng đợi công việc:

```sql
SELECT id FROM job WHERE status = 'NEW'
ORDER BY id FETCH FIRST 10 ROWS ONLY
FOR UPDATE SKIP LOCKED;
```

PostgreSQL từ bản 9.5 và MySQL từ bản 8.0 hỗ trợ cả hai.

---

## 4.5 Khóa lạc quan với cột version

**Khóa lạc quan** không khóa gì cả. Mỗi dòng có cột `version`. Khi ghi, chỉ ghi nếu `version` còn như lúc đọc, đồng thời tăng nó. Kết quả thật:

```text
[A] > SELECT price, version FROM product2 WHERE id = 1
PRICE  | VERSION
-------+--------
450000 | 0
(1 row)
[B] > SELECT price, version FROM product2 WHERE id = 1
PRICE  | VERSION
-------+--------
450000 | 0
(1 row)
[A] > UPDATE product2 SET price = 460000, version = version + 1 WHERE id = 1 AND version = 0
rows affected: 1
[B] > UPDATE product2 SET price = 470000, version = version + 1 WHERE id = 1 AND version = 0
rows affected: 0
```

B nhận **0 dòng**: có người đã sửa trước. Ứng dụng báo cho người dùng "dữ liệu đã thay đổi, vui lòng tải lại", hoặc đọc lại và thử lại.

| | Bi quan, `FOR UPDATE` | Lạc quan, `version` |
|---|---|---|
| Khóa | Có, giữ tới hết giao dịch | Không |
| Xung đột phát hiện | Trước, bằng cách chờ | Sau, khi ghi được 0 dòng |
| Hợp với | Xung đột thường xuyên, giao dịch ngắn | Xung đột hiếm, người dùng sửa form trong nhiều phút |
| JPA | `@Lock(PESSIMISTIC_WRITE)` | `@Version`, ném `OptimisticLockException` |

Khóa lạc quan là lựa chọn phổ biến cho ứng dụng web: không ai giữ khóa trong lúc người dùng đang gõ.

---

## 4.6 Bế tắc

**Bế tắc**, deadlock: A giữ khóa X và chờ Y, B giữ khóa Y và chờ X. Không ai nhường. Hệ quản trị phát hiện vòng chờ này và **hủy một giao dịch** để giao dịch kia chạy tiếp.

Chương trình Java dưới đây chạy hai luồng chuyển tiền ngược chiều nhau: A chuyển từ tài khoản 1 sang 2, B chuyển từ 2 sang 1. Mỗi luồng khóa tài khoản nguồn trước, chờ một chút, rồi khóa tài khoản đích:

```java
int first  = ordered ? Math.min(from, to) : from;
int second = ordered ? Math.max(from, to) : to;
ps.setInt(1, first == from ? -amount : amount);  ps.setInt(2, first);  ps.executeUpdate();
Thread.sleep(200);
ps.setInt(1, second == from ? -amount : amount); ps.setInt(2, second); ps.executeUpdate();
c.commit();
```

Kết quả thật khi khóa theo thứ tự nguồn rồi đích:

```text
A: commit sau 270 ms
B: ERROR 40001 sau 270 ms: Deadlock detected. The current transaction was rolled back. Details: "ACCOUNT"
account 1: 900
account 2: 600
```

H2 phát hiện vòng chờ, hủy B với mã `40001`, A chạy xong. Lần chạy khác, H2 có thể hủy A thay vì B. Số dư đúng với việc chỉ một lần chuyển thành công.

Cách chống: **mọi giao dịch khóa theo cùng một thứ tự**, ví dụ luôn khóa tài khoản có `id` nhỏ hơn trước. Kết quả thật khi chạy với `ordered`:

```text
A: commit sau 432 ms
B: commit sau 230 ms
account 1: 950
account 2: 550
```

Không còn vòng chờ: B khóa tài khoản 1 trước, A cũng muốn tài khoản 1 trước nên chờ B xong. Cả hai lần chuyển thành công.

Quy tắc khi làm việc với bế tắc:

- **Khóa theo thứ tự cố định**, ví dụ sắp xếp theo khóa chính.
- **Giao dịch ngắn**, ít dòng.
- **Chạy lại** khi nhận `40001`. Bế tắc không phải lỗi dữ liệu, chạy lại thường thành công. Spring Retry hoặc một vòng lặp đơn giản là đủ.

---

## 4.7 Giao dịch dài và thay đổi cấu trúc

Một giao dịch mở mà quên đóng chặn nhiều thứ hơn ta tưởng. Kết quả thật, A đã sửa một dòng nhưng chưa xác nhận:

```text
[A] > UPDATE product2 SET price = 1 WHERE id = 1
rows affected: 1
[B] > ALTER TABLE product2 ADD COLUMN note2 VARCHAR(20)
ERROR HYT00: Timeout trying to lock table "PRODUCT2"
```

`ALTER TABLE` cần khóa cả bảng, nên phải chờ mọi giao dịch đang dùng bảng. Trên MySQL và PostgreSQL, một lệnh `ALTER TABLE` đang chờ còn chặn luôn các truy vấn mới tới sau nó, cả bảng như bị đứng.

Bài học:

- Không mở giao dịch trong công cụ quản trị rồi bỏ đó.
- Theo dõi giao dịch chạy lâu: PostgreSQL có bảng `pg_stat_activity`, MySQL có `information_schema.innodb_trx`, H2 có `INFORMATION_SCHEMA.SESSIONS`.
- Chạy thay đổi cấu trúc vào giờ thấp điểm, đặt thời gian chờ khóa ngắn để lệnh thất bại thay vì làm đứng hệ thống.

---

## 4.8 Câu hỏi ôn tập

1. Giao dịch A đang sửa dòng 1. Phiên B đọc dòng 1, sửa dòng 2, sửa dòng 1. Việc nào bị chặn?
2. Vì sao `SET balance = balance - 200` chống được mất cập nhật?
3. `FOR UPDATE`, `NOWAIT`, `SKIP LOCKED` khác nhau thế nào? Khi nào dùng `SKIP LOCKED`?
4. Khóa lạc quan hoạt động thế nào? Ứng dụng biết có xung đột bằng cách nào?
5. Bế tắc xảy ra khi nào? Hệ quản trị xử lý ra sao? Làm sao tránh?
6. Vì sao một giao dịch bị bỏ quên có thể làm `ALTER TABLE` treo?
