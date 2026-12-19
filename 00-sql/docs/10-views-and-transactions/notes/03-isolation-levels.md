# 3. Mức cô lập và các hiện tượng bất thường

## Mục lục

1. [Hai phiên cùng lúc](#31-hai-phiên-cùng-lúc)
2. [Các hiện tượng bất thường](#32-các-hiện-tượng-bất-thường)
3. [Bốn mức cô lập](#33-bốn-mức-cô-lập)
4. [Đọc bẩn và READ COMMITTED](#34-đọc-bẩn-và-read-committed)
5. [Đọc không lặp lại và REPEATABLE READ](#35-đọc-không-lặp-lại-và-repeatable-read)
6. [Mất cập nhật](#36-mất-cập-nhật)
7. [Lệch ghi và SERIALIZABLE](#37-lệch-ghi-và-serializable)
8. [Chọn mức nào](#38-chọn-mức-nào)
9. [Câu hỏi ôn tập](#39-câu-hỏi-ôn-tập)

---

## 3.1 Hai phiên cùng lúc

Mọi ví dụ trong ghi chú này dùng hai kết nối tới cùng một cơ sở dữ liệu. Dòng có `[A]` chạy ở phiên A, dòng có `[B]` chạy ở phiên B, theo đúng thứ tự in ra. Cả hai phiên đã `SET AUTOCOMMIT FALSE`. Bảng `account` như ghi chú 2, An có 1000.

Đổi mức cô lập cho phiên hiện tại:

| Hệ | Lệnh |
|---|---|
| H2, PostgreSQL | `SET SESSION CHARACTERISTICS AS TRANSACTION ISOLATION LEVEL ...` |
| MySQL | `SET SESSION TRANSACTION ISOLATION LEVEL ...` |
| JDBC | `connection.setTransactionIsolation(Connection.TRANSACTION_REPEATABLE_READ)` |
| Spring | `@Transactional(isolation = Isolation.REPEATABLE_READ)` |

---

## 3.2 Các hiện tượng bất thường

| Hiện tượng | Tiếng Anh | Chuyện gì xảy ra |
|---|---|---|
| Đọc bẩn | Dirty read | Đọc được dữ liệu phiên khác **chưa** `COMMIT`, có thể bị hủy sau đó |
| Đọc không lặp lại | Non-repeatable read | Đọc cùng một dòng hai lần trong một giao dịch, được hai giá trị khác nhau |
| Dòng ma | Phantom read | Chạy cùng một điều kiện hai lần, lần sau có thêm hoặc mất dòng |
| Mất cập nhật | Lost update | Hai phiên cùng đọc rồi ghi đè, thay đổi của một phiên biến mất |
| Lệch ghi | Write skew | Hai phiên đọc cùng dữ liệu, mỗi phiên sửa một dòng khác nhau, kết quả chung vi phạm quy tắc |

---

## 3.3 Bốn mức cô lập

Chuẩn SQL định nghĩa bốn mức theo các hiện tượng được phép xảy ra:

| Mức | Đọc bẩn | Đọc không lặp lại | Dòng ma |
|---|---|---|---|
| `READ UNCOMMITTED` | Có thể | Có thể | Có thể |
| `READ COMMITTED` | Không | Có thể | Có thể |
| `REPEATABLE READ` | Không | Không | Có thể |
| `SERIALIZABLE` | Không | Không | Không |

Mức càng cao càng an toàn nhưng càng nhiều lỗi xung đột hoặc chờ khóa. Bảng chuẩn chỉ là mức **tối thiểu**, mỗi hệ có thể chặt hơn:

| Hệ | Mặc định | Ghi chú |
|---|---|---|
| H2 2.4.240 | `READ COMMITTED` | Đã kiểm chứng bằng `INFORMATION_SCHEMA.SESSIONS` |
| PostgreSQL | `READ COMMITTED` | `READ UNCOMMITTED` chạy như `READ COMMITTED` |
| MySQL InnoDB | `REPEATABLE READ` | |

Kết quả thật trên H2:

```text
[B] > SELECT ISOLATION_LEVEL FROM INFORMATION_SCHEMA.SESSIONS WHERE SESSION_ID = SESSION_ID()
ISOLATION_LEVEL
---------------
READ COMMITTED
(1 row)
```

Hầu hết hệ hiện đại dùng **MVCC**, multi-version concurrency control: khi một dòng được sửa, phiên bản cũ vẫn được giữ. Phiên đọc thấy phiên bản phù hợp với mức cô lập của nó, nên **đọc không chặn ghi, ghi không chặn đọc**. Chỉ hai phiên cùng **ghi** một dòng mới phải chờ nhau.

---

## 3.4 Đọc bẩn và READ COMMITTED

Phiên A đặt số dư về 0 nhưng chưa `COMMIT`. Kết quả thật:

```text
[A] > UPDATE account SET balance = 0 WHERE id = 1
rows affected: 1
[B] > SELECT balance FROM account WHERE id = 1
BALANCE
-------
1000
(1 row)
[B] > SET SESSION CHARACTERISTICS AS TRANSACTION ISOLATION LEVEL READ UNCOMMITTED
ok
[B] > SELECT balance FROM account WHERE id = 1
BALANCE
-------
0
(1 row)
[A] > ROLLBACK
ok
[B] > SELECT balance FROM account WHERE id = 1
BALANCE
-------
1000
(1 row)
```

Ở `READ COMMITTED` mặc định, B thấy 1000, giá trị đã xác nhận. Chuyển sang `READ UNCOMMITTED`, B thấy 0, giá trị chưa xác nhận. Rồi A `ROLLBACK`: con số 0 mà B đã đọc **chưa bao giờ tồn tại**. Nếu B dựa vào nó để từ chối một giao dịch, quyết định đó sai. Gần như không có lý do dùng `READ UNCOMMITTED`.

---

## 3.5 Đọc không lặp lại và REPEATABLE READ

Ở `READ COMMITTED`, B đọc hai lần trong **cùng một giao dịch**, giữa hai lần A sửa và xác nhận. Kết quả thật:

```text
[B] > SELECT balance FROM account WHERE id = 1
BALANCE
-------
1000
(1 row)
[A] > UPDATE account SET balance = 900 WHERE id = 1
rows affected: 1
[A] > COMMIT
ok
[B] > SELECT balance FROM account WHERE id = 1
BALANCE
-------
900
(1 row)
```

Hai lần đọc, hai giá trị. Với một báo cáo cần tổng các tài khoản khớp nhau, điều này gây sai số.

Chuyển B sang `REPEATABLE READ`, lặp lại thí nghiệm, thêm một dòng mới để thử dòng ma. Kết quả thật:

```text
[B] > SET SESSION CHARACTERISTICS AS TRANSACTION ISOLATION LEVEL REPEATABLE READ
ok
[B] > SELECT balance FROM account WHERE id = 1
BALANCE
-------
900
(1 row)
[A] > UPDATE account SET balance = 800 WHERE id = 1
rows affected: 1
[A] > COMMIT
ok
[B] > SELECT balance FROM account WHERE id = 1
BALANCE
-------
900
(1 row)
[B] > SELECT COUNT(*) FROM account
COUNT(*)
--------
2
(1 row)
[A] > INSERT INTO account VALUES (3, 'Chi', 100)
rows affected: 1
[A] > COMMIT
ok
[B] > SELECT COUNT(*) FROM account
COUNT(*)
--------
2
(1 row)
[B] > COMMIT
ok
[B] > SELECT balance FROM account WHERE id = 1
BALANCE
-------
800
(1 row)
[B] > SELECT COUNT(*) FROM account
COUNT(*)
--------
3
(1 row)
```

Trong giao dịch, B thấy một **ảnh chụp**, snapshot, cố định: vẫn 900 và vẫn 2 dòng dù A đã xác nhận thay đổi. Sau `COMMIT`, giao dịch mới của B thấy 800 và 3 dòng. Trên H2, cũng như PostgreSQL và MySQL InnoDB khi đọc thường, `REPEATABLE READ` chặn được cả dòng ma, chặt hơn mức tối thiểu của chuẩn.

---

## 3.6 Mất cập nhật

Mẫu code rất hay gặp: đọc số dư vào Java, tính số mới, ghi lại. Hai phiên cùng làm, ở `READ COMMITTED`. Kết quả thật:

```text
[A] > SELECT balance FROM account WHERE id = 1
BALANCE
-------
1000
(1 row)
[B] > SELECT balance FROM account WHERE id = 1
BALANCE
-------
1000
(1 row)
[A] > UPDATE account SET balance = 900 WHERE id = 1
rows affected: 1
[A] > COMMIT
ok
[B] > UPDATE account SET balance = 800 WHERE id = 1
rows affected: 1
[B] > COMMIT
ok
[A] > SELECT balance FROM account WHERE id = 1
BALANCE
-------
800
(1 row)
```

A rút 100, B rút 200, đúng ra còn 700. Kết quả là 800: lần rút của A **mất**. Không có lỗi nào được báo. Cách chống:

| Cách | Làm thế nào | Ở đâu |
|---|---|---|
| Cập nhật nguyên tử | `SET balance = balance - 200`, để cơ sở dữ liệu tự đọc và ghi | Ghi chú 4 |
| Khóa bi quan | `SELECT ... FOR UPDATE` rồi mới tính | Ghi chú 4 |
| Khóa lạc quan | Cột `version`, `UPDATE ... WHERE version = ?` | Ghi chú 4 |
| Mức cô lập cao hơn | `REPEATABLE READ` trên H2 và PostgreSQL | Dưới đây |

Cùng thí nghiệm, B ở `REPEATABLE READ` đọc trước khi A xác nhận. Kết quả thật:

```text
[B] > SELECT balance FROM account WHERE id = 1
BALANCE
-------
600
(1 row)
[A] > UPDATE account SET balance = balance - 1 WHERE id = 1
rows affected: 1
[A] > COMMIT
ok
[B] > UPDATE account SET balance = balance - 1 WHERE id = 1
ERROR 40001: Deadlock detected. The current transaction was rolled back. Details: "ACCOUNT"
[B] > SELECT balance FROM account WHERE id = 1
BALANCE
-------
599
(1 row)
```

H2 phát hiện B muốn sửa một dòng đã đổi sau ảnh chụp của B, nên hủy giao dịch của B với mã `40001`. Thông điệp ghi "Deadlock" nhưng mã `40001` là mã chuẩn cho **lỗi tuần tự hóa**, serialization failure. PostgreSQL ở `REPEATABLE READ` cũng báo `40001` trong tình huống này, theo tài liệu của PostgreSQL. MySQL InnoDB ở `REPEATABLE READ` thì **không** báo lỗi mà cập nhật trên giá trị mới nhất.

Ứng dụng nhận `40001` phải **chạy lại cả giao dịch** từ đầu, không chỉ câu lỗi.

---

## 3.7 Lệch ghi và SERIALIZABLE

Quy tắc: luôn phải có ít nhất một bác sĩ trực. An và Bình đang trực, cả hai cùng xin nghỉ. Mỗi phiên kiểm tra "còn hơn một người trực" rồi tắt ca của mình. Ở `REPEATABLE READ`, kết quả thật:

```text
[A] > SELECT COUNT(*) AS on_call FROM shift WHERE on_call
ON_CALL
-------
2
(1 row)
[B] > SELECT COUNT(*) AS on_call FROM shift WHERE on_call
ON_CALL
-------
2
(1 row)
[A] > UPDATE shift SET on_call = FALSE WHERE doctor = 'An'
rows affected: 1
[B] > UPDATE shift SET on_call = FALSE WHERE doctor = 'Bình'
rows affected: 1
[A] > COMMIT
ok
[B] > COMMIT
ok
> SELECT COUNT(*) AS on_call_after FROM shift WHERE on_call
ON_CALL_AFTER
-------------
0
(1 row)
```

Không còn ai trực. Hai phiên sửa **hai dòng khác nhau** nên không xung đột ghi, nhưng mỗi phiên quyết định dựa trên dữ liệu mà phiên kia đã đổi. Đây là **lệch ghi**.

Về lý thuyết, `SERIALIZABLE` đảm bảo kết quả như thể các giao dịch chạy **lần lượt**, nên chặn được lệch ghi. Theo tài liệu của PostgreSQL, `SERIALIZABLE` của nó sẽ hủy một trong hai giao dịch với mã `40001`. MySQL ở `SERIALIZABLE` biến mọi `SELECT` thành đọc có khóa chia sẻ.

Trên H2 2.4.240, lặp lại đúng thí nghiệm ở `SERIALIZABLE` vẫn cho **0** người trực, không có lỗi. Đây là ví dụ rõ nhất cho việc tên mức cô lập giống nhau nhưng hành vi mỗi hệ khác nhau. Cách chắc chắn trên mọi hệ là khóa rõ ràng các dòng đã đọc bằng `FOR UPDATE`. Kết quả thật ở `READ COMMITTED`:

```text
[A] > SELECT doctor FROM shift WHERE on_call FOR UPDATE
DOCTOR
------
An
Bình
(2 rows)
[B] > SELECT doctor FROM shift WHERE on_call FOR UPDATE
ERROR HYT00: Timeout trying to lock table "SHIFT"
[A] > UPDATE shift SET on_call = FALSE WHERE doctor = 'An'
rows affected: 1
[A] > COMMIT
ok
[B] > SELECT doctor FROM shift WHERE on_call FOR UPDATE
DOCTOR
------
Bình
(1 row)
```

B phải chờ A. Trong thí nghiệm, thời gian chờ được đặt ngắn là 1,5 giây nên B báo hết giờ, thực tế B sẽ chờ tới khi A xong. Sau khi A xác nhận, B thấy chỉ còn Bình trực và sẽ từ chối cho nghỉ.

---

## 3.8 Chọn mức nào

| Tình huống | Gợi ý |
|---|---|
| Phần lớn ứng dụng web | Giữ mặc định `READ COMMITTED`, dùng cập nhật nguyên tử, `FOR UPDATE` hoặc khóa lạc quan ở chỗ cần |
| Báo cáo cần số liệu khớp nhau trong một lần chạy | `REPEATABLE READ`, chỉ đọc |
| Quy tắc nghiệp vụ trải trên nhiều dòng, khó khóa rõ ràng | `SERIALIZABLE` trên PostgreSQL, kèm cơ chế chạy lại khi gặp `40001` |

Dù mức nào, ứng dụng nên sẵn sàng xử lý `40001` bằng cách chạy lại giao dịch, vì cả bế tắc ở ghi chú 4 cũng dùng mã này.

---

## 3.9 Câu hỏi ôn tập

1. Kể năm hiện tượng bất thường và cho ví dụ ngắn mỗi hiện tượng.
2. Bốn mức cô lập chuẩn chặn những hiện tượng nào? Mặc định của PostgreSQL và MySQL là gì?
3. MVCC là gì? Vì sao nhờ nó mà đọc không chặn ghi?
4. Viết kịch bản hai phiên gây mất cập nhật. Nêu ba cách chống.
5. Ứng dụng nên làm gì khi nhận lỗi `40001`?
6. Lệch ghi khác mất cập nhật ở đâu? Vì sao `FOR UPDATE` chặn được nó?
