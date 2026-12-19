# 4. Biểu thức và hàm

## Mục lục

1. [CASE tìm kiếm](#41-case-tìm-kiếm)
2. [CASE đơn giản và nhánh thiếu ELSE](#42-case-đơn-giản-và-nhánh-thiếu-else)
3. [Hàm chuỗi](#43-hàm-chuỗi)
4. [Hàm số](#44-hàm-số)
5. [CAST và chuyển kiểu ngầm](#45-cast-và-chuyển-kiểu-ngầm)
6. [Thứ tự xử lý logic của câu truy vấn](#46-thứ-tự-xử-lý-logic-của-câu-truy-vấn)
7. [Câu hỏi ôn tập](#47-câu-hỏi-ôn-tập)

---

## 4.1 CASE tìm kiếm

`CASE` là `if else` của SQL, trả về một giá trị:

```sql
SELECT name, price,
  CASE
    WHEN price >= 1000000 THEN 'Cao'
    WHEN price >= 300000  THEN 'Vừa'
    ELSE 'Thấp'
  END AS segment
FROM product ORDER BY price DESC;
```

Kết quả thật:

```text
NAME        | PRICE      | SEGMENT
------------+------------+--------
Màn hình 24 | 3200000.00 | Cao
Tai nghe    | 750000.00  | Vừa
Bàn phím    | 450000.00  | Vừa
Sách SQL    | 220000.00  | Thấp
Chuột       | 180000.00  | Thấp
Cáp HDMI    | 90000.00   | Thấp
(6 rows)
```

Các nhánh `WHEN` được xét **theo thứ tự**, dòng khớp nhánh đầu tiên thì dừng. Màn hình giá 3,2 triệu thỏa cả hai điều kiện nhưng chỉ nhận `Cao`. Đặt điều kiện chặt nhất lên trước.

`CASE` dùng được ở mọi chỗ cần một giá trị: `SELECT`, `WHERE`, `ORDER BY`, trong `UPDATE ... SET`, và trong hàm gộp ở phần 05.

---

## 4.2 CASE đơn giản và nhánh thiếu ELSE

Dạng đơn giản so sánh một biểu thức với nhiều giá trị:

```sql
SELECT id,
  CASE status WHEN 'NEW' THEN 'Mới' WHEN 'PAID' THEN 'Đã trả' WHEN 'SHIPPED' THEN 'Đã giao' END AS status_vi
FROM orders ORDER BY id;
```

Kết quả thật:

```text
ID  | STATUS_VI
----+----------
101 | Đã trả
102 | Đã giao
103 | Đã trả
104 | NULL
105 | Đã trả
106 | Mới
(6 rows)
```

Đơn `104` có trạng thái `CANCELLED`, không khớp nhánh nào, và không có `ELSE`, nên ra `NULL`. Không có lỗi nào báo bạn quên một trạng thái. Luôn viết `ELSE`, kể cả `ELSE 'Không rõ'`, để thấy ngay khi có giá trị ngoài dự kiến.

`CASE status WHEN NULL THEN ...` không bao giờ khớp, vì dạng đơn giản dùng `=`. Muốn bắt `NULL`, dùng dạng tìm kiếm: `CASE WHEN status IS NULL THEN ...`.

---

## 4.3 Hàm chuỗi

Kết quả thật:

```text
> SELECT UPPER(name) AS up, LOWER(email) AS low, LENGTH(name) AS len, SUBSTRING(email, 1, POSITION('@' IN email) - 1) AS local_part FROM customer WHERE id <= 2
UP   | LOW              | LEN | LOCAL_PART
-----+------------------+-----+-----------
AN   | an@example.com   | 2   | an
BÌNH | binh@example.com | 4   | binh
(2 rows)
> SELECT TRIM('  xin chào  ') AS t, '[' || LTRIM('  a') || ']' AS lt, REPLACE('2024-06-01', '-', '/') AS r, LPAD('7', 4, '0') AS padded, LEFT('Bàn phím', 3) AS l, RIGHT('Bàn phím', 4) AS rt
T        | LT  | R          | PADDED | L   | RT
---------+-----+------------+--------+-----+-----
xin chào | [a] | 2024/06/01 | 0007   | Bàn | phím
(1 row)
```

| Hàm | Tác dụng |
|---|---|
| `UPPER`, `LOWER` | Đổi hoa thường, đúng cả chữ có dấu: `BÌNH` |
| `LENGTH` | Số ký tự |
| `SUBSTRING(s, từ, độ_dài)` | Cắt chuỗi, vị trí đếm từ 1 |
| `POSITION(x IN s)` | Vị trí đầu tiên của `x`, 0 nếu không có |
| `TRIM`, `LTRIM`, `RTRIM` | Bỏ khoảng trắng hai đầu, đầu trái, đầu phải |
| `REPLACE(s, cũ, mới)` | Thay mọi lần xuất hiện |
| `LPAD(s, n, c)` | Đệm bên trái cho đủ `n` ký tự |
| `LEFT`, `RIGHT` | Lấy `n` ký tự đầu hoặc cuối |
| `\|\|`, `CONCAT` | Nối chuỗi, khác nhau khi gặp `NULL` |

Vị trí trong chuỗi SQL đếm từ **1**, khác Java đếm từ 0.

---

## 4.4 Hàm số

Kết quả thật:

```text
> SELECT GREATEST(3, 7, 5) AS g, LEAST(3, 7, 5) AS l, ABS(-4) AS a, MOD(17, 5) AS m, POWER(2, 10) AS p
G | L | A | M | P
--+---+---+---+-------
7 | 3 | 4 | 2 | 1024.0
(1 row)
```

`GREATEST` và `LEAST` chọn giá trị lớn nhất, nhỏ nhất **trong một dòng**, khác với `MAX` và `MIN` chọn trên nhiều dòng ở phần 05. `POWER` trả số thực. Các hàm làm tròn `ROUND`, `TRUNC`, `CEIL`, `FLOOR` đã học ở phần 01.

---

## 4.5 CAST và chuyển kiểu ngầm

Kết quả thật:

```text
> SELECT CAST('123' AS INT) + 1 AS n, CAST(45.67 AS INT) AS truncated, CAST(DATE '2024-06-01' AS VARCHAR) AS s, CAST('2024-06-01' AS DATE) + 1 AS d
N   | TRUNCATED | S          | D
----+-----------+------------+-----------
124 | 46        | 2024-06-01 | 2024-06-02
(1 row)
> SELECT CAST('abc' AS INT)
ERROR 22018: Data conversion error converting "abc"
```

Cột tên `TRUNCATED` nhưng giá trị là `46`: H2 **làm tròn** khi ép số thập phân sang số nguyên. Các hệ khác có thể cắt bỏ phần lẻ. Muốn chắc chắn, gọi rõ `ROUND`, `TRUNC` hoặc `FLOOR` trước khi `CAST`.

H2 cũng tự chuyển kiểu khi hai vế khác kiểu:

```text
> SELECT '10' + 5 AS implicit
IMPLICIT
--------
15
(1 row)
```

Chuyển kiểu ngầm tiện nhưng nguy hiểm: so sánh cột chuỗi với số, hoặc bọc cột trong `CAST` để so với chuỗi như `CAST(price AS VARCHAR) LIKE '1%'`, làm hệ quản trị phải chuyển kiểu **từng dòng** và không dùng được chỉ mục trên cột đó. Viết hằng số đúng kiểu của cột.

---

## 4.6 Thứ tự xử lý logic của câu truy vấn

Câu truy vấn được **viết** theo một thứ tự nhưng được **xử lý** theo thứ tự khác:

```text
Thứ tự viết          Thứ tự xử lý logic
1. SELECT            1. FROM, JOIN     lấy và nối bảng
2. FROM              2. WHERE          lọc dòng
3. WHERE             3. GROUP BY       gom nhóm, phần 05
4. GROUP BY          4. HAVING         lọc nhóm, phần 05
5. HAVING            5. SELECT         tính biểu thức, đặt bí danh
6. ORDER BY          6. DISTINCT       bỏ trùng
7. FETCH, LIMIT      7. ORDER BY       sắp xếp
                     8. FETCH, LIMIT   cắt số dòng
```

Thứ tự này giải thích nhiều hiện tượng:

| Hiện tượng | Giải thích |
|---|---|
| Bí danh không dùng được trong `WHERE` | `WHERE` chạy trước `SELECT` |
| Bí danh dùng được trong `ORDER BY` | `ORDER BY` chạy sau `SELECT` |
| `FETCH FIRST` không có `ORDER BY` cho kết quả tùy ý | Cắt trên tập chưa sắp xếp |
| Không lọc được theo `COUNT(*)` trong `WHERE` | `WHERE` chạy trước `GROUP BY`, phải dùng `HAVING` |

Đây là thứ tự **logic**, mô tả ý nghĩa của câu truy vấn. Bộ tối ưu được phép chạy theo cách khác miễn là cho cùng kết quả, ví dụ dùng chỉ mục để lấy dòng đã sắp sẵn.

---

## 4.7 Câu hỏi ôn tập

1. Các nhánh `WHEN` được xét theo thứ tự nào? Hệ quả khi hai điều kiện cùng đúng?
2. `CASE` thiếu `ELSE` và không khớp nhánh nào thì trả gì?
3. Vì sao `CASE status WHEN NULL` không bao giờ khớp?
4. Tách phần trước `@` của email bằng `SUBSTRING` và `POSITION`.
5. `GREATEST` khác `MAX` thế nào?
6. `CAST(45.67 AS INT)` trên H2 ra gì? Vì sao nên làm tròn tường minh?
7. Viết thứ tự xử lý logic của câu truy vấn. Dùng nó để giải thích vì sao bí danh không dùng được trong `WHERE`.
