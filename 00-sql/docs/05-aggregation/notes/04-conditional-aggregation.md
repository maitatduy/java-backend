# 4. Gộp có điều kiện và tổng phụ

## Mục lục

1. [Nhiều phép đếm trong một lần quét](#41-nhiều-phép-đếm-trong-một-lần-quét)
2. [FILTER và SUM CASE](#42-filter-và-sum-case)
3. [Xoay bảng](#43-xoay-bảng)
4. [Tỷ lệ phần trăm](#44-tỷ-lệ-phần-trăm)
5. [Gộp chuỗi](#45-gộp-chuỗi)
6. [Tổng phụ và ROLLUP](#46-tổng-phụ-và-rollup)
7. [Câu hỏi ôn tập](#47-câu-hỏi-ôn-tập)

---

## 4.1 Nhiều phép đếm trong một lần quét

Báo cáo cần số đơn theo trạng thái, tách tháng 6 và tháng 7. Cách thô là chạy nhiều câu `COUNT` với `WHERE` khác nhau, mỗi câu quét bảng một lần. **Gộp có điều kiện** tính tất cả trong một lần quét: mỗi hàm gộp chỉ đếm những dòng thỏa điều kiện riêng của nó.

---

## 4.2 FILTER và SUM CASE

Kết quả thật:

```text
> SELECT status, COUNT(*) AS n, COUNT(*) FILTER (WHERE order_date >= DATE '2024-07-01') AS in_july, SUM(CASE WHEN order_date < DATE '2024-07-01' THEN 1 ELSE 0 END) AS in_june FROM orders GROUP BY status ORDER BY status
STATUS    | N | IN_JULY | IN_JUNE
----------+---+---------+--------
CANCELLED | 1 | 1       | 0
NEW       | 1 | 1       | 0
PAID      | 3 | 1       | 2
SHIPPED   | 1 | 0       | 1
(4 rows)
```

| Cách viết | Chuẩn | Hệ hỗ trợ |
|---|---|---|
| `COUNT(*) FILTER (WHERE điều_kiện)` | Có | H2, PostgreSQL |
| `SUM(CASE WHEN điều_kiện THEN 1 ELSE 0 END)` | Có | Mọi hệ |
| `COUNT(CASE WHEN điều_kiện THEN 1 END)` | Có | Mọi hệ, dựa vào `COUNT` bỏ qua `NULL` |

`FILTER` dễ đọc hơn. `SUM(CASE)` chạy ở mọi nơi, kể cả MySQL. Với `SUM` tiền theo điều kiện: `SUM(CASE WHEN ... THEN amount ELSE 0 END)` hoặc `SUM(amount) FILTER (WHERE ...)`.

---

## 4.3 Xoay bảng

Biến giá trị của một cột thành nhiều cột, gọi là xoay bảng, pivot. Mỗi khách hàng một dòng, mỗi trạng thái một cột. Kết quả thật:

```text
> SELECT customer_id, COUNT(*) FILTER (WHERE status = 'PAID') AS paid, COUNT(*) FILTER (WHERE status = 'SHIPPED') AS shipped, COUNT(*) FILTER (WHERE status = 'NEW') AS new_orders, COUNT(*) FILTER (WHERE status = 'CANCELLED') AS cancelled FROM orders GROUP BY customer_id ORDER BY customer_id
CUSTOMER_ID | PAID | SHIPPED | NEW_ORDERS | CANCELLED
------------+------+---------+------------+----------
1           | 1    | 1       | 1          | 0
2           | 1    | 0       | 0          | 0
3           | 0    | 0       | 0          | 1
4           | 1    | 0       | 0          | 0
(4 rows)
```

So với `GROUP BY customer_id, status` ở ghi chú 2, cùng dữ liệu nhưng dạng bảng chéo dễ đọc hơn cho báo cáo. Hạn chế: danh sách cột phải viết cố định trong câu SQL. Trạng thái mới xuất hiện thì phải sửa truy vấn.

---

## 4.4 Tỷ lệ phần trăm

Tỷ lệ đơn bị hủy. Kết quả thật:

```text
> SELECT COUNT(*) AS n, COUNT(*) FILTER (WHERE status = 'CANCELLED') AS cancelled, ROUND(100.0 * COUNT(*) FILTER (WHERE status = 'CANCELLED') / COUNT(*), 1) AS cancel_pct FROM orders
N | CANCELLED | CANCEL_PCT
--+-----------+-----------
6 | 1         | 16.7
(1 row)
```

`100.0` đặt **trước** phép chia để biến cả biểu thức thành số thập phân. Viết sai thứ tự, kết quả thật:

```text
> SELECT COUNT(*) FILTER (WHERE status = 'CANCELLED') / COUNT(*) * 100 AS wrong_pct FROM orders
WRONG_PCT
---------
0
```

Phép chia hai số nguyên 1 chia 6 ra 0 trước khi kịp nhân 100, như phần 01. Mẫu số có thể bằng 0 thì bọc `NULLIF(COUNT(*), 0)`.

---

## 4.5 Gộp chuỗi

Nối các giá trị trong nhóm thành một chuỗi. Kết quả thật:

```text
> SELECT customer_id, LISTAGG(CAST(id AS VARCHAR), ', ') WITHIN GROUP (ORDER BY id) AS order_ids FROM orders GROUP BY customer_id ORDER BY customer_id
CUSTOMER_ID | ORDER_IDS
------------+--------------
1           | 101, 102, 106
2           | 103
3           | 104
4           | 105
(4 rows)
> SELECT customer_id, STRING_AGG(status, ', ' ORDER BY id) AS statuses FROM orders GROUP BY customer_id ORDER BY customer_id
CUSTOMER_ID | STATUSES
------------+-------------------
1           | PAID, SHIPPED, NEW
...
```

| Hệ | Hàm |
|---|---|
| Chuẩn SQL, H2, Oracle | `LISTAGG(x, ', ') WITHIN GROUP (ORDER BY ...)` |
| PostgreSQL, H2 | `STRING_AGG(x, ', ' ORDER BY ...)` |
| MySQL | `GROUP_CONCAT(x ORDER BY ... SEPARATOR ', ')` |

Luôn ghi `ORDER BY` bên trong, nếu không thứ tự các phần tử trong chuỗi là tùy ý.

---

## 4.6 Tổng phụ và ROLLUP

Báo cáo doanh thu theo danh mục kèm dòng tổng cuối bảng. Chuẩn SQL có `GROUP BY ROLLUP (...)` và `GROUPING SETS (...)` để tính nhiều mức gộp trong một câu. PostgreSQL hỗ trợ cả hai, MySQL có `WITH ROLLUP`. H2 2.4.240 thì **không**. Kết quả thật:

```text
> ... GROUP BY ROLLUP (p.category_id, o.status) ...
ERROR 90022: Function "ROLLUP" not found
```

Cách thay thế chạy trên mọi hệ: tính từng mức gộp riêng rồi ghép bằng `UNION ALL`, phần 07:

```sql
SELECT CAST(p.category_id AS VARCHAR) AS category, SUM(oi.quantity * oi.unit_price) AS revenue
FROM order_item oi JOIN product p ON p.id = oi.product_id
GROUP BY p.category_id
UNION ALL
SELECT 'Tổng', SUM(oi.quantity * oi.unit_price) FROM order_item oi
ORDER BY category;
```

Kết quả thật:

```text
CATEGORY | REVENUE
---------+------------
2        | 3125000.00
3        | 6300000.00
4        | 660000.00
Tổng     | 10085000.00
(4 rows)
```

`CAST` sang chuỗi để cột danh mục chứa được cả số và chữ `Tổng`. Nhiều khi tổng phụ được tính ở tầng ứng dụng hoặc công cụ báo cáo thì đơn giản hơn.

---

## 4.7 Câu hỏi ôn tập

1. Gộp có điều kiện giải quyết vấn đề gì so với chạy nhiều câu `COUNT`?
2. Viết đếm đơn `PAID` bằng `FILTER`, bằng `SUM(CASE)`, bằng `COUNT(CASE)`.
3. Xoay bảng là gì? Hạn chế khi viết bằng SQL?
4. Vì sao `COUNT(...) / COUNT(*) * 100` có thể ra 0?
5. Gộp chuỗi trên PostgreSQL và MySQL viết thế nào? Vì sao cần `ORDER BY` bên trong?
6. H2 có `ROLLUP` không? Viết dòng tổng bằng cách khác.
