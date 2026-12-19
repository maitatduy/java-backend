# 3. Kiểu chuỗi, logic và các kiểu khác

## Mục lục

1. [CHAR và VARCHAR](#31-char-và-varchar)
2. [Độ dài: ký tự và byte](#32-độ-dài-ký-tự-và-byte)
3. [Văn bản lớn](#33-văn-bản-lớn)
4. [BOOLEAN](#34-boolean)
5. [Tập giá trị cố định: ENUM và CHECK](#35-tập-giá-trị-cố-định-enum-và-check)
6. [UUID](#36-uuid)
7. [Chọn độ dài cho cột chuỗi](#37-chọn-độ-dài-cho-cột-chuỗi)
8. [Câu hỏi ôn tập](#38-câu-hỏi-ôn-tập)

---

## 3.1 CHAR và VARCHAR

| Kiểu | Lưu | Dùng cho |
|---|---|---|
| `CHAR(n)` | Luôn đủ `n` ký tự, thiếu thì thêm khoảng trắng bên phải | Mã có độ dài cố định: mã quốc gia `VN`, mã tiền tệ `VND` |
| `VARCHAR(n)` | Đúng độ dài thật, tối đa `n` | Hầu hết chuỗi: tên, email, địa chỉ |

Kết quả thật khi lưu `'ab'` vào cả hai:

```text
> SELECT '[' || c || ']' AS c, '[' || v || ']' AS v, LENGTH(c) AS lc, LENGTH(v) AS lv, c = 'ab' AS c_eq FROM txt
C       | V    | LC | LV | C_EQ
--------+------+----+----+-----
[ab   ] | [ab] | 5  | 2  | true
(1 row)
```

Cột `CHAR(5)` chứa `ab` cộng ba khoảng trắng, độ dài 5. So sánh với `'ab'` vẫn ra `true` vì khoảng trắng đệm được bỏ qua khi so sánh. Nhưng khi nối chuỗi hoặc đọc vào Java, khoảng trắng vẫn còn đó. Trừ mã độ dài cố định, dùng `VARCHAR`.

Chuỗi quá dài bị **từ chối**, không bị cắt:

```text
> INSERT INTO txt VALUES ('abcdef', 'a')
ERROR 22001: Value too long for column "C CHARACTER(5)": "'abcdef' (6)"
```

---

## 3.2 Độ dài: ký tự và byte

Trên H2, `VARCHAR(n)` giới hạn `n` **ký tự**, không phải byte. Chữ có dấu tốn nhiều byte hơn khi mã hóa UTF-8. Kết quả thật:

```text
> SELECT LENGTH('Hà Nội') AS chars, OCTET_LENGTH('Hà Nội') AS bytes
CHARS | BYTES
------+------
6     | 9
(1 row)
> INSERT INTO txt VALUES ('a', 'Hà Nội')
ERROR 22001: Value too long for column "V CHARACTER VARYING(5)": "U&'H\\00e0 N\\1ed9i' (6)"
> INSERT INTO txt VALUES ('a', 'Huế!!')
rows affected: 1
```

`Huế!!` có 5 ký tự, 7 byte, vừa với `VARCHAR(5)`. `Hà Nội` có 6 ký tự kể cả khoảng trắng, không vừa.

| Hàm | Đếm |
|---|---|
| `LENGTH`, `CHAR_LENGTH` | Ký tự |
| `OCTET_LENGTH` | Byte |

Một số hệ hoặc cấu hình cũ tính độ dài theo byte, hoặc dùng bảng mã không chứa đủ chữ tiếng Việt và biểu tượng cảm xúc. Với MySQL, chọn bảng mã `utf8mb4` khi tạo cơ sở dữ liệu.

---

## 3.3 Văn bản lớn

```sql
CREATE TABLE note (body VARCHAR, big CHARACTER LARGE OBJECT);
```

Kết quả thật khi xem giới hạn trên H2:

```text
COLUMN_NAME | DATA_TYPE              | CHARACTER_MAXIMUM_LENGTH
------------+------------------------+-------------------------
BODY        | CHARACTER VARYING      | 1000000000
BIG         | CHARACTER LARGE OBJECT | 9223372036854775807
(2 rows)
```

| Kiểu | Tên ở các hệ | Ghi chú |
|---|---|---|
| `VARCHAR` không ghi độ dài | H2, PostgreSQL chấp nhận; MySQL bắt buộc ghi độ dài | |
| `CLOB`, `CHARACTER LARGE OBJECT` | `TEXT` ở PostgreSQL và MySQL | Bài viết, mô tả dài |
| `BLOB`, `BINARY LARGE OBJECT` | `BYTEA` ở PostgreSQL | Dữ liệu nhị phân |

Ảnh và file lớn thường không lưu trong cơ sở dữ liệu. Lưu file ở kho lưu trữ file, trong bảng chỉ lưu đường dẫn hoặc khóa của file.

---

## 3.4 BOOLEAN

```sql
CREATE TABLE flag (active BOOLEAN);
INSERT INTO flag VALUES (TRUE), (FALSE), (NULL);
```

`BOOLEAN` có **ba** trạng thái: `TRUE`, `FALSE` và `NULL`. `NOT NULL` vẫn là `NULL`. Kết quả thật:

```text
> SELECT active, NOT active AS negated FROM flag
ACTIVE | NEGATED
-------+--------
true   | false
false  | true
NULL   | NULL
true   | false
true   | false
(5 rows)
```

Hai dòng cuối đến từ `INSERT INTO flag VALUES ('yes')` và `INSERT INTO flag VALUES (1)`: H2 tự chuyển `'yes'` và `1` thành `true`. Hệ khác có thể chặt hơn. Viết rõ `TRUE`, `FALSE` cho dễ đọc và dễ chuyển hệ.

Nếu cột không có ý nghĩa "chưa biết", khai báo `BOOLEAN NOT NULL DEFAULT FALSE` để tránh trạng thái thứ ba.

---

## 3.5 Tập giá trị cố định: ENUM và CHECK

Trạng thái đơn hàng chỉ nhận vài giá trị. Hai cách giới hạn trên H2. Kết quả thật:

```text
> CREATE TABLE ord (status ENUM('NEW', 'PAID', 'SHIPPED'))
ok
> INSERT INTO ord VALUES ('LOST')
ERROR 22030: Value not permitted for column "('NEW', 'PAID', 'SHIPPED')": "LOST"
> CREATE TABLE ord2 (status VARCHAR(10) CHECK (status IN ('NEW', 'PAID', 'SHIPPED')))
ok
> INSERT INTO ord2 VALUES ('LOST')
ERROR 23513: Check constraint violation: "CONSTRAINT_2: "
```

| Cách | Ưu | Nhược |
|---|---|---|
| `ENUM` | Gọn | Không chuẩn: H2, MySQL có; PostgreSQL tạo kiểu riêng. Thêm giá trị phải sửa kiểu |
| `VARCHAR` cộng `CHECK` | Chuẩn SQL, chạy mọi hệ | Dài hơn một chút |
| Bảng tra cứu cộng khóa ngoại | Thêm giá trị bằng `INSERT`, có thể thêm cột mô tả | Thêm một bảng, phần 13 |

Lời khuyên: dùng `VARCHAR` cộng `CHECK`, hoặc bảng tra cứu khi danh sách hay thay đổi. Đặt tên ràng buộc để thông báo lỗi dễ đọc hơn `CONSTRAINT_2`, phần 02.

---

## 3.6 UUID

UUID là định danh 128 bit, sinh ngẫu nhiên, gần như không thể trùng:

```sql
CREATE TABLE doc (id UUID DEFAULT RANDOM_UUID(), title VARCHAR(100));
```

Dạng chuỗi của UUID dài 36 ký tự. Kết quả thật khi đo `LENGTH(CAST(id AS VARCHAR))`: `36`.

Dùng kiểu `UUID` riêng, nếu hệ hỗ trợ, thay vì `VARCHAR(36)`: kiểu riêng lưu 16 byte thay vì 36 ký tự và so sánh nhanh hơn. Phần 11 so sánh khóa UUID với khóa số tự tăng.

---

## 3.7 Chọn độ dài cho cột chuỗi

| Cột | Gợi ý | Lý do |
|---|---|---|
| Email | `VARCHAR(254)` | Giới hạn độ dài địa chỉ email thường dùng trong thực tế |
| Họ tên | `VARCHAR(100)` | Đủ cho tên dài, chặn dữ liệu rác |
| Số điện thoại | `VARCHAR(20)` | Có thể có `+`, số 0 đầu: **không** dùng kiểu số |
| Mã quốc gia | `CHAR(2)` | Độ dài cố định |
| Mô tả sản phẩm | `CLOB` hoặc `TEXT` | Không biết trước độ dài |

Số điện thoại, mã bưu chính, số tài khoản tuy toàn chữ số nhưng **không phải số**: không cộng trừ chúng, và kiểu số làm mất số 0 ở đầu. Lưu bằng chuỗi.

---

## 3.8 Câu hỏi ôn tập

1. `CHAR(5)` lưu `'ab'` thế nào? Khi nào nên dùng `CHAR`?
2. Chuỗi quá dài so với `VARCHAR(n)` thì H2 xử lý ra sao?
3. Vì sao `'Hà Nội'` không vừa `VARCHAR(5)`? `LENGTH` và `OCTET_LENGTH` khác nhau thế nào?
4. `BOOLEAN` có mấy trạng thái? `NOT NULL` ra gì?
5. So sánh `ENUM`, `CHECK` và bảng tra cứu.
6. Vì sao không lưu số điện thoại bằng `BIGINT`?
7. Kiểu `UUID` hơn `VARCHAR(36)` ở điểm nào?
