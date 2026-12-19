# 1. Truy vấn con

## Mục lục

1. [Câu truy vấn trong câu truy vấn](#11-câu-truy-vấn-trong-câu-truy-vấn)
2. [Truy vấn con vô hướng](#12-truy-vấn-con-vô-hướng)
3. [Truy vấn con trả nhiều dòng: IN](#13-truy-vấn-con-trả-nhiều-dòng-in)
4. [ALL và ANY](#14-all-và-any)
5. [Bảng dẫn xuất](#15-bảng-dẫn-xuất)
6. [Truy vấn con tương quan](#16-truy-vấn-con-tương-quan)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Câu truy vấn trong câu truy vấn

**Truy vấn con**, subquery, là một câu `SELECT` đặt trong ngoặc bên trong câu lệnh khác. Có ba chỗ hay đặt:

| Vị trí | Truy vấn con trả về | Ví dụ |
|---|---|---|
| `WHERE`, `SELECT` | Một giá trị | `price > (SELECT AVG(price) ...)` |
| `WHERE ... IN` | Một cột nhiều dòng | `id IN (SELECT customer_id ...)` |
| `FROM` | Một bảng | `FROM (SELECT ... GROUP BY ...) t` |

Cách đọc: chạy riêng truy vấn con trước, xem nó trả gì, rồi thay kết quả vào câu ngoài.

---

## 1.2 Truy vấn con vô hướng

Truy vấn con **vô hướng**, scalar, trả đúng một dòng một cột, dùng được ở mọi chỗ cần một giá trị. Sản phẩm đắt nhất, câu hỏi mà phần 05 không trả lời được bằng `SELECT name, MAX(price)`. Kết quả thật:

```text
> SELECT name, price FROM product WHERE price = (SELECT MAX(price) FROM product)
NAME        | PRICE
------------+-----------
Màn hình 24 | 3200000.00
(1 row)
```

Sản phẩm đắt hơn giá trung bình, kèm mức chênh. Kết quả thật:

```text
> SELECT name, price, ROUND(price - (SELECT AVG(price) FROM product), 0) AS diff FROM product WHERE price > (SELECT AVG(price) FROM product) ORDER BY price DESC
NAME        | PRICE      | DIFF
------------+------------+--------
Màn hình 24 | 3200000.00 | 2385000
(1 row)
```

Hai trường hợp đặc biệt. Kết quả thật:

```text
> SELECT name FROM product WHERE price = (SELECT price FROM product WHERE category_id = 2)
ERROR 90053: Scalar subquery contains more than one row
> SELECT name FROM product WHERE price = (SELECT price FROM product WHERE category_id = 99)
NAME
----
(0 rows)
```

| Truy vấn con trả | Kết quả |
|---|---|
| Đúng một dòng | Giá trị đó |
| Nhiều dòng | **Lỗi** lúc chạy |
| Không dòng nào | `NULL`, so sánh với `NULL` không đúng nên 0 dòng |

Lỗi nhiều dòng chỉ xuất hiện khi dữ liệu thay đổi: câu lệnh chạy tốt hôm nay, hỏng ngày mai khi danh mục có thêm sản phẩm. Đảm bảo truy vấn con vô hướng chỉ có thể trả một dòng: dùng hàm gộp, hoặc lọc theo khóa chính hay cột `UNIQUE`.

---

## 1.3 Truy vấn con trả nhiều dòng: IN

Khách hàng có ít nhất một đơn đã trả tiền. Kết quả thật:

```text
> SELECT name FROM customer WHERE id IN (SELECT customer_id FROM orders WHERE status = 'PAID') ORDER BY id
NAME
----
An
Bình
Dũng
(3 rows)
```

Truy vấn con trả danh sách `1, 2, 4`, câu ngoài lọc khách có mã nằm trong danh sách. `NOT IN` với truy vấn con có bẫy lớn khi gặp `NULL`, xem ghi chú 2.

---

## 1.4 ALL và ANY

So sánh với **mọi** giá trị hoặc **ít nhất một** giá trị của truy vấn con. Kết quả thật, giá phụ kiện là 450, 180 và 750 nghìn:

```text
> SELECT name FROM product WHERE price > ALL (SELECT price FROM product WHERE category_id = 2)
NAME
-----------
Màn hình 24
(1 row)
> SELECT name FROM product WHERE price < ANY (SELECT price FROM product WHERE category_id = 2) ORDER BY id
NAME
--------
Bàn phím
Chuột
Sách SQL
Cáp HDMI
(4 rows)
```

| Viết | Tương đương dễ đọc hơn |
|---|---|
| `> ALL (...)` | `> (SELECT MAX(...))` |
| `< ANY (...)` | `< (SELECT MAX(...))` |
| `= ANY (...)` | `IN (...)` |

`ALL` và `ANY` ít gặp trong code thực tế, nhưng cần đọc được. Lưu ý `> ALL` trên tập rỗng luôn đúng. Kết quả thật:

```text
> SELECT COUNT(*) AS n FROM product WHERE price > ALL (SELECT price FROM product WHERE category_id = 99)
N
-
6
(1 row)
```

Cả sáu sản phẩm đều "lớn hơn tất cả" giá của một danh mục không có sản phẩm nào. Cách viết `> (SELECT MAX(...))` thì ngược lại: `MAX` của tập rỗng là `NULL`, so sánh không đúng, ra 0 dòng. Hai cách viết tưởng tương đương lại khác nhau ở trường hợp biên.

---

## 1.5 Bảng dẫn xuất

Truy vấn con trong `FROM` tạo một **bảng dẫn xuất**, derived table, phải có bí danh. Dùng khi cần lọc hoặc gộp tiếp trên kết quả đã gộp. Trung bình mỗi khách có bao nhiêu đơn. Kết quả thật:

```text
> SELECT AVG(n) AS avg_orders FROM (SELECT customer_id, COUNT(*) AS n FROM orders GROUP BY customer_id) t
AVG_ORDERS
------------
1.5000000000
(1 row)
```

Không viết được `AVG(COUNT(*))` vì không thể lồng hàm gộp. Bảng dẫn xuất gộp hai bước: đếm theo khách, rồi lấy trung bình các con số đó. Lưu ý kết quả là 6 đơn chia 4 khách **có đơn**, Hà không được tính.

Bảng dẫn xuất cũng giải quyết bài toán dùng bí danh trong `WHERE` ở phần 04: bọc câu truy vấn lại, bí danh trở thành cột của bảng dẫn xuất. Ví dụ ở ghi chú 4 phần 06 cũng dùng bảng dẫn xuất để gộp trước rồi nối.

---

## 1.6 Truy vấn con tương quan

Truy vấn con **tương quan**, correlated, tham chiếu tới cột của câu ngoài. Về logic, nó được tính lại **cho từng dòng** của câu ngoài.

Sản phẩm đắt nhất **trong từng danh mục**. Kết quả thật:

```text
> SELECT p.name, p.price, p.category_id FROM product p WHERE p.price = (SELECT MAX(p2.price) FROM product p2 WHERE p2.category_id = p.category_id) ORDER BY p.category_id
NAME        | PRICE      | CATEGORY_ID
------------+------------+------------
Tai nghe    | 750000.00  | 2
Màn hình 24 | 3200000.00 | 3
Sách SQL    | 220000.00  | 4
(3 rows)
```

Với dòng Bàn phím, `p.category_id` là 2, truy vấn con tính giá lớn nhất của danh mục 2 là 750 nghìn, Bàn phím 450 nghìn không bằng nên bị loại. Cáp HDMI có danh mục `NULL`, `p2.category_id = NULL` không khớp dòng nào, `MAX` trả `NULL`, nên cũng bị loại.

Truy vấn con tương quan trong `SELECT` tính một con số cho mỗi dòng. Kết quả thật:

```text
> SELECT c.name, (SELECT COUNT(*) FROM orders o WHERE o.customer_id = c.id) AS orders FROM customer c ORDER BY c.id
NAME | ORDERS
-----+-------
An   | 3
Bình | 1
Chi  | 1
Dũng | 1
Hà   | 0
(5 rows)
```

Hà ra 0 mà không cần `LEFT JOIN`, vì `COUNT` trên tập rỗng là 0. Nhưng nếu truy vấn con trả nhiều dòng thì lỗi ngay. Kết quả thật:

```text
> SELECT c.name, (SELECT o.id FROM orders o WHERE o.customer_id = c.id) AS order_id FROM customer c
ERROR 90053: Scalar subquery contains more than one row
```

Về hiệu năng, "tính lại cho từng dòng" là mô hình logic. Bộ tối ưu của các hệ hiện đại thường viết lại truy vấn tương quan thành phép nối. Khi nghi ngờ, xem kế hoạch thực thi ở phần 09 thay vì đoán.

---

## 1.7 Câu hỏi ôn tập

1. Truy vấn con có thể đặt ở những đâu? Mỗi chỗ trả về dạng gì?
2. Truy vấn con vô hướng trả nhiều dòng thì sao? Trả không dòng nào thì sao?
3. Viết truy vấn tìm sản phẩm rẻ nhất mà không dùng `ORDER BY`.
4. `price > ALL (...)` trên tập rỗng cho kết quả gì?
5. Vì sao không viết được `AVG(COUNT(*))`? Viết lại bằng bảng dẫn xuất.
6. Truy vấn con tương quan là gì? Vì sao Cáp HDMI không có trong kết quả "đắt nhất mỗi danh mục"?
