# 1. INNER JOIN

## Mục lục

1. [Vì sao cần nối bảng](#11-vì-sao-cần-nối-bảng)
2. [Cú pháp INNER JOIN](#12-cú-pháp-inner-join)
3. [Dòng không có cặp bị loại](#13-dòng-không-có-cặp-bị-loại)
4. [Bí danh bảng và cột trùng tên](#14-bí-danh-bảng-và-cột-trùng-tên)
5. [Nối nhiều bảng](#15-nối-nhiều-bảng)
6. [USING và NATURAL JOIN](#16-using-và-natural-join)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Vì sao cần nối bảng

Thiết kế tốt tách dữ liệu ra nhiều bảng: đơn hàng chỉ lưu `customer_id`, tên khách nằm ở bảng `customer`. Phần 12 sẽ giải thích vì sao tách như vậy. Hệ quả là để hiển thị "đơn 101 của An", phải **nối** hai bảng theo cặp khóa ngoại và khóa chính:

```text
orders                         customer
id  | customer_id | status     id | name
101 | 1           | PAID  ───► 1  | An
103 | 2           | PAID  ───► 2  | Bình
```

---

## 1.2 Cú pháp INNER JOIN

```sql
SELECT o.id, o.status, c.name
FROM orders o
JOIN customer c ON c.id = o.customer_id
ORDER BY o.id;
```

Kết quả thật:

```text
ID  | STATUS    | NAME
----+-----------+-----
101 | PAID      | An
102 | SHIPPED   | An
103 | PAID      | Bình
104 | CANCELLED | Chi
105 | PAID      | Dũng
106 | NEW       | An
(6 rows)
```

`JOIN` và `INNER JOIN` là một. Điều kiện `ON` nói **cặp dòng nào khớp nhau**. Về mặt logic, hệ quản trị xét mọi cặp dòng của hai bảng và giữ những cặp làm `ON` đúng. Thực tế bộ tối ưu dùng chỉ mục để tìm cặp nhanh hơn nhiều, phần 09.

An xuất hiện ba lần vì có ba đơn: mỗi đơn khớp với một khách, mỗi khách khớp với nhiều đơn.

---

## 1.3 Dòng không có cặp bị loại

Nối sản phẩm với danh mục. Kết quả thật:

```text
> SELECT p.name, c.name AS category FROM product p JOIN category c ON c.id = p.category_id ORDER BY p.id
NAME        | CATEGORY
------------+---------
Bàn phím    | Phụ kiện
Chuột       | Phụ kiện
Màn hình 24 | Màn hình
Tai nghe    | Phụ kiện
Sách SQL    | Sách
(5 rows)
```

Bảng có sáu sản phẩm nhưng kết quả chỉ có năm. Cáp HDMI có `category_id` là `NULL`, phép so sánh `c.id = NULL` không bao giờ đúng, nên Cáp HDMI không có cặp và **bị loại khỏi kết quả mà không báo gì**. Danh mục Máy tính không có sản phẩm trực tiếp cũng bị loại.

`INNER JOIN` chỉ giữ dòng có cặp ở **cả hai** phía. Muốn giữ dòng không có cặp, dùng `OUTER JOIN` ở ghi chú 2.

---

## 1.4 Bí danh bảng và cột trùng tên

Nhiều bảng có cột cùng tên `id`, `name`. Kết quả thật khi không ghi rõ bảng:

```text
> SELECT id FROM orders JOIN customer ON customer.id = orders.customer_id
ERROR 90059: Ambiguous column name "ID"
```

Quy tắc:

- Đặt bí danh ngắn cho mỗi bảng: `orders o`, `customer c`.
- Khi có từ hai bảng trở lên, **ghi bí danh trước mọi cột**, kể cả cột không trùng tên. Người đọc biết ngay cột thuộc bảng nào, và câu lệnh không bị hỏng khi sau này bảng kia thêm một cột cùng tên.
- Đặt bí danh cho cột kết quả trùng tên: `c.name AS category`.

---

## 1.5 Nối nhiều bảng

Hiển thị từng dòng chi tiết đơn với tên khách và tên sản phẩm cần bốn bảng:

```sql
SELECT o.id, c.name, p.name AS product, oi.quantity
FROM orders o
JOIN customer c    ON c.id = o.customer_id
JOIN order_item oi ON oi.order_id = o.id
JOIN product p     ON p.id = oi.product_id
WHERE o.id IN (101, 105)
ORDER BY o.id, p.id;
```

Kết quả thật:

```text
ID  | NAME | PRODUCT     | QUANTITY
----+------+-------------+---------
101 | An   | Bàn phím    | 1
101 | An   | Chuột       | 2
105 | Dũng | Bàn phím    | 2
105 | Dũng | Màn hình 24 | 1
105 | Dũng | Sách SQL    | 1
(5 rows)
```

Mỗi `JOIN` thêm một bảng vào kết quả của các bước trước. Để kiểm tra phép nối, hãy đi theo các mũi tên khóa ngoại: `order_item` trỏ tới `orders` và `product`, `orders` trỏ tới `customer`. Mỗi `ON` nên khớp đúng một khóa ngoại với khóa chính nó trỏ tới.

Số dòng kết quả bằng số dòng của bảng **chi tiết nhất**, ở đây là `order_item`: mỗi đơn và mỗi khách lặp lại theo số dòng chi tiết.

---

## 1.6 USING và NATURAL JOIN

Khi cột nối cùng tên ở hai bảng, `USING (cột)` viết ngắn hơn `ON a.cột = b.cột`. Trong bộ dữ liệu mẫu, khóa chính tên `id` còn khóa ngoại tên `customer_id`, nên `USING` **không dùng được**. Viết nhầm thì kết quả sai mà không báo lỗi:

```text
> SELECT o.id, c.name FROM orders o JOIN customer c USING (id)
ID | NAME
---+-----
(0 rows)
```

Câu này nối mã đơn với mã khách, `101 = 1` không bao giờ đúng.

`NATURAL JOIN` còn nguy hiểm hơn: tự nối theo **mọi** cột trùng tên. Kết quả thật:

```text
> SELECT p.name, c.name FROM product p NATURAL JOIN category c
NAME | NAME
-----+-----
(0 rows)
```

`product` và `category` cùng có `id` và `name`, nên câu này đòi mã sản phẩm bằng mã danh mục **và** tên sản phẩm bằng tên danh mục. Thêm một cột `created_at` vào cả hai bảng là kết quả đổi theo. Luôn viết `ON` tường minh.

---

## 1.7 Câu hỏi ôn tập

1. Vì sao dữ liệu được tách thành nhiều bảng rồi phải nối lại?
2. Vì sao Cáp HDMI không có trong kết quả `INNER JOIN` với danh mục?
3. Vì sao nên ghi bí danh bảng trước mọi cột khi nối?
4. Số dòng kết quả khi nối `orders`, `customer`, `order_item`, `product` bằng số dòng của bảng nào?
5. Vì sao `JOIN customer c USING (id)` trả 0 dòng?
6. `NATURAL JOIN` nguy hiểm thế nào?
