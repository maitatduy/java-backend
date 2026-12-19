# 1. SELECT và WHERE

## Mục lục

1. [Chọn cột và biểu thức](#11-chọn-cột-và-biểu-thức)
2. [Bí danh](#12-bí-danh)
3. [DISTINCT](#13-distinct)
4. [Toán tử so sánh](#14-toán-tử-so-sánh)
5. [AND, OR và dấu ngoặc](#15-and-or-và-dấu-ngoặc)
6. [IN và BETWEEN](#16-in-và-between)
7. [LIKE](#17-like)
8. [Câu hỏi ôn tập](#18-câu-hỏi-ôn-tập)

---

## 1.1 Chọn cột và biểu thức

Sau `SELECT` có thể là cột, hằng số hoặc biểu thức tính từ cột. Kết quả thật trên bộ dữ liệu mẫu:

```sql
SELECT name, price, price * 0.9 AS sale_price, stock * price AS stock_value
FROM product WHERE id <= 3;
```

```text
NAME        | PRICE      | SALE_PRICE  | STOCK_VALUE
------------+------------+-------------+------------
Bàn phím    | 450000.00  | 405000.000  | 13500000.00
Chuột       | 180000.00  | 162000.000  | 9000000.00
Màn hình 24 | 3200000.00 | 2880000.000 | 32000000.00
(3 rows)
```

`price * 0.9` có 3 chữ số thập phân: phép nhân `DECIMAL` cộng số chữ số thập phân của hai vế, 2 của `price` và 1 của `0.9`. Làm tròn bằng `ROUND` khi cần hiển thị tiền.

Biểu thức chỉ tính để trả về, **không** sửa dữ liệu trong bảng.

---

## 1.2 Bí danh

`AS` đặt tên cho cột kết quả: `price * 0.9 AS sale_price`. Bí danh dùng được trong `ORDER BY`, nhưng **không** dùng được trong `WHERE` của cùng câu truy vấn. Kết quả thật:

```text
> SELECT name, price, price * 0.9 AS sale FROM product WHERE sale > 500000
ERROR 42S22: Column "SALE" not found
```

Lý do: về mặt logic, `WHERE` được xử lý **trước** `SELECT`, nên lúc lọc dòng thì bí danh chưa tồn tại. Phải viết lại biểu thức: `WHERE price * 0.9 > 500000`. Ghi chú 4 trình bày đầy đủ thứ tự xử lý.

Bảng cũng có bí danh: `FROM product p`, rồi dùng `p.name`. Bí danh bảng bắt buộc khi nối một bảng với chính nó, phần 06.

---

## 1.3 DISTINCT

`DISTINCT` loại các dòng kết quả trùng nhau. Kết quả thật:

```text
> SELECT DISTINCT city FROM customer
CITY
-------
NULL
Huế
Hà Nội
Đà Nẵng
(4 rows)
```

Năm khách hàng, hai người ở Hà Nội, còn bốn giá trị khác nhau. `NULL` được tính là một giá trị trong `DISTINCT`.

`DISTINCT` áp dụng cho **cả dòng**, không cho từng cột:

```text
> SELECT DISTINCT status, customer_id FROM orders ORDER BY customer_id
STATUS    | CUSTOMER_ID
----------+------------
NEW       | 1
PAID      | 1
SHIPPED   | 1
PAID      | 2
CANCELLED | 3
PAID      | 4
(6 rows)
```

Thấy `DISTINCT` trong một truy vấn có `JOIN` thường là dấu hiệu nối sai làm nhân dòng. Đừng dùng `DISTINCT` để che lỗi, phần 06.

---

## 1.4 Toán tử so sánh

| Toán tử | Nghĩa |
|---|---|
| `=` | Bằng, chỉ một dấu bằng |
| `<>` hoặc `!=` | Khác. `<>` là chuẩn |
| `<`, `<=`, `>`, `>=` | So sánh số, chuỗi, ngày |
| `IS NULL`, `IS NOT NULL` | Kiểm tra rỗng, ghi chú 2 |
| `NOT` | Phủ định một điều kiện |

So sánh chuỗi theo thứ tự của bảng mã hoặc quy tắc so sánh của cơ sở dữ liệu, xem ghi chú 3.

---

## 1.5 AND, OR và dấu ngoặc

Tìm sản phẩm thuộc danh mục 2 hoặc 3 và có giá trên 1 triệu. Kết quả thật khi quên ngoặc:

```text
> SELECT name FROM product WHERE category_id = 2 OR category_id = 3 AND price > 1000000
NAME
-----------
Bàn phím
Chuột
Màn hình 24
Tai nghe
(4 rows)
> SELECT name FROM product WHERE (category_id = 2 OR category_id = 3) AND price > 1000000
NAME
-----------
Màn hình 24
(1 row)
```

`AND` có độ ưu tiên **cao hơn** `OR`, giống phép nhân và phép cộng. Câu đầu được hiểu là `category_id = 2 OR (category_id = 3 AND price > 1000000)`: mọi phụ kiện đều lọt qua dù rẻ. Không có lỗi nào báo, chỉ có kết quả sai.

Quy tắc: câu nào trộn `AND` và `OR` thì luôn ghi ngoặc.

---

## 1.6 IN và BETWEEN

`IN` thay cho chuỗi `OR` trên cùng một cột:

```sql
SELECT name FROM product WHERE category_id IN (2, 3) AND price > 1000000;
```

Kết quả thật: `Màn hình 24`, giống câu có ngoặc ở trên. `IN` vừa ngắn vừa tránh được lỗi ưu tiên toán tử.

`BETWEEN a AND b` bao gồm **cả hai đầu**:

```text
> SELECT name, price FROM product WHERE price BETWEEN 180000 AND 450000 ORDER BY price
NAME     | PRICE
---------+----------
Chuột    | 180000.00
Sách SQL | 220000.00
Bàn phím | 450000.00
(3 rows)
```

Chuột giá đúng 180000 và bàn phím giá đúng 450000 đều có mặt. Với ngày giờ, `BETWEEN` dễ bỏ sót dòng, xem phần 01. Dùng `>=` và `<` cho khoảng thời gian.

---

## 1.7 LIKE

| Ký tự đại diện | Khớp | Ví dụ |
|---|---|---|
| `%` | Không hoặc nhiều ký tự bất kỳ | `'M%'`: bắt đầu bằng M |
| `_` | Đúng một ký tự | `'___@%'`: ba ký tự rồi `@` |

Kết quả thật:

```text
> SELECT email FROM customer WHERE email LIKE '___@%'
EMAIL
---------------
chi@example.com
(1 row)
```

`LIKE` phân biệt hoa thường trên H2. `'%h%'` trả 5 sản phẩm, bỏ sót `Cáp HDMI` vì chữ `H` viết hoa. Hai cách không phân biệt hoa thường:

```text
> SELECT name FROM product WHERE LOWER(name) LIKE '%h%'
... 6 rows, có Cáp HDMI
> SELECT name FROM product WHERE name ILIKE 'c%'
NAME
--------
Chuột
Cáp HDMI
(2 rows)
```

`ILIKE` có trên H2 và PostgreSQL, không phải chuẩn.

Tìm đúng ký tự `%` hoặc `_` thì cần ký tự thoát. Bảng có các giá trị `50%`, `500`, `a_b`, `axb`. Kết quả thật:

```text
> SELECT c FROM code WHERE c LIKE '50%'
50%
500
> SELECT c FROM code WHERE c LIKE '50!%' ESCAPE '!'
50%
> SELECT c FROM code WHERE c LIKE 'a_b'
a_b
axb
> SELECT c FROM code WHERE c LIKE 'a!_b' ESCAPE '!'
a_b
```

Khi chuỗi tìm kiếm đến từ người dùng, phải thoát `%` và `_` trong đó, nếu không người dùng gõ `%` sẽ khớp mọi thứ. Mẫu bắt đầu bằng `%` như `'%abc'` cũng không dùng được chỉ mục, phần 09.

---

## 1.8 Câu hỏi ôn tập

1. Vì sao bí danh dùng được trong `ORDER BY` mà không dùng được trong `WHERE`?
2. `DISTINCT` áp dụng cho một cột hay cả dòng? `NULL` có được tính không?
3. `a = 1 OR b = 2 AND c = 3` được hiểu thế nào? Viết lại cho rõ.
4. `BETWEEN 10 AND 20` có bao gồm 10 và 20 không?
5. Viết `LIKE` tìm email có đúng 3 ký tự trước `@`.
6. Tìm chuỗi chứa đúng ký tự `%` thế nào?
7. Hai cách tìm kiếm không phân biệt hoa thường trên H2?
