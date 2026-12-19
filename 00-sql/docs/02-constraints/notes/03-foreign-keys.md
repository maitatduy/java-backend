# 3. Khóa ngoại

## Mục lục

1. [Dữ liệu mồ côi](#31-dữ-liệu-mồ-côi)
2. [Khai báo khóa ngoại](#32-khai-báo-khóa-ngoại)
3. [Hai hướng bảo vệ, hai mã lỗi](#33-hai-hướng-bảo-vệ-hai-mã-lỗi)
4. [Khóa ngoại rỗng](#34-khóa-ngoại-rỗng)
5. [Cột được trỏ tới phải duy nhất](#35-cột-được-trỏ-tới-phải-duy-nhất)
6. [Xóa bảng cha](#36-xóa-bảng-cha)
7. [Khóa ngoại và chỉ mục](#37-khóa-ngoại-và-chỉ-mục)
8. [Thứ tự tạo bảng và nạp dữ liệu](#38-thứ-tự-tạo-bảng-và-nạp-dữ-liệu)
9. [Câu hỏi ôn tập](#39-câu-hỏi-ôn-tập)

---

## 3.1 Dữ liệu mồ côi

Bảng `orders` có cột `customer_id`. Nếu không có ràng buộc, có thể xảy ra:

- Đơn hàng trỏ tới khách hàng số 99 không tồn tại.
- Xóa khách hàng 1, các đơn hàng của khách đó vẫn còn và trỏ vào khoảng trống.

Những dòng trỏ tới nơi không tồn tại gọi là dữ liệu **mồ côi**. Truy vấn nối bảng sẽ âm thầm bỏ sót chúng, báo cáo doanh thu bị lệch mà không ai biết. **Khóa ngoại** chặn cả hai tình huống.

---

## 3.2 Khai báo khóa ngoại

```sql
CREATE TABLE customer (id INT PRIMARY KEY, name VARCHAR(20));
CREATE TABLE orders (
  id          INT PRIMARY KEY,
  customer_id INT,
  CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES customer(id)
);
```

Thuật ngữ:

| Thuật ngữ | Trong ví dụ |
|---|---|
| Bảng cha, bảng được tham chiếu | `customer` |
| Bảng con, bảng tham chiếu | `orders` |
| Cột khóa ngoại | `orders.customer_id` |
| Cột được trỏ tới | `customer.id` |

Cách viết ngắn ngay trên cột, như trong bộ dữ liệu mẫu:

```sql
customer_id INT NOT NULL REFERENCES customer(id)
```

---

## 3.3 Hai hướng bảo vệ, hai mã lỗi

Khách hàng 1 có hai đơn hàng, khách hàng 2 chưa có đơn nào. Kết quả thật:

```text
> INSERT INTO orders VALUES (103, 99)
ERROR 23506: Referential integrity constraint violation: "FK_ORDERS_CUSTOMER: PUBLIC.ORDERS FOREIGN KEY(CUSTOMER_ID) REFERENCES PUBLIC.CUSTOMER(ID) (99)"
> DELETE FROM customer WHERE id = 1
ERROR 23503: Referential integrity constraint violation: "FK_ORDERS_CUSTOMER: PUBLIC.ORDERS FOREIGN KEY(CUSTOMER_ID) REFERENCES PUBLIC.CUSTOMER(ID) (1)"
> DELETE FROM customer WHERE id = 2
rows affected: 1
> UPDATE customer SET id = 10 WHERE id = 1
ERROR 23503: Referential integrity constraint violation: "FK_ORDERS_CUSTOMER: PUBLIC.ORDERS FOREIGN KEY(CUSTOMER_ID) REFERENCES PUBLIC.CUSTOMER(ID) (1)"
```

| Thao tác | Trên bảng | Kết quả | Mã lỗi H2 |
|---|---|---|---|
| Thêm con trỏ tới cha không tồn tại | Con | Từ chối | `23506` |
| Xóa cha còn con | Cha | Từ chối | `23503` |
| Đổi khóa của cha còn con | Cha | Từ chối | `23503` |
| Xóa cha không có con | Cha | Cho phép | |

Hai mã lỗi khác nhau giúp ứng dụng báo đúng: `23506` là "khách hàng không tồn tại", `23503` là "không xóa được vì khách còn đơn hàng". Mã chính xác có thể khác giữa các hệ, nhưng đều thuộc nhóm `23`.

---

## 3.4 Khóa ngoại rỗng

```text
> INSERT INTO orders VALUES (104, NULL)
rows affected: 1
```

Khóa ngoại rỗng **không** bị kiểm tra: dòng không trỏ tới đâu cả. Điều này hợp lý cho quan hệ tùy chọn, ví dụ sản phẩm chưa xếp danh mục, nhân viên chưa có người quản lý.

Nếu quan hệ là bắt buộc, như mọi đơn hàng phải có khách, thêm `NOT NULL` cho cột khóa ngoại. Bộ dữ liệu mẫu khai báo `orders.customer_id INT NOT NULL REFERENCES customer(id)`, còn `product.category_id` cho phép rỗng.

---

## 3.5 Cột được trỏ tới phải duy nhất

Kết quả thật khi trỏ tới cột không có `PRIMARY KEY` hay `UNIQUE`:

```text
> CREATE TABLE tag (name VARCHAR(20))
ok
> CREATE TABLE post_tag (tag_name VARCHAR(20) REFERENCES tag(name))
ERROR 90057: Constraint "PRIMARY KEY | UNIQUE (NAME)" not found
```

Khóa ngoại phải trỏ tới **đúng một** dòng cha, nên cột được trỏ tới phải là khóa chính hoặc có `UNIQUE`. Kiểu dữ liệu của hai cột cũng nên giống nhau: `BIGINT` trỏ tới `BIGINT`.

---

## 3.6 Xóa bảng cha

```text
> DROP TABLE customer
ERROR 90107: Cannot drop "CUSTOMER" because "FK_ORDERS_CUSTOMER" depends on it
```

Phải xóa bảng con trước, hoặc xóa ràng buộc khóa ngoại trước. Khi dọn dẹp cơ sở dữ liệu thử nghiệm, xóa bảng theo thứ tự ngược với thứ tự tạo.

---

## 3.7 Khóa ngoại và chỉ mục

Mỗi lần xóa khách hàng, hệ quản trị phải tìm xem có đơn hàng nào trỏ tới khách đó không. Không có chỉ mục trên `orders.customer_id` thì phải quét cả bảng `orders`.

H2 tự tạo chỉ mục cho cột khóa ngoại. Kết quả thật:

```text
> SELECT INDEX_NAME, INDEX_TYPE_NAME FROM INFORMATION_SCHEMA.INDEXES WHERE TABLE_NAME = 'ORDERS'
INDEX_NAME                 | INDEX_TYPE_NAME
---------------------------+----------------
PRIMARY_KEY_8              | PRIMARY KEY
FK_ORDERS_CUSTOMER_INDEX_8 | INDEX
(2 rows)
```

MySQL với InnoDB cũng tự tạo. PostgreSQL **không** tự tạo chỉ mục cho cột khóa ngoại: bạn phải tự tạo. Cột khóa ngoại còn thường xuất hiện trong `JOIN` và `WHERE`, nên gần như luôn cần chỉ mục. Phần 09 đo tác dụng của chỉ mục.

---

## 3.8 Thứ tự tạo bảng và nạp dữ liệu

Khóa ngoại tạo ra thứ tự bắt buộc:

```text
Tạo bảng:     customer ──► orders ──► order_item
Nạp dữ liệu:  customer ──► orders ──► order_item
Xóa dữ liệu:  order_item ──► orders ──► customer
Xóa bảng:     order_item ──► orders ──► customer
```

Script bộ dữ liệu mẫu tạo và nạp theo đúng thứ tự cha trước con. Nạp sai thứ tự sẽ gặp lỗi `23506`.

---

## 3.9 Câu hỏi ôn tập

1. Dữ liệu mồ côi là gì? Nó gây hại thế nào cho báo cáo?
2. Khóa ngoại chặn những thao tác nào trên bảng cha và bảng con?
3. Phân biệt mã `23506` và `23503` trên H2.
4. Khóa ngoại có cho phép `NULL` không? Khi nào cần thêm `NOT NULL`?
5. Vì sao cột được trỏ tới phải là khóa chính hoặc `UNIQUE`?
6. Vì sao cột khóa ngoại cần chỉ mục? Hệ nào không tự tạo?
7. Sắp xếp thứ tự xóa ba bảng `customer`, `orders`, `order_item`.
