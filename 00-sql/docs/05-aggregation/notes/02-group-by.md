# 2. GROUP BY

## Mục lục

1. [Gom dòng thành nhóm](#21-gom-dòng-thành-nhóm)
2. [Nhiều hàm gộp trên mỗi nhóm](#22-nhiều-hàm-gộp-trên-mỗi-nhóm)
3. [Quy tắc cột trong SELECT](#23-quy-tắc-cột-trong-select)
4. [NULL là một nhóm](#24-null-là-một-nhóm)
5. [Nhóm theo biểu thức](#25-nhóm-theo-biểu-thức)
6. [Nhóm theo nhiều cột](#26-nhóm-theo-nhiều-cột)
7. [Tổng tiền mỗi đơn hàng](#27-tổng-tiền-mỗi-đơn-hàng)
8. [Câu hỏi ôn tập](#28-câu-hỏi-ôn-tập)

---

## 2.1 Gom dòng thành nhóm

Hàm gộp không có `GROUP BY` gộp **cả bảng** thành một dòng. `GROUP BY` chia bảng thành các nhóm theo giá trị của cột, rồi gộp **từng nhóm**:

```text
orders.status          GROUP BY status          COUNT(*)
PAID      ┐
PAID      ├─────────►  PAID      ──────────►    3
PAID      ┘
SHIPPED   ──────────►  SHIPPED   ──────────►    1
CANCELLED ──────────►  CANCELLED ──────────►    1
NEW       ──────────►  NEW       ──────────►    1
```

Kết quả thật:

```text
> SELECT status, COUNT(*) AS orders FROM orders GROUP BY status ORDER BY status
STATUS    | ORDERS
----------+-------
CANCELLED | 1
NEW       | 1
PAID      | 3
SHIPPED   | 1
(4 rows)
```

Mỗi giá trị khác nhau của `status` thành một dòng kết quả. Số dòng kết quả bằng số nhóm.

---

## 2.2 Nhiều hàm gộp trên mỗi nhóm

Mỗi khách hàng có bao nhiêu đơn, đơn đầu và đơn gần nhất khi nào. Kết quả thật:

```text
> SELECT customer_id, COUNT(*) AS orders, MIN(order_date) AS first_order, MAX(order_date) AS last_order FROM orders GROUP BY customer_id ORDER BY customer_id
CUSTOMER_ID | ORDERS | FIRST_ORDER | LAST_ORDER
------------+--------+-------------+-----------
1           | 3      | 2024-06-01  | 2024-07-21
2           | 1      | 2024-06-20  | 2024-06-20
3           | 1      | 2024-07-02  | 2024-07-02
4           | 1      | 2024-07-10  | 2024-07-10
(4 rows)
```

Hà, khách số 5, không có đơn nên **không xuất hiện**: `GROUP BY` chỉ tạo nhóm từ những dòng có trong bảng. Muốn liệt kê cả khách 0 đơn, phải nối bảng `customer` bằng `LEFT JOIN`, phần 06.

---

## 2.3 Quy tắc cột trong SELECT

Sau `GROUP BY`, mỗi dòng kết quả đại diện cho **một nhóm**. Cột trong `SELECT` phải có đúng một giá trị cho mỗi nhóm. Có hai loại cột như vậy:

1. Cột nằm trong `GROUP BY`: mọi dòng trong nhóm có cùng giá trị.
2. Hàm gộp: tính một giá trị từ cả nhóm.

Kết quả thật khi vi phạm:

```text
> SELECT category_id, name, COUNT(*) FROM product GROUP BY category_id
ERROR 90016: Column "NAME" must be in the GROUP BY list
```

Danh mục 2 có ba sản phẩm, ba tên khác nhau, không biết hiển thị tên nào. Cách sửa tùy ý định:

| Muốn | Viết |
|---|---|
| Danh sách tên trong mỗi nhóm | `STRING_AGG(name, ', ')`, ghi chú 4 |
| Một tên đại diện bất kỳ nhưng xác định | `MIN(name)` |
| Từng sản phẩm, không gộp | Bỏ `GROUP BY` |
| Gộp theo cả danh mục và tên | `GROUP BY category_id, name` |

---

## 2.4 NULL là một nhóm

Kết quả thật:

```text
> SELECT city, COUNT(*) AS n FROM customer GROUP BY city ORDER BY n DESC, city
CITY    | N
--------+--
Hà Nội  | 2
NULL    | 1
Huế     | 1
Đà Nẵng | 1
(4 rows)
```

Khác với phép so sánh `=`, `GROUP BY` gom mọi dòng `NULL` vào **chung một nhóm**. Tương tự, `DISTINCT` coi các `NULL` là trùng nhau. Hiển thị đẹp hơn bằng `COALESCE(city, 'Chưa rõ')` trong cả `SELECT` và `GROUP BY`.

---

## 2.5 Nhóm theo biểu thức

Số đơn theo tháng. Kết quả thật:

```text
> SELECT EXTRACT(MONTH FROM order_date) AS m, COUNT(*) AS n FROM orders GROUP BY EXTRACT(MONTH FROM order_date) ORDER BY m
M | N
--+--
6 | 3
7 | 3
(2 rows)
```

`GROUP BY m`, dùng bí danh, cũng chạy trên H2, PostgreSQL và MySQL, nhưng không phải chuẩn SQL và không chạy trên một số hệ. Lặp lại biểu thức là cách viết chạy được mọi nơi.

Khi dữ liệu trải qua nhiều năm, nhóm theo tháng phải kèm năm, nếu không tháng 6 năm 2023 và tháng 6 năm 2024 bị gộp chung: `GROUP BY EXTRACT(YEAR FROM order_date), EXTRACT(MONTH FROM order_date)`.

---

## 2.6 Nhóm theo nhiều cột

Mỗi tổ hợp khác nhau của các cột là một nhóm. Kết quả thật:

```text
> SELECT customer_id, status, COUNT(*) AS n FROM orders GROUP BY customer_id, status ORDER BY customer_id, status
CUSTOMER_ID | STATUS    | N
------------+-----------+--
1           | NEW       | 1
1           | PAID      | 1
1           | SHIPPED   | 1
2           | PAID      | 1
3           | CANCELLED | 1
4           | PAID      | 1
(6 rows)
```

Thống kê theo danh mục với nhiều hàm gộp. Kết quả thật:

```text
> SELECT category_id, COUNT(*) AS products, SUM(stock) AS stock, ROUND(AVG(price), 0) AS avg_price FROM product GROUP BY category_id ORDER BY category_id NULLS LAST
CATEGORY_ID | PRODUCTS | STOCK | AVG_PRICE
------------+----------+-------+----------
2           | 3        | 80    | 460000
3           | 1        | 10    | 3200000
4           | 1        | 15    | 220000
NULL        | 1        | 100   | 90000
(4 rows)
```

Danh mục 1, Máy tính, không có sản phẩm trực tiếp nên không có dòng. Cáp HDMI không có danh mục thành nhóm `NULL`.

---

## 2.7 Tổng tiền mỗi đơn hàng

Tổng tiền không lưu trong `orders`, mà tính từ các dòng chi tiết. Kết quả thật:

```text
> SELECT order_id, SUM(quantity * unit_price) AS total FROM order_item GROUP BY order_id ORDER BY order_id
ORDER_ID | TOTAL
---------+-----------
101      | 810000.00
102      | 3200000.00
103      | 620000.00
104      | 750000.00
105      | 4180000.00
106      | 525000.00
(6 rows)
```

Hàm gộp nhận **biểu thức**: `SUM(quantity * unit_price)` nhân trên từng dòng rồi mới cộng. Đơn 101 gồm 1 bàn phím 450 nghìn và 2 chuột 180 nghìn: 450 cộng 360 bằng 810 nghìn.

Có nên lưu thêm cột `total` trong `orders` cho nhanh không? Đó là câu hỏi phi chuẩn hóa, phần 12.

---

## 2.8 Câu hỏi ôn tập

1. `GROUP BY status` tạo bao nhiêu dòng kết quả trên bộ dữ liệu mẫu?
2. Vì sao khách hàng Hà không xuất hiện khi đếm đơn theo khách?
3. Cột nào được phép đứng trong `SELECT` khi có `GROUP BY`?
4. `GROUP BY` xử lý các dòng `NULL` thế nào? Khác `=` ở đâu?
5. Vì sao nhóm theo tháng phải kèm năm?
6. Viết truy vấn tính tổng tiền mỗi đơn hàng từ `order_item`.
