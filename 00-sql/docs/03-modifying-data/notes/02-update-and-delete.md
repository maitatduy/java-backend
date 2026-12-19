# 2. UPDATE và DELETE

## Mục lục

1. [UPDATE nhiều cột](#21-update-nhiều-cột)
2. [SET dùng giá trị cũ](#22-set-dùng-giá-trị-cũ)
3. [Ràng buộc là lưới an toàn của UPDATE](#23-ràng-buộc-là-lưới-an-toàn-của-update)
4. [Sửa theo dữ liệu bảng khác](#24-sửa-theo-dữ-liệu-bảng-khác)
5. [NULL trong WHERE](#25-null-trong-where)
6. [DELETE theo điều kiện](#26-delete-theo-điều-kiện)
7. [Không có dòng nào khớp](#27-không-có-dòng-nào-khớp)
8. [Câu hỏi ôn tập](#28-câu-hỏi-ôn-tập)

---

## 2.1 UPDATE nhiều cột

Tăng giá 10% và nhập thêm 5 sản phẩm cho mọi sản phẩm thuộc danh mục phụ kiện:

```sql
UPDATE product SET price = price * 1.1, stock = stock + 5 WHERE category_id = 2;
```

Kết quả thật:

```text
rows affected: 3
> SELECT id, name, price, stock FROM product WHERE category_id = 2 ORDER BY id
ID | NAME     | PRICE     | STOCK
---+----------+-----------+------
1  | Bàn phím | 495000.00 | 35
2  | Chuột    | 198000.00 | 55
4  | Tai nghe | 825000.00 | 5
(3 rows)
```

Viết `stock = stock + 5` thay vì đọc giá trị ra Java, cộng, rồi ghi lại. Cách thứ hai có thể mất cập nhật khi hai request chạy cùng lúc. Phần 10 giải thích kỹ.

---

## 2.2 SET dùng giá trị cũ

Mọi biểu thức trong `SET` đều đọc giá trị **trước khi** câu lệnh chạy. Kết quả thật khi đổi chỗ hai cột:

```text
> INSERT INTO pair VALUES (1, 10, 20)
rows affected: 1
> UPDATE pair SET a = b, b = a
rows affected: 1
> SELECT * FROM pair
ID | A  | B
---+----+---
1  | 20 | 10
(1 row)
```

Trong Java, `a = b; b = a;` cho ra hai giá trị bằng nhau. Trong SQL, `b = a` dùng giá trị `a` cũ là 10, nên hai cột đổi chỗ đúng. Đây là ví dụ cho tư duy tập hợp của SQL: cả câu lệnh tác động cùng lúc, không theo từng bước.

---

## 2.3 Ràng buộc là lưới an toàn của UPDATE

Bộ dữ liệu mẫu không có `CHECK (stock >= 0)`. Kết quả thật khi trừ quá số tồn và trừ số lượng của các đơn `NEW`:

```text
> UPDATE product SET stock = stock - 100 WHERE id = 1
rows affected: 1
> SELECT id, stock FROM product ORDER BY id
ID | STOCK
---+------
1  | -65
...
```

Tồn kho âm được chấp nhận không một lời báo. Nếu bảng có `CHECK (stock >= 0)`, câu `UPDATE` sẽ bị từ chối với lỗi `23513`. Ràng buộc bảo vệ cả `UPDATE` chứ không chỉ `INSERT`.

Bài tập 4 trong phần thực hành yêu cầu thêm ràng buộc này và chạy lại.

---

## 2.4 Sửa theo dữ liệu bảng khác

Lưu trữ các đơn đã hủy của khách ở Hà Nội. Điều kiện nằm ở bảng `customer`, dùng truy vấn con:

```sql
UPDATE orders SET status = 'ARCHIVED'
WHERE customer_id IN (SELECT id FROM customer WHERE city = 'Hà Nội')
  AND status = 'CANCELLED';
```

Kết quả thật: `rows affected: 1`, đơn `104` của Chi chuyển sang `ARCHIVED`.

Giá trị mới cũng có thể tính từ bảng khác bằng **truy vấn con tương quan**: truy vấn con tham chiếu dòng đang được sửa. Trừ tồn kho theo tổng số lượng trong các đơn `NEW`:

```sql
UPDATE product p
SET stock = stock - (
  SELECT COALESCE(SUM(oi.quantity), 0)
  FROM order_item oi JOIN orders o ON o.id = oi.order_id
  WHERE oi.product_id = p.id AND o.status = 'NEW'
);
```

Kết quả thật: `rows affected: 6`. Chuột có đơn `NEW` số lượng 3, tồn kho giảm từ 55 xuống 52. Các sản phẩm khác trừ 0.

`COALESCE(..., 0)` quan trọng: sản phẩm không có trong đơn nào thì `SUM` trả `NULL`, và `stock - NULL` là `NULL`, tồn kho sẽ bị xóa trắng. Phần 05 học về `SUM` và `NULL`, phần 07 học truy vấn con.

| Hệ | Cú pháp `UPDATE` kèm `JOIN` riêng |
|---|---|
| PostgreSQL | `UPDATE t SET ... FROM other WHERE ...` |
| MySQL | `UPDATE t JOIN other ON ... SET ...` |
| Chuẩn SQL, mọi hệ | Truy vấn con như trên, hoặc `MERGE` |

---

## 2.5 NULL trong WHERE

Điền thành phố cho khách chưa có. Kết quả thật:

```text
> UPDATE customer SET city = 'Hà Nội' WHERE city = NULL
rows affected: 0
> UPDATE customer SET city = 'Chưa rõ' WHERE city IS NULL
rows affected: 1
```

`city = NULL` không bao giờ đúng, kể cả khi `city` rỗng, nên câu đầu không sửa gì và **không báo lỗi**. Luôn dùng `IS NULL` và `IS NOT NULL`. Phần 04 giải thích logic ba trị.

---

## 2.6 DELETE theo điều kiện

Xóa các đơn đã lưu trữ. Dòng chi tiết phải xóa trước vì khóa ngoại:

```sql
DELETE FROM order_item WHERE order_id IN (SELECT id FROM orders WHERE status = 'ARCHIVED');
DELETE FROM orders WHERE status = 'ARCHIVED';
```

Kết quả thật: mỗi câu xóa 1 dòng.

Xóa khách hàng không có đơn nào bằng `NOT EXISTS`:

```sql
DELETE FROM customer c
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id);
```

Kết quả thật:

```text
rows affected: 2
> SELECT id, name FROM customer ORDER BY id
ID | NAME
---+-----
1  | An
2  | Bình
4  | Dũng
(3 rows)
```

Hà chưa từng mua, Chi vừa mất đơn duy nhất ở bước trước. Một chuỗi thao tác có thể có hệ quả ngoài dự kiến: xóa đơn đã lưu trữ kéo theo xóa luôn khách hàng. Đây là lý do nên xem trước bằng `SELECT` trước mỗi lần xóa, ghi chú 4.

---

## 2.7 Không có dòng nào khớp

```text
> UPDATE product SET name = 'X' WHERE id = 999
rows affected: 0
```

Không có lỗi. `UPDATE` và `DELETE` không khớp dòng nào là **thành công** với 0 dòng. Ứng dụng muốn báo "không tìm thấy" phải tự kiểm tra số dòng bị ảnh hưởng, ví dụ giá trị trả về của `executeUpdate` trong JDBC.

---

## 2.8 Câu hỏi ôn tập

1. Vì sao nên viết `stock = stock + 5` thay vì tính trong Java rồi ghi lại?
2. `UPDATE pair SET a = b, b = a` cho kết quả gì? Vì sao khác Java?
3. Ràng buộc nào ngăn tồn kho âm? Nó có bảo vệ `UPDATE` không?
4. Vì sao cần `COALESCE(SUM(...), 0)` khi trừ tồn kho theo truy vấn con?
5. `WHERE city = NULL` sửa bao nhiêu dòng? Viết lại cho đúng.
6. Viết câu xóa khách hàng không có đơn nào.
7. `UPDATE` không khớp dòng nào thì có lỗi không? Ứng dụng xử lý thế nào?
