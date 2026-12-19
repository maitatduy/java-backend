# 2. EXISTS và bẫy NOT IN

## Mục lục

1. [EXISTS: có ít nhất một dòng](#21-exists-có-ít-nhất-một-dòng)
2. [NOT EXISTS](#22-not-exists)
3. [Bẫy NOT IN gặp NULL](#23-bẫy-not-in-gặp-null)
4. [Vì sao NOT IN trả 0 dòng](#24-vì-sao-not-in-trả-0-dòng)
5. [IN, EXISTS hay JOIN](#25-in-exists-hay-join)
6. [Câu hỏi ôn tập](#26-câu-hỏi-ôn-tập)

---

## 2.1 EXISTS: có ít nhất một dòng

`EXISTS (truy vấn con)` đúng khi truy vấn con trả **ít nhất một dòng**, bất kể dòng đó chứa gì. Thường dùng với truy vấn con tương quan. Kết quả thật:

```text
> SELECT c.name FROM customer c WHERE EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id AND o.status = 'PAID') ORDER BY c.id
NAME
----
An
Bình
Dũng
(3 rows)
```

`SELECT 1` là quy ước: danh sách cột bên trong `EXISTS` không quan trọng, chỉ việc có dòng hay không. `EXISTS` chỉ có hai kết quả là đúng hoặc sai, **không bao giờ** `UNKNOWN`. Hệ quản trị cũng có thể dừng ngay khi tìm thấy dòng đầu tiên.

Phép lọc kiểu này gọi là **nửa nối**, semi join: giữ dòng bên trái nếu có cặp bên phải, nhưng không lấy cột bên phải và không nhân dòng.

---

## 2.2 NOT EXISTS

Khách hàng chưa từng đặt đơn. Kết quả thật:

```text
> SELECT c.name FROM customer c WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id) ORDER BY c.id
NAME
----
Hà
(1 row)
```

Cùng kết quả với anti join `LEFT JOIN ... WHERE o.id IS NULL` ở phần 06, nhưng đọc gần với câu hỏi hơn: "khách mà **không tồn tại** đơn nào của họ".

---

## 2.3 Bẫy NOT IN gặp NULL

Sản phẩm chưa từng bán, dùng `NOT IN`. Kết quả thật:

```text
> SELECT name FROM product WHERE id NOT IN (SELECT product_id FROM order_item) ORDER BY id
NAME
--------
Cáp HDMI
(1 row)
```

Đúng. Giờ hỏi danh mục nào chưa có sản phẩm, cùng một mẫu câu. Kết quả thật:

```text
> SELECT name FROM category WHERE id NOT IN (SELECT category_id FROM product) ORDER BY id
NAME
----
(0 rows)
```

**Không dòng nào**, trong khi danh mục Máy tính rõ ràng không có sản phẩm trực tiếp. Viết bằng `NOT EXISTS`. Kết quả thật:

```text
> SELECT name FROM category c WHERE NOT EXISTS (SELECT 1 FROM product p WHERE p.category_id = c.id) ORDER BY id
NAME
--------
Máy tính
(1 row)
```

Khác biệt nằm ở Cáp HDMI: `category_id` của nó là `NULL`, nên danh sách trong `NOT IN` chứa `NULL`. `product_id` trong `order_item` là một phần khóa chính, không thể `NULL`, nên câu đầu tiên may mắn đúng.

---

## 2.4 Vì sao NOT IN trả 0 dòng

`id NOT IN (2, 3, 2, 2, 4, NULL)` được hiểu là:

```text
id <> 2 AND id <> 3 AND id <> 4 AND id <> NULL
```

Với Máy tính, `id = 1`:

```text
TRUE AND TRUE AND TRUE AND UNKNOWN  =  UNKNOWN
```

`WHERE` chỉ giữ `TRUE`, nên Máy tính bị loại. Mọi dòng khác cũng vậy: vế `id <> NULL` luôn là `UNKNOWN`, cả biểu thức không bao giờ `TRUE`. Đây là bảng chân trị ba trị ở phần 04.

`IN` thì không bị ảnh hưởng theo cách này: `id = 1 OR ... OR id = NULL` vẫn `TRUE` nếu có một vế khớp. Kết quả thật khi thêm `NULL` vào danh sách:

```text
> SELECT name FROM customer WHERE id NOT IN (SELECT customer_id FROM orders UNION ALL SELECT NULL)
NAME
----
(0 rows)
> SELECT name FROM customer WHERE id IN (SELECT customer_id FROM orders UNION ALL SELECT NULL) ORDER BY id
NAME
----
An
Bình
Chi
Dũng
(4 rows)
```

Ba cách sửa:

| Cách | Viết |
|---|---|
| Dùng `NOT EXISTS`, khuyên dùng | `WHERE NOT EXISTS (SELECT 1 FROM product p WHERE p.category_id = c.id)` |
| Lọc `NULL` trong truy vấn con | `NOT IN (SELECT category_id FROM product WHERE category_id IS NOT NULL)` |
| Anti join | `LEFT JOIN product p ON ... WHERE p.id IS NULL` |

Cách thứ hai đúng hôm nay nhưng dễ quên khi viết câu mới. Quy tắc an toàn: **không dùng `NOT IN` với truy vấn con**. `NOT IN` với danh sách hằng số tự viết như `NOT IN ('NEW', 'CANCELLED')` thì không sao.

---

## 2.5 IN, EXISTS hay JOIN

Khách hàng có đơn đã trả tiền hoặc đã giao. Viết bằng `JOIN`. Kết quả thật:

```text
> SELECT c.name FROM customer c JOIN orders o ON o.customer_id = c.id WHERE o.status IN ('PAID', 'SHIPPED') ORDER BY c.id
NAME
----
An
An
Bình
Dũng
(4 rows)
```

An xuất hiện hai lần vì có hai đơn thỏa điều kiện, đúng bẫy nhân dòng ở phần 06. Viết bằng `IN` hoặc `EXISTS` thì mỗi khách một lần. Kết quả thật:

```text
> SELECT c.name FROM customer c WHERE c.id IN (SELECT customer_id FROM orders WHERE status IN ('PAID', 'SHIPPED')) ORDER BY c.id
NAME
----
An
Bình
Dũng
(3 rows)
```

| Câu hỏi | Dùng |
|---|---|
| Cần cột của bảng bên phải | `JOIN` |
| Chỉ cần biết **có** cặp hay không | `EXISTS` hoặc `IN` |
| Chỉ cần biết **không có** cặp | `NOT EXISTS` |

Thêm `DISTINCT` vào `JOIN` cũng cho 3 dòng, nhưng đó là sửa triệu chứng: hệ quản trị phải tạo dòng thừa rồi bỏ đi, và người đọc không hiểu ý định. `EXISTS` nói đúng câu hỏi.

Về tốc độ, các hệ hiện đại thường tối ưu `IN` và `EXISTS` thành cùng một kế hoạch. Chọn cách viết theo ý nghĩa, rồi đo nếu nghi ngờ.

---

## 2.6 Câu hỏi ôn tập

1. `EXISTS` đúng khi nào? Vì sao viết `SELECT 1` bên trong?
2. `EXISTS` có thể trả `UNKNOWN` không?
3. Vì sao `NOT IN (SELECT category_id FROM product)` trả 0 dòng? Giải thích bằng logic ba trị.
4. Vì sao `NOT IN (SELECT product_id FROM order_item)` lại đúng?
5. Nêu ba cách sửa bẫy `NOT IN`.
6. Khi nào dùng `JOIN`, khi nào dùng `EXISTS`?
