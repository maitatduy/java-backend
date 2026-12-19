# 4. Sửa dữ liệu an toàn

## Mục lục

1. [Một câu lệnh, cả bảng](#41-một-câu-lệnh-cả-bảng)
2. [Xem trước bằng SELECT](#42-xem-trước-bằng-select)
3. [Bọc trong giao dịch](#43-bọc-trong-giao-dịch)
4. [Lấy lại dòng đã đổi](#44-lấy-lại-dòng-đã-đổi)
5. [TRUNCATE](#45-truncate)
6. [Xóa theo lô](#46-xóa-theo-lô)
7. [Quy trình sửa dữ liệu trên môi trường thật](#47-quy-trình-sửa-dữ-liệu-trên-môi-trường-thật)
8. [Câu hỏi ôn tập](#48-câu-hỏi-ôn-tập)

---

## 4.1 Một câu lệnh, cả bảng

Định giảm giá sản phẩm phụ kiện nhưng quên dòng `WHERE`:

```sql
UPDATE product SET price = 0;
```

Kết quả thật: `rows affected: 6`, toàn bộ sản phẩm về giá 0. SQL không hỏi lại "bạn có chắc không". Các mục dưới đây là những lớp bảo vệ khỏi tình huống này.

---

## 4.2 Xem trước bằng SELECT

Trước mỗi `UPDATE` hoặc `DELETE`, chạy `SELECT` với **đúng** điều kiện đó:

```sql
SELECT COUNT(*) AS will_change FROM product WHERE category_id = 2;
-- 3: đúng số dòng mong đợi, mới chạy
UPDATE product SET price = price * 0.9 WHERE category_id = 2;
```

Kết quả thật của câu đếm: `3`. Nếu con số khác dự kiến, dừng lại và xem lại điều kiện.

Một thói quen tốt khác: viết `WHERE` trước, rồi mới quay lại viết `UPDATE ... SET`. Câu lệnh dở dang thiếu `SET` thì báo lỗi cú pháp, còn câu dở dang thiếu `WHERE` thì chạy được.

---

## 4.3 Bọc trong giao dịch

Tắt chế độ tự xác nhận, sửa, kiểm tra, rồi mới quyết định. Kết quả thật:

```text
> SET AUTOCOMMIT OFF
ok
> UPDATE product SET price = 0
rows affected: 6
> SELECT COUNT(*) AS zero_price FROM product WHERE price = 0
ZERO_PRICE
----------
6
(1 row)
> ROLLBACK
ok
> SELECT COUNT(*) AS zero_price_after_rollback FROM product WHERE price = 0
ZERO_PRICE_AFTER_ROLLBACK
-------------------------
0
(1 row)
```

| Lệnh | Tác dụng |
|---|---|
| `SET AUTOCOMMIT OFF` | Từ đây các thay đổi chưa được lưu vĩnh viễn, cú pháp của H2 |
| `COMMIT` | Lưu vĩnh viễn mọi thay đổi từ lần xác nhận trước |
| `ROLLBACK` | Hủy mọi thay đổi chưa xác nhận |

Trong lúc chưa `COMMIT`, các dòng đã sửa bị khóa, phiên khác muốn sửa chúng phải chờ. Đừng mở giao dịch rồi bỏ đó đi uống cà phê. Phần 10 học giao dịch đầy đủ.

---

## 4.4 Lấy lại dòng đã đổi

H2 cho phép đọc các dòng bị một câu lệnh tác động. `OLD TABLE` là trạng thái trước, `NEW TABLE` là trạng thái sau. Kết quả thật:

```text
> SELECT id, created FROM OLD TABLE (DELETE FROM event_log WHERE id IN (200, 201))
ID  | CREATED
----+-----------
200 | 2024-07-19
201 | 2024-07-20
(2 rows)
> SELECT id, created FROM NEW TABLE (UPDATE event_log SET created = DATE '2025-01-01' WHERE id = 202)
ID  | CREATED
----+-----------
202 | 2025-01-01
(1 row)
```

Dùng để ghi nhật ký những gì vừa bị xóa, hoặc kiểm tra kết quả ngay trong một bước. PostgreSQL có `RETURNING` cho cùng mục đích: `DELETE FROM t WHERE ... RETURNING *`.

---

## 4.5 TRUNCATE

`TRUNCATE TABLE` xóa **toàn bộ** dòng của bảng, nhanh hơn `DELETE` không `WHERE` vì không xử lý từng dòng. Kết quả thật với bảng có cột identity:

```text
> INSERT INTO log (msg) VALUES ('a'), ('b'), ('c')
rows affected: 3
> DELETE FROM log
rows affected: 3
> INSERT INTO log (msg) VALUES ('after delete')
> SELECT * FROM log
ID | MSG
---+-------------
4  | after delete
(1 row)
> TRUNCATE TABLE log RESTART IDENTITY
ok
> INSERT INTO log (msg) VALUES ('after truncate')
> SELECT * FROM log
ID | MSG
---+---------------
1  | after truncate
(1 row)
```

Bảng đang được khóa ngoại trỏ tới thì không `TRUNCATE` được:

```text
> TRUNCATE TABLE customer
ERROR 90106: Cannot truncate "PUBLIC.CUSTOMER"
```

Điểm nguy hiểm nhất: trên H2, `TRUNCATE` **không hủy được** bằng `ROLLBACK`. Kết quả thật trong cùng một giao dịch:

```text
> DELETE FROM order_item
rows affected: 10
> ROLLBACK
> SELECT COUNT(*) FROM order_item
10
> TRUNCATE TABLE order_item
ok
> ROLLBACK
> SELECT COUNT(*) AS after_truncate_rollback FROM order_item
AFTER_TRUNCATE_ROLLBACK
-----------------------
0
(1 row)
```

| | `DELETE FROM t` | `TRUNCATE TABLE t` |
|---|---|---|
| Lọc bằng `WHERE` | Có | Không, luôn xóa hết |
| Tốc độ trên bảng lớn | Chậm hơn | Nhanh |
| Bảng có khóa ngoại trỏ tới | Được, nếu không còn con | Bị từ chối |
| Đặt lại identity | Không | Có với `RESTART IDENTITY` |
| `ROLLBACK` trên H2 | Được | Không |

Hành vi `ROLLBACK` của `TRUNCATE` khác nhau giữa các hệ: PostgreSQL hủy được, MySQL thì không. Chỉ dùng `TRUNCATE` cho bảng tạm và dữ liệu test.

---

## 4.6 Xóa theo lô

Xóa hàng triệu dòng nhật ký cũ trong một câu lệnh sẽ tạo một giao dịch khổng lồ, khóa nhiều dòng trong thời gian dài. Cách an toàn là xóa từng lô và lặp lại tới khi hết. Trên H2 và chuẩn SQL dùng `FETCH FIRST`. Kết quả thật với 5000 dòng, trong đó 2583 dòng cũ:

```text
> DELETE FROM event_log WHERE created < DATE '2024-06-01' FETCH FIRST 1000 ROWS ONLY
rows affected: 1000
> DELETE FROM event_log WHERE created < DATE '2024-06-01' FETCH FIRST 1000 ROWS ONLY
rows affected: 1000
> SELECT COUNT(*) AS old_left FROM event_log WHERE created < DATE '2024-06-01'
OLD_LEFT
--------
583
(1 row)
```

Chạy thêm một lô nữa thì xóa 583 dòng còn lại. Ứng dụng lặp tới khi số dòng bị xóa bằng 0, mỗi lô một giao dịch ngắn. MySQL dùng `DELETE ... LIMIT 1000`.

---

## 4.7 Quy trình sửa dữ liệu trên môi trường thật

1. Viết `SELECT` với điều kiện, kiểm tra số dòng và nội dung.
2. Sao lưu các dòng sắp sửa: `CREATE TABLE backup_x AS SELECT ... WHERE ...`.
3. Mở giao dịch, chạy `UPDATE` hoặc `DELETE`.
4. So sánh số dòng bị ảnh hưởng với bước 1.
5. Kiểm tra lại bằng `SELECT`. Đúng thì `COMMIT`, sai thì `ROLLBACK`.
6. Câu lệnh nên được người thứ hai đọc lại trước khi chạy, giống như review code.

---

## 4.8 Câu hỏi ôn tập

1. Liệt kê ba lớp bảo vệ khi chạy `UPDATE` trên dữ liệu thật.
2. Vì sao nên viết `WHERE` trước `SET`?
3. `ROLLBACK` hủy những gì? Khi nào không hủy được?
4. `OLD TABLE` và `NEW TABLE` của H2 dùng để làm gì? Tương đương ở PostgreSQL?
5. So sánh `DELETE` không `WHERE` và `TRUNCATE` ở năm điểm.
6. Vì sao xóa hàng triệu dòng nên chia lô?
