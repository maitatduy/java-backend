# 2. Kiểu số

## Mục lục

1. [Bảng kiểu số](#21-bảng-kiểu-số)
2. [Số nguyên và tràn số](#22-số-nguyên-và-tràn-số)
3. [Chia nguyên và chia cho 0](#23-chia-nguyên-và-chia-cho-0)
4. [DECIMAL: số chính xác](#24-decimal-số-chính-xác)
5. [Số thực dấu phẩy động](#25-số-thực-dấu-phẩy-động)
6. [Các hàm làm tròn](#26-các-hàm-làm-tròn)
7. [Cột tự tăng và sequence](#27-cột-tự-tăng-và-sequence)
8. [Câu hỏi ôn tập](#28-câu-hỏi-ôn-tập)

---

## 2.1 Bảng kiểu số

| Kiểu | Kích thước | Phạm vi, độ chính xác | Dùng cho |
|---|---|---|---|
| `SMALLINT` | 2 byte | -32768 tới 32767 | Số nhỏ: tuổi, số lượng ít |
| `INT`, `INTEGER` | 4 byte | Khoảng ±2,1 tỷ | Khóa chính bảng vừa, số lượng |
| `BIGINT` | 8 byte | Khoảng ±9,2 tỷ tỷ | Khóa chính bảng lớn, bộ đếm |
| `DECIMAL(p,s)`, `NUMERIC(p,s)` | Thay đổi | Chính xác tuyệt đối, `p` chữ số, `s` chữ số thập phân | Tiền, số đo cần chính xác |
| `REAL` | 4 byte | Xấp xỉ, khoảng 7 chữ số | Đo đạc khoa học, hiếm dùng |
| `DOUBLE PRECISION` | 8 byte | Xấp xỉ, khoảng 15 chữ số | Tọa độ, đại lượng vật lý |

Quy tắc chọn: đếm thì dùng số nguyên, tiền thì dùng `DECIMAL`, đo đạc thì có thể dùng `DOUBLE PRECISION`.

---

## 2.2 Số nguyên và tràn số

Giá trị vượt phạm vi bị **từ chối**, không bị cắt hay quay vòng như kiểu `int` trong Java. Kết quả thật:

```text
> INSERT INTO nums VALUES (32767, 2147483647, 9223372036854775807)
rows affected: 1
> INSERT INTO nums VALUES (32768, 0, 0)
ERROR 22004: Numeric value out of range: "32768" in column "S"
> INSERT INTO nums VALUES (0, 2147483648, 0)
ERROR 22004: Numeric value out of range: "2147483648" in column "I"
```

Phép tính trên cột `INT` cũng có thể tràn. Cột `i` đang chứa giá trị lớn nhất của `INT`:

```text
> SELECT i + 1 AS overflow FROM nums
ERROR 22003: Numeric value out of range: "2147483648"
> SELECT CAST(i AS BIGINT) + 1 AS ok FROM nums
OK
----------
2147483648
(1 row)
```

Khi tính tổng hoặc nhân các cột số nguyên lớn, ép sang `BIGINT` hoặc `DECIMAL` trước. Khóa chính của bảng có thể vượt hai tỷ dòng trong đời sản phẩm nên dùng `BIGINT` ngay từ đầu, vì đổi kiểu khóa chính về sau rất tốn kém.

---

## 2.3 Chia nguyên và chia cho 0

Chia hai số nguyên cho kết quả **nguyên**, phần lẻ bị bỏ. Kết quả thật:

```text
> SELECT 7 / 2 AS int_div, 7 % 2 AS modulo, 7 / 2.0 AS dec_div, CAST(7 AS DECIMAL(10,2)) / 2 AS cast_div
INT_DIV | MODULO | DEC_DIV | CAST_DIV
--------+--------+---------+-------------------------
3       | 1      | 3.500   | 3.5000000000000000000000
(1 row)
```

Lỗi thường gặp: tính tỷ lệ `so_don_huy / tong_so_don` ra 0 vì cả hai là số nguyên. Nhân với `1.0` hoặc `CAST` sang `DECIMAL` trước khi chia.

Chia cho 0 là lỗi, không ra vô cực:

```text
> SELECT 1 / 0
ERROR 22012: Division by zero: "1"
```

Khi mẫu số có thể bằng 0, dùng `NULLIF(mau_so, 0)` để biến 0 thành `NULL`, phép chia sẽ ra `NULL` thay vì lỗi. Phần 04 học `NULLIF`.

---

## 2.4 DECIMAL: số chính xác

`DECIMAL(p,s)`: tổng cộng `p` chữ số, trong đó `s` chữ số sau dấu phẩy. `DECIMAL(5,2)` chứa được từ -999.99 tới 999.99. Kết quả thật:

```text
> INSERT INTO price VALUES (123.456)
rows affected: 1
> INSERT INTO price VALUES (123.455)
rows affected: 1
> INSERT INTO price VALUES (9999.5)
ERROR 22001: Value too long for column "P DECIMAL(5, 2)": "9999.50 (6)"
> SELECT p FROM price
P
------
123.46
123.46
(2 rows)
```

| Tình huống | Hành vi trên H2 |
|---|---|
| Thừa chữ số **thập phân** | Làm tròn, `123.455` thành `123.46` |
| Thừa chữ số **phần nguyên** | Báo lỗi |

Làm tròn âm thầm là chỗ nguy hiểm: không có lỗi nào báo bạn mất dữ liệu. Chọn `s` đủ cho nghiệp vụ. Tiền đồng Việt Nam thường không cần số lẻ, tiền đô la cần 2, tỷ giá hay đơn giá nhỏ có thể cần 4 tới 6.

---

## 2.5 Số thực dấu phẩy động

`REAL` và `DOUBLE PRECISION` lưu số theo hệ nhị phân, nhiều số thập phân như `0.1` không biểu diễn chính xác được. Kết quả thật:

```text
> SELECT CAST(0.1 AS DOUBLE PRECISION) + CAST(0.2 AS DOUBLE PRECISION) AS d, CAST(0.1 AS DECIMAL(10,2)) + CAST(0.2 AS DECIMAL(10,2)) AS m
D                   | M
--------------------+-----
0.30000000000000004 | 0.30
(1 row)
```

Đây là cùng hiện tượng với `0.1 + 0.2` của `double` trong Java. Với tiền, sai số nhỏ cộng dồn qua hàng triệu giao dịch thành chênh lệch thật, và phép so sánh bằng `=` có thể sai.

Lưu ý: trên H2, hàm `SUM` cộng cột `DOUBLE PRECISION` theo cách chính xác hơn nên tổng 1000 lần `0.1` ra đúng `1E+2`. Đừng dựa vào điều đó: phép cộng thông thường và các hệ khác vẫn lộ sai số. Tiền luôn dùng `DECIMAL`.

---

## 2.6 Các hàm làm tròn

Kết quả thật:

```text
> SELECT ROUND(2.5) AS r1, ROUND(-2.5) AS r2, ROUND(1234.5678, 2) AS r3, ROUND(1234.5678, -2) AS r4, TRUNC(1234.5678, 2) AS t1, CEIL(1.2) AS c, FLOOR(-1.2) AS f
R1 | R2 | R3      | R4   | T1      | C | F
---+----+---------+------+---------+---+---
3  | -3 | 1234.57 | 1200 | 1234.56 | 2 | -2
(1 row)
```

| Hàm | Ý nghĩa |
|---|---|
| `ROUND(x, n)` | Làm tròn tới `n` chữ số sau dấu phẩy. `.5` làm tròn ra xa số 0 trên H2 |
| `ROUND(x, -2)` | `n` âm: làm tròn tới hàng trăm |
| `TRUNC(x, n)` | Cắt bỏ, không làm tròn |
| `CEIL(x)` | Số nguyên nhỏ nhất lớn hơn hoặc bằng `x` |
| `FLOOR(x)` | Số nguyên lớn nhất nhỏ hơn hoặc bằng `x`: `FLOOR(-1.2)` là `-2` |

Quy tắc làm tròn `.5` có thể khác nhau giữa các hệ và giữa `DECIMAL` với `DOUBLE PRECISION`. Với tiền, quy định làm tròn là quy định nghiệp vụ: ghi rõ và test.

---

## 2.7 Cột tự tăng và sequence

Chuẩn SQL dùng **cột identity** để hệ quản trị tự sinh khóa:

```sql
CREATE TABLE account (
  id    BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  owner VARCHAR(20)
);
```

Kết quả thật:

```text
> INSERT INTO account (owner) VALUES ('An'), ('Bình')
rows affected: 2
> INSERT INTO account (id, owner) VALUES (10, 'Chi')
ERROR 90154: Generated column "PUBLIC.ACCOUNT.ID" cannot be assigned
> DELETE FROM account WHERE id = 2
rows affected: 1
> INSERT INTO account (owner) VALUES ('Dũng')
rows affected: 1
> SELECT * FROM account
ID | OWNER
---+------
1  | An
3  | Dũng
(2 rows)
```

Ba điều rút ra:

1. `GENERATED ALWAYS` cấm tự gán giá trị.
2. Số đã cấp **không được dùng lại**: xóa `id = 2` thì dòng mới nhận `3`.
3. Khóa tự sinh **có lỗ hổng**. Đừng dùng nó làm số hóa đơn liên tục theo luật.

`GENERATED BY DEFAULT` cho phép tự gán, nhưng bộ đếm không biết giá trị bạn đã gán:

```text
> INSERT INTO ticket (id, code) VALUES (1, 'A')
rows affected: 1
> INSERT INTO ticket (code) VALUES ('B')
ERROR 23505: Unique index or primary key violation: "PUBLIC.CONSTRAINT_9 PRIMARY KEY ON PUBLIC.TICKET(ID) ( /* key:1 */ 1, 'A')"
```

Bộ đếm sinh `1`, trùng với dòng đã gán tay. Lỗi này hay gặp khi nạp dữ liệu mẫu có sẵn `id` rồi để ứng dụng tự sinh tiếp.

**Sequence** là bộ đếm độc lập với bảng, dùng chung được cho nhiều bảng:

```text
> CREATE SEQUENCE invoice_seq START WITH 1000 INCREMENT BY 10
ok
> SELECT NEXT VALUE FOR invoice_seq AS a, NEXT VALUE FOR invoice_seq AS b
A    | B
-----+-----
1000 | 1000
(1 row)
> SELECT NEXT VALUE FOR invoice_seq AS c
C
----
1010
(1 row)
```

Gọi `NEXT VALUE FOR` hai lần **trong cùng một dòng** cho cùng giá trị, đúng theo chuẩn SQL.

| Hệ | Cách tự tăng thường dùng |
|---|---|
| Chuẩn SQL, H2, PostgreSQL | `GENERATED ... AS IDENTITY` |
| MySQL | `AUTO_INCREMENT` |
| PostgreSQL bản cũ | `SERIAL` |

---

## 2.8 Câu hỏi ôn tập

1. Chọn kiểu nào cho: số lượng tồn kho, giá tiền, khóa chính của bảng nhật ký lớn, nhiệt độ?
2. Giá trị vượt phạm vi `INT` khi `INSERT` thì sao? Khi tính `i + 1` thì sao?
3. Vì sao `5 / 2` ra `2`? Sửa thế nào để ra `2.5`?
4. `DECIMAL(5,2)` nhận `123.456` và `9999.5` khác nhau thế nào?
5. Vì sao không dùng `DOUBLE PRECISION` cho tiền?
6. `GENERATED ALWAYS` và `GENERATED BY DEFAULT` khác nhau thế nào? Lỗi nào hay gặp với cái sau?
7. Vì sao khóa tự sinh có lỗ hổng, và vì sao điều đó không sao?
