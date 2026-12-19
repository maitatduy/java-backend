# 3. Phép toán tập hợp

## Mục lục

1. [Ghép kết quả theo chiều dọc](#31-ghép-kết-quả-theo-chiều-dọc)
2. [UNION và UNION ALL](#32-union-và-union-all)
3. [INTERSECT và EXCEPT](#33-intersect-và-except)
4. [Quy tắc cột](#34-quy-tắc-cột)
5. [ORDER BY chỉ ở cuối](#35-order-by-chỉ-ở-cuối)
6. [Câu hỏi ôn tập](#36-câu-hỏi-ôn-tập)

---

## 3.1 Ghép kết quả theo chiều dọc

Phép nối ở phần 06 ghép bảng **theo chiều ngang**: thêm cột. Phép toán tập hợp ghép kết quả của hai câu `SELECT` **theo chiều dọc**: thêm dòng.

```text
JOIN: thêm cột               UNION: thêm dòng
A | B     B | C              A | B
--+--  +  --+--  =  A|B|C    --+--
                             kết quả câu 1
                             kết quả câu 2
```

| Phép | Kết quả | Bỏ trùng |
|---|---|---|
| `UNION` | Dòng có ở câu 1 **hoặc** câu 2 | Có |
| `UNION ALL` | Mọi dòng của cả hai câu | Không |
| `INTERSECT` | Dòng có ở **cả** hai câu | Có |
| `EXCEPT` | Dòng có ở câu 1 nhưng **không** có ở câu 2 | Có |

Oracle trước bản 21c dùng tên `MINUS` thay cho `EXCEPT`. MySQL chỉ hỗ trợ `INTERSECT` và `EXCEPT` từ bản 8.0.31.

---

## 3.2 UNION và UNION ALL

Thành phố của khách 1 đến 3, gộp với thành phố của khách 2 đến 5. Kết quả thật:

```text
> SELECT city FROM customer WHERE id <= 3 UNION SELECT city FROM customer WHERE id >= 2 ORDER BY city
CITY
-------
NULL
Huế
Hà Nội
Đà Nẵng
(4 rows)
> SELECT city FROM customer WHERE id <= 3 UNION ALL SELECT city FROM customer WHERE id >= 2 ORDER BY city
CITY
-------
NULL
Huế
Hà Nội
Hà Nội
Hà Nội
Đà Nẵng
Đà Nẵng
(7 rows)
```

`UNION` bỏ trùng giống `DISTINCT`, coi các `NULL` là trùng nhau. Bỏ trùng tốn công: phải sắp xếp hoặc băm toàn bộ kết quả. Khi biết chắc hai phần không trùng nhau, hoặc muốn giữ trùng, dùng `UNION ALL`. Phần lớn trường hợp thực tế là `UNION ALL`: ghép dòng chi tiết với dòng tổng ở phần 05, ghép hai nguồn trong `FULL JOIN` thay thế ở phần 06.

Ghép hai loại dữ liệu khác nhau vào một danh sách, thêm cột hằng để biết dòng từ đâu ra. Kết quả thật:

```text
> SELECT name, 'customer' AS kind FROM customer WHERE id <= 2 UNION ALL SELECT name, 'product' FROM product WHERE id <= 2 ORDER BY kind, name
NAME     | KIND
---------+---------
An       | customer
Bình     | customer
Bàn phím | product
Chuột    | product
(4 rows)
```

---

## 3.3 INTERSECT và EXCEPT

Khách có cả đơn đã trả tiền **và** đơn đã giao. Kết quả thật:

```text
> SELECT customer_id FROM orders WHERE status = 'PAID' INTERSECT SELECT customer_id FROM orders WHERE status = 'SHIPPED'
CUSTOMER_ID
-----------
1
(1 row)
```

Khách chưa có đơn. Kết quả thật:

```text
> SELECT id FROM customer EXCEPT SELECT customer_id FROM orders
ID
--
5
(1 row)
```

`EXCEPT` là cách thứ tư để viết anti join, sau `LEFT JOIN ... IS NULL`, `NOT EXISTS` và `NOT IN`. Khác với `NOT IN`, `EXCEPT` so sánh theo kiểu "khác biệt" nên **không** bị bẫy `NULL`. Kết quả thật với chính câu hỏi đã làm `NOT IN` trả 0 dòng ở ghi chú 2:

```text
> SELECT id FROM category EXCEPT SELECT category_id FROM product
ID
--
1
(1 row)
```

Danh mục 1, Máy tính, xuất hiện đúng dù danh sách thứ hai có `NULL` của Cáp HDMI. Hạn chế: chỉ trả được những cột có mặt ở cả hai câu. Muốn có tên khách, phải nối thêm hoặc dùng `NOT EXISTS`.

---

## 3.4 Quy tắc cột

Các câu `SELECT` phải có **cùng số cột**, và cột tương ứng phải có kiểu tương thích. Kết quả thật:

```text
> SELECT id, name FROM customer UNION SELECT id FROM product
ERROR 21S02: Column count does not match
> SELECT name FROM customer WHERE id = 1 UNION SELECT price FROM product WHERE id = 1
ERROR 22018: Data conversion error converting "An"
```

Câu thứ hai: H2 cố chuyển chuỗi `An` sang số để khớp với `price` và thất bại. Ở phần 05, khi ghép dòng `Tổng` với mã danh mục, phải `CAST` mã sang chuỗi trước.

Cột được ghép **theo vị trí**, không theo tên. Tên cột của kết quả lấy từ câu đầu tiên. Đổi thứ tự cột ở một câu là dữ liệu đổ nhầm cột mà không báo lỗi nếu hai cột cùng kiểu.

---

## 3.5 ORDER BY chỉ ở cuối

`ORDER BY` áp dụng cho **toàn bộ** kết quả đã ghép, chỉ được đặt một lần ở cuối. Kết quả thật khi đặt giữa:

```text
> SELECT city FROM customer WHERE id <= 3 ORDER BY city UNION SELECT city FROM customer
ERROR 42000: Syntax error in SQL statement "SELECT city FROM customer WHERE id <= 3 ORDER BY city [*]UNION SELECT city FROM customer"
```

Muốn sắp xếp hoặc cắt dòng trong từng phần, bọc phần đó thành bảng dẫn xuất.

---

## 3.6 Câu hỏi ôn tập

1. Phép toán tập hợp khác phép nối thế nào?
2. `UNION` khác `UNION ALL` thế nào? Vì sao nên ưu tiên `UNION ALL`?
3. Viết truy vấn tìm khách có cả đơn hủy và đơn đã trả tiền.
4. `EXCEPT` có bị bẫy `NULL` như `NOT IN` không?
5. Hai câu `SELECT` trong `UNION` cần thỏa điều kiện gì?
6. Đặt `ORDER BY` ở đâu trong câu có `UNION`?
