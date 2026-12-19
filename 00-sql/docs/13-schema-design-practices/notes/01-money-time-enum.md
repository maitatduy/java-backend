# 1. Tiền, thời gian và tập giá trị cố định

## Mục lục

1. [Tiền: DECIMAL, không bao giờ DOUBLE](#11-tiền-decimal-không-bao-giờ-double)
2. [Độ chính xác và làm tròn](#12-độ-chính-xác-và-làm-tròn)
3. [Tiền tệ và đơn vị nhỏ nhất](#13-tiền-tệ-và-đơn-vị-nhỏ-nhất)
4. [Thời điểm và múi giờ](#14-thời-điểm-và-múi-giờ)
5. [Khoảng thời gian nửa mở](#15-khoảng-thời-gian-nửa-mở)
6. [Tập giá trị cố định: ba cách](#16-tập-giá-trị-cố-định-ba-cách)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Tiền: DECIMAL, không bao giờ DOUBLE

`DOUBLE` lưu số theo hệ nhị phân, không biểu diễn chính xác được 0,1. Kết quả thật:

```text
> SELECT CAST(0.1 AS DOUBLE PRECISION) + CAST(0.2 AS DOUBLE PRECISION) AS dbl, CAST(0.1 AS DECIMAL(10,2)) + CAST(0.2 AS DECIMAL(10,2)) AS dec
DBL                 | DEC
--------------------+-----
0.30000000000000004 | 0.30
(1 row)
> SELECT CAST(0.1 AS DOUBLE PRECISION) * 3 = CAST(0.3 AS DOUBLE PRECISION) AS dbl_eq, CAST(0.1 AS DECIMAL(10,2)) * 3 = 0.3 AS dec_eq
DBL_EQ | DEC_EQ
-------+-------
false  | true
(1 row)
```

Sai số nhỏ, nhưng cộng hàng triệu giao dịch, so sánh bằng, đối soát với ngân hàng đều hỏng. Quy tắc đã nêu ở phần 01 được nhắc lại vì nó quan trọng: tiền dùng `DECIMAL`, trong Java dùng `BigDecimal`, không dùng `double`.

---

## 1.2 Độ chính xác và làm tròn

`DECIMAL(p, s)`: tổng `p` chữ số, `s` chữ số sau dấu phẩy. Kết quả thật với `DECIMAL(5,2)`:

```text
> INSERT INTO price_test VALUES (1, 1234.567)
ERROR 22001: Value too long for column "AMOUNT DECIMAL(5, 2)": "1234.57 (6)"
> INSERT INTO price_test VALUES (2, 123.456)
rows affected: 1
> SELECT * FROM price_test
ID | AMOUNT
---+-------
2  | 123.46
(1 row)
```

- Phần nguyên quá dài: **lỗi**, tốt.
- Phần thập phân quá dài: **làm tròn im lặng**, 123,456 thành 123,46. Nếu ứng dụng cần làm tròn theo quy tắc riêng, hãy làm tròn trước khi ghi.

Phép chia cho kết quả nhiều chữ số. Kết quả thật:

```text
> SELECT CAST(100000 AS DECIMAL(12,2)) / 3 AS div3, ROUND(CAST(100000 AS DECIMAL(12,2)) / 3, 0) AS rounded
DIV3                         | ROUNDED
-----------------------------+--------
33333.3333333333333333333333 | 33333
(1 row)
```

Chia 100 nghìn cho ba người, mỗi người 33 333, tổng 99 999. Một đồng bị mất. Khi chia tiền, tính phần dư và gán cho một người, đừng làm tròn từng phần rồi hy vọng tổng khớp.

Chọn độ chính xác: `DECIMAL(19,4)` là lựa chọn an toàn phổ biến cho nhiều loại tiền. Với chỉ tiền Việt Nam đồng không có phần lẻ, `DECIMAL(15,0)` hoặc `BIGINT` là đủ.

---

## 1.3 Tiền tệ và đơn vị nhỏ nhất

Một số tiền không có đơn vị là vô nghĩa. Hệ thống nhiều loại tiền lưu cặp cột:

```sql
amount   DECIMAL(19,4) NOT NULL,
currency CHAR(3) NOT NULL CHECK (currency IN ('VND', 'USD', 'EUR'))
```

Mã tiền tệ theo chuẩn ISO 4217, ba chữ cái.

Cách khác là lưu **đơn vị nhỏ nhất** bằng `BIGINT`: 12,34 USD lưu là 1234 cent. Phép cộng số nguyên luôn chính xác và nhanh. Nhiều cổng thanh toán dùng cách này. Nhược điểm: mỗi loại tiền có số chữ số lẻ khác nhau, ứng dụng phải biết khi hiển thị.

---

## 1.4 Thời điểm và múi giờ

| Kiểu | Lưu gì | Dùng cho |
|---|---|---|
| `DATE` | Ngày, không giờ | Ngày sinh, ngày lễ |
| `TIMESTAMP` | Ngày giờ, **không** múi giờ | Giờ "trên đồng hồ treo tường": giờ mở cửa hàng |
| `TIMESTAMP WITH TIME ZONE` | Một **thời điểm** cụ thể trên dòng thời gian | Thời điểm đặt hàng, thanh toán, đăng nhập |

Lưu cùng lúc 9 giờ sáng giờ Việt Nam vào hai cột, rồi đổi múi giờ của phiên. Kết quả thật:

```text
> SET TIME ZONE 'Asia/Ho_Chi_Minh'
ok
> INSERT INTO ev VALUES (1, TIMESTAMP '2024-07-01 09:00:00', TIMESTAMP WITH TIME ZONE '2024-07-01 09:00:00+07:00')
rows affected: 1
> SET TIME ZONE 'UTC'
ok
> SELECT CAST(local_ts AS VARCHAR) AS local_txt, CAST(tz_ts AS VARCHAR) AS tz_txt, CAST(CAST(tz_ts AS TIMESTAMP) AS VARCHAR) AS tz_as_local FROM ev
LOCAL_TXT           | TZ_TXT                 | TZ_AS_LOCAL
--------------------+------------------------+--------------------
2024-07-01 09:00:00 | 2024-07-01 09:00:00+07 | 2024-07-01 02:00:00
(1 row)
> SET TIME ZONE 'Asia/Tokyo'
ok
> SELECT CAST(local_ts AS VARCHAR) AS local_txt, CAST(CAST(tz_ts AS TIMESTAMP) AS VARCHAR) AS tz_as_local FROM ev
LOCAL_TXT           | TZ_AS_LOCAL
--------------------+--------------------
2024-07-01 09:00:00 | 2024-07-01 11:00:00
(1 row)
```

Cột `TIMESTAMP` vẫn là "9 giờ" dù ở đâu, nên không biết đó là 9 giờ ở Hà Nội hay Tokyo. Cột có múi giờ là một thời điểm cố định: 2 giờ ở UTC, 11 giờ ở Tokyo.

Thêm một quan sát: cùng bảng đó, đọc cột `TIMESTAMP` bằng `getObject` của JDBC sau khi đổi múi giờ phiên sang UTC, công cụ thử của tài liệu này hiện ra `16:00` thay vì `09:00`. Thư viện phía Java có thể tự chuyển đổi khi múi giờ của phiên và của JVM khác nhau. Đó là thêm lý do để thống nhất múi giờ.

Quy tắc thực tế cho backend:

- Lưu thời điểm sự kiện bằng `TIMESTAMP WITH TIME ZONE`, hoặc `TIMESTAMP` nhưng **luôn là UTC** theo quy ước của cả hệ thống.
- Đặt máy chủ, JVM, cơ sở dữ liệu cùng múi giờ UTC.
- Chỉ đổi sang giờ địa phương khi **hiển thị**.
- Trong Java dùng `Instant` hoặc `OffsetDateTime` cho thời điểm, `LocalDate` cho ngày.

MySQL có kiểu `TIMESTAMP` tự đổi về UTC khi lưu và kiểu `DATETIME` không đổi. Tên giống nhưng nghĩa khác chuẩn, cần đọc tài liệu của hệ đang dùng.

---

## 1.5 Khoảng thời gian nửa mở

Đơn tháng 6 lưu thời điểm có giờ. Ba cách viết điều kiện. Kết quả thật, đơn 1 lúc 23:59:59,5 ngày 30/6, đơn 2 lúc 10:00 ngày 30/6, đơn 3 lúc 0:00 ngày 1/7:

```text
> SELECT id FROM o2 WHERE created_at BETWEEN DATE '2024-06-01' AND DATE '2024-06-30' ORDER BY id
ID
--
(0 rows)
> SELECT id FROM o2 WHERE created_at BETWEEN TIMESTAMP '2024-06-01 00:00:00' AND TIMESTAMP '2024-06-30 23:59:59' ORDER BY id
ID
--
2
(1 row)
> SELECT id FROM o2 WHERE created_at >= DATE '2024-06-01' AND created_at < DATE '2024-07-01' ORDER BY id
ID
--
1
2
(2 rows)
```

- `BETWEEN` với ngày: `DATE '2024-06-30'` là 0 giờ ngày 30, mất cả ngày 30.
- `BETWEEN ... 23:59:59`: mất đơn lúc 23:59:59,5.
- **Nửa mở** `>= đầu AND < đầu kỳ sau`: đúng, không phụ thuộc độ chính xác của giây.

Quy tắc: khoảng thời gian luôn viết dạng nửa mở. Cùng cách đó áp dụng cho bảng có hiệu lực theo thời gian, như giá áp dụng `valid_from` đến trước `valid_to`.

---

## 1.6 Tập giá trị cố định: ba cách

Trạng thái đơn hàng chỉ nhận vài giá trị. Ba cách thể hiện.

**Kiểu `ENUM`** của MySQL và H2. Kết quả thật:

```text
> CREATE TABLE st_enum (id INT PRIMARY KEY, status ENUM('NEW', 'PAID', 'SHIPPED'))
ok
> INSERT INTO st_enum VALUES (2, 'REFUNDED')
ERROR 22030: Value not permitted for column "('NEW', 'PAID', 'SHIPPED')": "REFUNDED"
```

**`VARCHAR` với `CHECK`**, chạy trên mọi hệ. Kết quả thật, chú ý chữ thường:

```text
> CREATE TABLE st_check (id INT PRIMARY KEY, status VARCHAR(20) NOT NULL CHECK (status IN ('NEW', 'PAID', 'SHIPPED')))
ok
> INSERT INTO st_check VALUES (1, 'paid')
ERROR 23513: Check constraint violation: "CONSTRAINT_AF: "
```

**Bảng tra cứu** và khóa ngoại. Kết quả thật:

```text
> INSERT INTO st_fk VALUES (3, 'REFUNDED')
ERROR 23506: Referential integrity constraint violation: "CONSTRAINT_4B: PUBLIC.ST_FK FOREIGN KEY(STATUS) REFERENCES PUBLIC.ORDER_STATUS(CODE) ('REFUNDED')"
> INSERT INTO order_status VALUES ('REFUNDED', 'Đã hoàn tiền', TRUE)
rows affected: 1
> INSERT INTO st_fk VALUES (3, 'REFUNDED')
rows affected: 1
> SELECT f.id, s.label, s.is_final FROM st_fk f JOIN order_status s ON s.code = f.status ORDER BY f.id
ID | LABEL         | IS_FINAL
---+---------------+---------
1  | Đã thanh toán | false
2  | Đã giao       | true
3  | Đã hoàn tiền  | true
(3 rows)
```

Thêm giá trị mới chỉ cần `INSERT`, không cần sửa cấu trúc bảng. Bảng tra cứu còn mang thêm thông tin như nhãn hiển thị, trạng thái cuối.

| | `ENUM` | `VARCHAR` + `CHECK` | Bảng tra cứu |
|---|---|---|---|
| Thêm giá trị | `ALTER TABLE` | Sửa ràng buộc | `INSERT` |
| Thông tin kèm theo | Không | Không | Có |
| Mọi hệ đều chạy | Không, PostgreSQL có `CREATE TYPE` riêng | Có | Có |
| Hợp với | Ít khi đổi | Ít khi đổi, đơn giản | Hay đổi, cần nhãn, cần quản trị |

Với JPA, `@Enumerated(EnumType.STRING)` lưu tên enum Java vào cột `VARCHAR`, hợp với cách thứ hai. **Đừng** dùng `EnumType.ORDINAL`: lưu số thứ tự 0, 1, 2, chèn thêm một giá trị vào giữa enum Java là mọi dữ liệu cũ sai nghĩa.

---

## 1.7 Câu hỏi ôn tập

1. Vì sao không lưu tiền bằng `DOUBLE`?
2. `DECIMAL(5,2)` xử lý thế nào khi giá trị có quá nhiều chữ số sau dấu phẩy? Quá nhiều chữ số phần nguyên?
3. Chia 100 nghìn cho ba người thế nào để tổng vẫn đúng?
4. `TIMESTAMP` và `TIMESTAMP WITH TIME ZONE` khác nhau thế nào? Nên lưu thời điểm đặt hàng bằng kiểu nào?
5. Viết điều kiện lấy đơn tháng 6 cho cột có giờ. Vì sao không dùng `BETWEEN`?
6. So sánh ba cách lưu trạng thái. Vì sao tránh `EnumType.ORDINAL`?
