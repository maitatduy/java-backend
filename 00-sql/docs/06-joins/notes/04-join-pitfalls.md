# 4. Bẫy khi nối bảng

## Mục lục

1. [Phép nối nhân số dòng](#41-phép-nối-nhân-số-dòng)
2. [Cộng sai khi nối hai bảng con](#42-cộng-sai-khi-nối-hai-bảng-con)
3. [Gộp trước rồi mới nối](#43-gộp-trước-rồi-mới-nối)
4. [Điều kiện trong ON và trong WHERE](#44-điều-kiện-trong-on-và-trong-where)
5. [Đếm có điều kiện qua LEFT JOIN](#45-đếm-có-điều-kiện-qua-left-join)
6. [Danh sách kiểm tra một phép nối](#46-danh-sách-kiểm-tra-một-phép-nối)
7. [Câu hỏi ôn tập](#47-câu-hỏi-ôn-tập)

---

## 4.1 Phép nối nhân số dòng

Nối theo quan hệ một nhiều thì mỗi dòng phía "một" lặp lại theo số dòng phía "nhiều". An có ba đơn, các đơn đó có tổng cộng bốn dòng chi tiết. Kết quả thật:

```text
> SELECT c.name, COUNT(*) AS rows_after_join, SUM(oi.quantity) AS qty FROM customer c JOIN orders o ON o.customer_id = c.id JOIN order_item oi ON oi.order_id = o.id WHERE c.id = 1 GROUP BY c.name
NAME | ROWS_AFTER_JOIN | QTY
-----+-----------------+----
An   | 4               | 7
(1 row)
```

`SUM(oi.quantity)` đúng, vì mỗi dòng chi tiết xuất hiện đúng một lần. Nhưng nếu hỏi "An có bao nhiêu đơn" bằng `COUNT(*)` trên kết quả nối này thì ra 4, sai. Phải dùng `COUNT(DISTINCT o.id)`, kết quả thật ra 3.

Quy tắc: sau phép nối, mỗi dòng đại diện cho đơn vị của **bảng chi tiết nhất**. Chỉ gộp số liệu của bảng đó là an toàn.

---

## 4.2 Cộng sai khi nối hai bảng con

Đơn hàng có hai bảng con độc lập: `order_item` và `payment`. Đơn 101 có hai dòng hàng tổng 810 nghìn, và được trả hai lần 500 nghìn và 310 nghìn. Nối cả hai vào cùng câu. Kết quả thật:

```text
> SELECT o.id, SUM(oi.quantity * oi.unit_price) AS items_total, SUM(pm.amount) AS paid FROM orders o JOIN order_item oi ON oi.order_id = o.id JOIN payment pm ON pm.order_id = o.id GROUP BY o.id ORDER BY o.id
ID  | ITEMS_TOTAL | PAID
----+-------------+-----------
101 | 1620000.00  | 1620000.00
102 | 3200000.00  | 3200000.00
(2 rows)
```

Đơn 101 bị **nhân đôi** cả hai con số. Lý do:

```text
order_item của 101     payment của 101        Sau khi nối
Bàn phím 450000    ×   500000             =   Bàn phím, 500000
Chuột    360000        310000                 Bàn phím, 310000
                                              Chuột,    500000
                                              Chuột,    310000
```

Hai dòng hàng nhân hai lần trả tiền thành bốn dòng, mỗi dòng hàng xuất hiện hai lần, mỗi lần trả tiền cũng xuất hiện hai lần. Đơn 102 có một dòng hàng và một lần trả nên trông đúng, che giấu lỗi. Lỗi kiểu này thường chỉ lộ ra khi dữ liệu thật đủ đa dạng, và không bao giờ có thông báo lỗi.

`COUNT(DISTINCT)` không cứu được `SUM`: hai lần trả cùng số tiền sẽ bị coi là một.

---

## 4.3 Gộp trước rồi mới nối

Cách sửa: gộp **từng bảng con riêng** về một dòng mỗi đơn, rồi mới đặt cạnh nhau. Dùng truy vấn con, phần 07:

```sql
SELECT o.id,
  (SELECT SUM(quantity * unit_price) FROM order_item WHERE order_id = o.id) AS items_total,
  (SELECT SUM(amount) FROM payment WHERE order_id = o.id) AS paid
FROM orders o
WHERE o.id IN (101, 102)
ORDER BY o.id;
```

Kết quả thật:

```text
ID  | ITEMS_TOTAL | PAID
----+-------------+-----------
101 | 810000.00   | 810000.00
102 | 3200000.00  | 3200000.00
(2 rows)
```

Cách thứ hai: gộp mỗi bảng con theo `order_id` trong một bảng dẫn xuất, rồi `LEFT JOIN` các kết quả đã gộp vào `orders`:

```sql
SELECT o.id, i.items_total, p.paid
FROM orders o
LEFT JOIN (SELECT order_id, SUM(quantity * unit_price) AS items_total
           FROM order_item GROUP BY order_id) i ON i.order_id = o.id
LEFT JOIN (SELECT order_id, SUM(amount) AS paid
           FROM payment GROUP BY order_id) p ON p.order_id = o.id
WHERE o.id IN (101, 102, 103)
ORDER BY o.id;
```

Kết quả thật:

```text
ID  | ITEMS_TOTAL | PAID
----+-------------+-----------
101 | 810000.00   | 810000.00
102 | 3200000.00  | 3200000.00
103 | 620000.00   | NULL
(3 rows)
```

Khi đã gộp, mỗi đơn chỉ còn một dòng ở mỗi phía, phép nối không còn nhân dòng. Đơn 103 chưa có lần trả nào nên `paid` là `NULL`, nhờ `LEFT JOIN`.

---

## 4.4 Điều kiện trong ON và trong WHERE

Với `INNER JOIN`, đặt điều kiện lọc trong `ON` hay `WHERE` cho cùng kết quả. Với `LEFT JOIN` thì **khác hẳn**. Liệt kê mọi khách hàng kèm đơn đã trả tiền nếu có.

Điều kiện trong `ON`. Kết quả thật:

```text
> SELECT c.name, o.id, o.status FROM customer c LEFT JOIN orders o ON o.customer_id = c.id AND o.status = 'PAID' ORDER BY c.id
NAME | ID   | STATUS
-----+------+-------
An   | 101  | PAID
Bình | 103  | PAID
Chi  | NULL | NULL
Dũng | 105  | PAID
Hà   | NULL | NULL
(5 rows)
```

Điều kiện trong `WHERE`. Kết quả thật:

```text
> SELECT c.name, o.id, o.status FROM customer c LEFT JOIN orders o ON o.customer_id = c.id WHERE o.status = 'PAID' ORDER BY c.id
NAME | ID  | STATUS
-----+-----+-------
An   | 101 | PAID
Bình | 103 | PAID
Dũng | 105 | PAID
(3 rows)
```

| Đặt ở | Ý nghĩa | Chi và Hà |
|---|---|---|
| `ON` | Đơn nào được **ghép** với khách | Không có đơn khớp, vẫn giữ với cột `NULL` |
| `WHERE` | Dòng nào được **giữ** sau khi nối | `o.status` là `NULL`, `NULL = 'PAID'` không đúng, bị loại |

Điều kiện trong `WHERE` lên cột của bảng bên phải biến `LEFT JOIN` thành `INNER JOIN` trên thực tế. Quy tắc:

- Điều kiện trên **bảng bên phải** của `LEFT JOIN`: đặt trong `ON`.
- Điều kiện trên **bảng bên trái**: đặt trong `WHERE`.
- Ngoại lệ có chủ đích: `WHERE right.id IS NULL` cho anti join ở ghi chú 2.

---

## 4.5 Đếm có điều kiện qua LEFT JOIN

Kết hợp hai bài học trên: số đơn đã trả tiền của **mọi** khách hàng. Kết quả thật:

```text
> SELECT c.name, COUNT(o.id) AS paid_orders FROM customer c LEFT JOIN orders o ON o.customer_id = c.id AND o.status = 'PAID' GROUP BY c.id, c.name ORDER BY c.id
NAME | PAID_ORDERS
-----+------------
An   | 1
Bình | 1
Chi  | 0
Dũng | 1
Hà   | 0
(5 rows)
```

Điều kiện trong `ON` giữ Chi và Hà, `COUNT(o.id)` đếm ra 0 cho họ. Cách khác là `LEFT JOIN` không điều kiện rồi `COUNT(o.id) FILTER (WHERE o.status = 'PAID')` như phần 05.

---

## 4.6 Danh sách kiểm tra một phép nối

1. **Đoán số dòng trước khi chạy.** Bảng chi tiết nhất có bao nhiêu dòng thỏa điều kiện? Kết quả nhiều hơn là có nhân dòng, ít hơn là có dòng mất cặp.
2. Mỗi `ON` có khớp đúng một khóa ngoại với khóa chính không?
3. Có dòng nào phía "chính" có thể không có cặp không? Nếu có, cần `LEFT JOIN`.
4. Có điều kiện nào trên bảng bên phải của `LEFT JOIN` nằm trong `WHERE` không?
5. Có nối hai bảng con độc lập của cùng một bảng cha rồi `SUM` không?
6. Có cần `DISTINCT` để "sửa" kết quả không? Nếu có, gần như chắc chắn phép nối sai ở đâu đó.

---

## 4.7 Câu hỏi ôn tập

1. Vì sao `COUNT(*)` sai khi đếm đơn của khách trên kết quả nối với `order_item`?
2. Giải thích vì sao đơn 101 bị nhân đôi khi nối cả `order_item` và `payment`.
3. Vì sao đơn 102 trông đúng? Điều đó nguy hiểm thế nào?
4. Sửa truy vấn nhân đôi theo hai cách.
5. Đặt `o.status = 'PAID'` trong `ON` và trong `WHERE` của `LEFT JOIN` khác nhau thế nào?
6. Liệt kê các bước kiểm tra một phép nối.
