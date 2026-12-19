# 1. Hàm cửa sổ cơ bản

## Mục lục

1. [Gộp mà không mất dòng](#11-gộp-mà-không-mất-dòng)
2. [OVER rỗng: cả bảng là một cửa sổ](#12-over-rỗng-cả-bảng-là-một-cửa-sổ)
3. [PARTITION BY](#13-partition-by)
4. [So sánh với GROUP BY](#14-so-sánh-với-group-by)
5. [Tỷ lệ trên tổng](#15-tỷ-lệ-trên-tổng)
6. [Hàm cửa sổ chạy sau WHERE](#16-hàm-cửa-sổ-chạy-sau-where)
7. [Đặt tên cửa sổ với WINDOW](#17-đặt-tên-cửa-sổ-với-window)
8. [Câu hỏi ôn tập](#18-câu-hỏi-ôn-tập)

---

## 1.1 Gộp mà không mất dòng

Ở phần 05, hàm gộp với `GROUP BY` biến nhiều dòng thành một: có số trung bình của danh mục nhưng mất từng sản phẩm. Muốn hiển thị **từng sản phẩm cạnh trung bình danh mục của nó**, phải nối kết quả gộp trở lại bảng gốc.

**Hàm cửa sổ**, window function, làm việc đó trong một bước: tính trên một nhóm dòng liên quan, gọi là **cửa sổ**, nhưng **giữ nguyên mọi dòng**.

```text
GROUP BY category_id                 AVG(price) OVER (PARTITION BY category_id)
category | avg                       name     | price  | avg
2        | 460000                    Tai nghe | 750000 | 460000
3        | 3200000                   Bàn phím | 450000 | 460000
...                                  Chuột    | 180000 | 460000
4 dòng                               ...      6 dòng
```

Cú pháp: `hàm(...) OVER (PARTITION BY ... ORDER BY ... khung)`. Cả ba phần trong `OVER` đều không bắt buộc.

---

## 1.2 OVER rỗng: cả bảng là một cửa sổ

Kết quả thật:

```text
> SELECT name, category_id, price, COUNT(*) OVER () AS total_products, SUM(price) OVER () AS total_price FROM product ORDER BY id
NAME        | CATEGORY_ID | PRICE      | TOTAL_PRODUCTS | TOTAL_PRICE
------------+-------------+------------+----------------+------------
Bàn phím    | 2           | 450000.00  | 6              | 4890000.00
Chuột       | 2           | 180000.00  | 6              | 4890000.00
Màn hình 24 | 3           | 3200000.00 | 6              | 4890000.00
Tai nghe    | 2           | 750000.00  | 6              | 4890000.00
Sách SQL    | 4           | 220000.00  | 6              | 4890000.00
Cáp HDMI    | NULL        | 90000.00   | 6              | 4890000.00
(6 rows)
```

`OVER ()` nghĩa là cửa sổ của mỗi dòng là **toàn bộ** kết quả. Mọi hàm gộp quen thuộc `COUNT`, `SUM`, `AVG`, `MIN`, `MAX` đều dùng được như hàm cửa sổ khi thêm `OVER`. Lưu ý `SELECT name, SUM(price) FROM product` bị từ chối ở phần 05, còn `SELECT name, SUM(price) OVER ()` thì hợp lệ.

---

## 1.3 PARTITION BY

`PARTITION BY` chia các dòng thành nhiều cửa sổ, mỗi dòng chỉ nhìn thấy những dòng **cùng nhóm** với nó. Kết quả thật:

```text
> SELECT name, category_id, price, ROUND(AVG(price) OVER (PARTITION BY category_id), 0) AS cat_avg, price - AVG(price) OVER (PARTITION BY category_id) AS diff FROM product ORDER BY category_id NULLS LAST, price DESC
NAME        | CATEGORY_ID | PRICE      | CAT_AVG | DIFF
------------+-------------+------------+---------+---------------------
Tai nghe    | 2           | 750000.00  | 460000  | 290000.000000000000
Bàn phím    | 2           | 450000.00  | 460000  | -10000.000000000000
Chuột       | 2           | 180000.00  | 460000  | -280000.000000000000
Màn hình 24 | 3           | 3200000.00 | 3200000 | 0E-12
Sách SQL    | 4           | 220000.00  | 220000  | 0E-12
Cáp HDMI    | NULL        | 90000.00   | 90000   | 0E-12
(6 rows)
```

Giống `GROUP BY`, các dòng `NULL` thành một cửa sổ riêng. Cột `diff` cho thấy hàm cửa sổ dùng được trong biểu thức. `0E-12` là cách H2 hiển thị số 0 với 12 chữ số thập phân, bọc `ROUND` để hiển thị gọn.

---

## 1.4 So sánh với GROUP BY

Cùng con số trung bình, kết quả thật bằng `GROUP BY`:

```text
> SELECT category_id, ROUND(AVG(price), 0) AS cat_avg FROM product GROUP BY category_id ORDER BY category_id NULLS LAST
CATEGORY_ID | CAT_AVG
------------+--------
2           | 460000
3           | 3200000
4           | 220000
NULL        | 90000
(4 rows)
```

| | `GROUP BY` | Hàm cửa sổ |
|---|---|---|
| Số dòng kết quả | Một dòng mỗi nhóm | Giữ nguyên số dòng |
| Cột thường trong `SELECT` | Chỉ cột trong `GROUP BY` | Mọi cột |
| Câu hỏi điển hình | Mỗi nhóm có bao nhiêu? | Dòng này so với nhóm của nó thế nào? |

---

## 1.5 Tỷ lệ trên tổng

Mỗi sản phẩm chiếm bao nhiêu phần trăm tổng giá. Kết quả thật:

```text
> SELECT name, price, ROUND(100.0 * price / SUM(price) OVER (), 1) AS pct FROM product ORDER BY price DESC
NAME        | PRICE      | PCT
------------+------------+-----
Màn hình 24 | 3200000.00 | 65.4
Tai nghe    | 750000.00  | 15.3
Bàn phím    | 450000.00  | 9.2
Sách SQL    | 220000.00  | 4.5
Chuột       | 180000.00  | 3.7
Cáp HDMI    | 90000.00   | 1.8
(6 rows)
```

Không có hàm cửa sổ, phải tính tổng bằng truy vấn con vô hướng ở phần 07. Đổi `OVER ()` thành `OVER (PARTITION BY category_id)` là có tỷ lệ trong danh mục.

---

## 1.6 Hàm cửa sổ chạy sau WHERE

Hàm cửa sổ được tính ở bước `SELECT`, **sau** `WHERE`, `GROUP BY` và `HAVING`:

```text
FROM -> WHERE -> GROUP BY -> HAVING -> SELECT, hàm cửa sổ -> DISTINCT -> ORDER BY -> FETCH
```

Hai hệ quả.

**Thứ nhất**, `WHERE` lọc trước thì cửa sổ chỉ thấy những dòng còn lại. Kết quả thật:

```text
> SELECT name, SUM(price) OVER () AS s FROM product WHERE category_id = 2 ORDER BY id
NAME     | S
---------+-----------
Bàn phím | 1380000.00
Chuột    | 1380000.00
Tai nghe | 1380000.00
(3 rows)
```

Tổng là của ba phụ kiện, không phải 4.890.000 của cả bảng.

**Thứ hai**, không lọc được theo hàm cửa sổ trong `WHERE`. Chuẩn SQL cấm điều này, PostgreSQL báo lỗi. H2 thì **không báo lỗi** mà trả kết quả sai. Kết quả thật:

```text
> SELECT name, price FROM product WHERE price > AVG(price) OVER ()
NAME | PRICE
-----+------
(0 rows)
```

Màn hình 24 rõ ràng đắt hơn trung bình 815 nghìn, nhưng không có trong kết quả. Cách đúng là tính cửa sổ trong bảng dẫn xuất hoặc CTE, rồi lọc ở câu ngoài. Kết quả thật:

```text
> SELECT * FROM (SELECT name, price, AVG(price) OVER () AS avg_all FROM product) t WHERE price > avg_all
NAME        | PRICE      | AVG_ALL
------------+------------+--------------------
Màn hình 24 | 3200000.00 | 815000.000000000000
(1 row)
```

Đây là mẫu câu gặp suốt phần này: **tính cửa sổ ở trong, lọc ở ngoài**.

---

## 1.7 Đặt tên cửa sổ với WINDOW

Nhiều hàm dùng chung một định nghĩa cửa sổ thì đặt tên một lần. Kết quả thật:

```text
> SELECT name, price, RANK() OVER w AS r, ROUND(AVG(price) OVER w2, 0) AS a FROM product WINDOW w AS (ORDER BY price DESC), w2 AS (PARTITION BY category_id) ORDER BY price DESC
NAME        | PRICE      | R | A
------------+------------+---+--------
Màn hình 24 | 3200000.00 | 1 | 3200000
Tai nghe    | 750000.00  | 2 | 460000
Bàn phím    | 450000.00  | 3 | 460000
Sách SQL    | 220000.00  | 4 | 220000
Chuột       | 180000.00  | 5 | 460000
Cáp HDMI    | 90000.00   | 6 | 90000
(6 rows)
```

Mệnh đề `WINDOW` đứng sau `HAVING`, trước `ORDER BY`. H2, PostgreSQL và MySQL 8 đều hỗ trợ.

---

## 1.8 Câu hỏi ôn tập

1. Hàm cửa sổ khác hàm gộp với `GROUP BY` ở đâu?
2. `OVER ()` nghĩa là gì? `SUM(price) OVER ()` trả gì cho mỗi dòng?
3. Viết truy vấn hiển thị mỗi sản phẩm với giá lớn nhất trong danh mục của nó.
4. Hàm cửa sổ được tính ở bước nào của thứ tự xử lý? Hệ quả?
5. Trên H2, đặt hàm cửa sổ trong `WHERE` thì sao? Viết lại cho đúng.
6. Mệnh đề `WINDOW` dùng để làm gì?
