# 2. OUTER JOIN

## Mục lục

1. [LEFT JOIN giữ mọi dòng bên trái](#21-left-join-giữ-mọi-dòng-bên-trái)
2. [Đếm cả nhóm rỗng](#22-đếm-cả-nhóm-rỗng)
3. [Tìm dòng không có cặp](#23-tìm-dòng-không-có-cặp)
4. [RIGHT JOIN](#24-right-join)
5. [FULL JOIN và cách thay thế trên H2](#25-full-join-và-cách-thay-thế-trên-h2)
6. [Câu hỏi ôn tập](#26-câu-hỏi-ôn-tập)

---

## 2.1 LEFT JOIN giữ mọi dòng bên trái

`LEFT JOIN`, đầy đủ là `LEFT OUTER JOIN`, giữ **mọi** dòng của bảng bên trái. Dòng nào không có cặp thì các cột của bảng bên phải là `NULL`. Kết quả thật:

```text
> SELECT p.name, c.name AS category FROM product p LEFT JOIN category c ON c.id = p.category_id ORDER BY p.id
NAME        | CATEGORY
------------+---------
Bàn phím    | Phụ kiện
Chuột       | Phụ kiện
Màn hình 24 | Màn hình
Tai nghe    | Phụ kiện
Sách SQL    | Sách
Cáp HDMI    | NULL
(6 rows)
```

So với `INNER JOIN` ở ghi chú 1, Cáp HDMI đã quay lại. Kết hợp với `COALESCE(c.name, 'Chưa phân loại')` từ phần 04 để hiển thị đẹp.

| Phép nối | Dòng bên trái không có cặp | Dòng bên phải không có cặp |
|---|---|---|
| `INNER JOIN` | Bỏ | Bỏ |
| `LEFT JOIN` | Giữ, cột phải là `NULL` | Bỏ |
| `RIGHT JOIN` | Bỏ | Giữ, cột trái là `NULL` |
| `FULL JOIN` | Giữ | Giữ |

Bảng "bên trái" là bảng viết **trước** `LEFT JOIN`. Đổi thứ tự hai bảng là đổi ý nghĩa.

---

## 2.2 Đếm cả nhóm rỗng

Ở phần 05, đếm đơn theo khách bằng `GROUP BY` trên `orders` bỏ sót Hà, người chưa có đơn. Đi từ bảng `customer` bằng `LEFT JOIN`. Kết quả thật:

```text
> SELECT c.name, COUNT(o.id) AS orders, COUNT(*) AS wrong FROM customer c LEFT JOIN orders o ON o.customer_id = c.id GROUP BY c.id, c.name ORDER BY c.id
NAME | ORDERS | WRONG
-----+--------+------
An   | 3      | 3
Bình | 1      | 1
Chi  | 1      | 1
Dũng | 1      | 1
Hà   | 0      | 1
(5 rows)
```

Hà có một dòng sau `LEFT JOIN`, với `o.id` là `NULL`. `COUNT(*)` đếm dòng nên ra **1**, sai. `COUNT(o.id)` bỏ qua `NULL` nên ra **0**, đúng. Khi đếm qua `LEFT JOIN`, luôn đếm một cột không rỗng của bảng bên phải, thường là khóa chính.

`GROUP BY c.id, c.name` nhóm theo cả mã: hai khách trùng tên không bị gộp chung.

---

## 2.3 Tìm dòng không có cặp

Khách hàng nào chưa từng đặt đơn. Kết quả thật:

```text
> SELECT c.name FROM customer c LEFT JOIN orders o ON o.customer_id = c.id WHERE o.id IS NULL
NAME
----
Hà
(1 row)
```

Mẫu này gọi là **anti join**: `LEFT JOIN` rồi giữ những dòng mà phía phải rỗng. Kiểm tra `IS NULL` trên **khóa chính** của bảng bên phải, vì cột đó chỉ `NULL` khi không có cặp. Kiểm tra trên một cột thường có thể rỗng sẵn sẽ cho kết quả sai.

Cách viết tương đương dễ đọc hơn là `NOT EXISTS`, phần 07.

---

## 2.4 RIGHT JOIN

`RIGHT JOIN` giữ mọi dòng của bảng bên phải. Kết quả thật:

```text
> SELECT c.name AS category, p.name AS product FROM product p RIGHT JOIN category c ON c.id = p.category_id ORDER BY c.id, p.id
CATEGORY | PRODUCT
---------+------------
Máy tính | NULL
Phụ kiện | Bàn phím
Phụ kiện | Chuột
Phụ kiện | Tai nghe
Màn hình | Màn hình 24
Sách     | Sách SQL
(6 rows)
```

Máy tính có mặt dù không có sản phẩm trực tiếp, còn Cáp HDMI bị loại vì không có danh mục.

`A RIGHT JOIN B` cho cùng kết quả với `B LEFT JOIN A`. Phần lớn nhóm phát triển chỉ dùng `LEFT JOIN` và đặt bảng "chính" lên trước: đọc từ trên xuống dễ hơn khi mọi phép nối cùng một chiều.

---

## 2.5 FULL JOIN và cách thay thế trên H2

`FULL OUTER JOIN` giữ mọi dòng của **cả hai** bảng. PostgreSQL hỗ trợ. H2 2.4.240 và MySQL thì **không**. Kết quả thật trên H2:

```text
> SELECT c.name AS category, p.name AS product FROM product p FULL OUTER JOIN category c ON c.id = p.category_id ...
ERROR 42000: Syntax error in SQL statement "... FROM product p FULL [*]OUTER JOIN category c ..."
```

Cách thay thế: `LEFT JOIN` theo một chiều, rồi `UNION ALL` thêm các dòng không có cặp của bảng kia. Thêm danh mục Đồ chơi chưa có sản phẩm để thấy rõ:

```sql
SELECT c.name AS category, p.name AS product
FROM product p LEFT JOIN category c ON c.id = p.category_id
UNION ALL
SELECT c.name, NULL
FROM category c
WHERE NOT EXISTS (SELECT 1 FROM product p WHERE p.category_id = c.id)
ORDER BY category NULLS LAST, product;
```

Kết quả thật:

```text
CATEGORY | PRODUCT
---------+------------
Màn hình | Màn hình 24
Máy tính | NULL
Phụ kiện | Bàn phím
Phụ kiện | Chuột
Phụ kiện | Tai nghe
Sách     | Sách SQL
Đồ chơi  | NULL
NULL     | Cáp HDMI
(8 rows)
```

Có cả danh mục không có sản phẩm và sản phẩm không có danh mục. `FULL JOIN` hay gặp khi đối chiếu hai nguồn dữ liệu, ví dụ đơn hàng trong hệ thống và giao dịch từ ngân hàng, để tìm bản ghi chỉ có ở một bên.

---

## 2.6 Câu hỏi ôn tập

1. `LEFT JOIN` khác `INNER JOIN` ở đâu? Cho ví dụ trên bộ dữ liệu mẫu.
2. Vì sao `COUNT(*)` sai còn `COUNT(o.id)` đúng khi đếm đơn qua `LEFT JOIN`?
3. Viết truy vấn tìm sản phẩm chưa từng được bán.
4. Vì sao kiểm tra `IS NULL` nên đặt trên khóa chính của bảng bên phải?
5. Viết lại một `RIGHT JOIN` thành `LEFT JOIN`.
6. H2 có `FULL OUTER JOIN` không? Viết cách thay thế.
