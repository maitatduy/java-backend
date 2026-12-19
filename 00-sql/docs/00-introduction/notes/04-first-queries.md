# 4. Những câu SQL đầu tiên

## Mục lục

1. [Vòng đời của một bảng](#41-vòng-đời-của-một-bảng)
2. [Tạo bảng](#42-tạo-bảng)
3. [Thêm dữ liệu](#43-thêm-dữ-liệu)
4. [Đọc dữ liệu](#44-đọc-dữ-liệu)
5. [Sửa và xóa](#45-sửa-và-xóa)
6. [Đọc thông báo lỗi](#46-đọc-thông-báo-lỗi)
7. [Script bộ dữ liệu mẫu](#47-script-bộ-dữ-liệu-mẫu)
8. [Câu hỏi ôn tập](#48-câu-hỏi-ôn-tập)

---

## 4.1 Vòng đời của một bảng

```text
CREATE TABLE ──► INSERT ──► SELECT ──► UPDATE ──► DELETE ──► DROP TABLE
   DDL            DML        DQL        DML        DML         DDL
```

Bốn thao tác dữ liệu thường gọi tắt là **CRUD**: Create là `INSERT`, Read là `SELECT`, Update là `UPDATE`, Delete là `DELETE`. Ghi chú này chạy trọn vòng đời trên một bảng `book` nhỏ. Các phần sau đi sâu từng lệnh.

---

## 4.2 Tạo bảng

```sql
CREATE TABLE book (
  id       INT PRIMARY KEY,
  title    VARCHAR(100) NOT NULL,
  author   VARCHAR(50),
  price    DECIMAL(10,2),
  pub_year INT
);
```

| Phần | Nghĩa |
|---|---|
| `INT PRIMARY KEY` | Số nguyên, khóa chính: duy nhất và không rỗng |
| `VARCHAR(100) NOT NULL` | Chuỗi tối đa 100 ký tự, bắt buộc có |
| `DECIMAL(10,2)` | Số thập phân chính xác, 10 chữ số, 2 chữ số sau dấu phẩy, hợp cho tiền |
| Cột không ghi `NOT NULL` | Được phép rỗng |

Cột năm xuất bản đặt tên `pub_year` vì `year` là từ khóa dành riêng của H2, ghi chú 2.

---

## 4.3 Thêm dữ liệu

```sql
INSERT INTO book (id, title, author, price, pub_year) VALUES (1, 'Lập trình Java', 'Minh', 250000, 2021);
INSERT INTO book (id, title, author, price, pub_year) VALUES
  (2, 'Cơ sở dữ liệu', 'Lan', 180000, 2019),
  (3, 'Cấu trúc dữ liệu', 'Minh', 210000, 2023);
```

Kết quả thật:

```text
rows affected: 1
rows affected: 2
```

Luôn ghi rõ danh sách cột sau tên bảng. Câu `INSERT INTO book VALUES (...)` không ghi cột vẫn chạy, nhưng sẽ hỏng hoặc ghi nhầm cột khi bảng được thêm cột hay đổi thứ tự cột.

---

## 4.4 Đọc dữ liệu

```sql
SELECT * FROM book;
```

Kết quả thật:

```text
ID | TITLE            | AUTHOR | PRICE     | PUB_YEAR
---+------------------+--------+-----------+---------
1  | Lập trình Java   | Minh   | 250000.00 | 2021
2  | Cơ sở dữ liệu    | Lan    | 180000.00 | 2019
3  | Cấu trúc dữ liệu | Minh   | 210000.00 | 2023
(3 rows)
```

Chọn cột, lọc dòng và sắp xếp:

```sql
SELECT title, price FROM book WHERE author = 'Minh' ORDER BY price DESC;
```

```text
TITLE            | PRICE
-----------------+----------
Lập trình Java   | 250000.00
Cấu trúc dữ liệu | 210000.00
(2 rows)
```

| Mệnh đề | Vai trò |
|---|---|
| `SELECT title, price` | Chọn cột trả về |
| `FROM book` | Lấy từ bảng nào |
| `WHERE author = 'Minh'` | Giữ dòng thỏa điều kiện |
| `ORDER BY price DESC` | Sắp xếp giảm dần |

`SELECT *` tiện khi thử nghiệm. Trong code ứng dụng nên liệt kê cột cần dùng.

---

## 4.5 Sửa và xóa

Giảm giá 10% cho sách xuất bản trước 2022:

```sql
UPDATE book SET price = price * 0.9 WHERE pub_year < 2022;
SELECT id, price FROM book;
```

Kết quả thật:

```text
rows affected: 2
ID | PRICE
---+----------
1  | 225000.00
2  | 162000.00
3  | 210000.00
(3 rows)
```

Xóa một dòng rồi đếm:

```sql
DELETE FROM book WHERE id = 3;
SELECT COUNT(*) AS so_sach FROM book;
```

```text
rows affected: 1
SO_SACH
-------
2
(1 row)
```

`UPDATE` và `DELETE` **không có `WHERE`** tác động lên **mọi dòng** của bảng. Phần 03 học cách sửa xóa an toàn.

Cuối cùng xóa hẳn bảng. `DROP TABLE` xóa cả cấu trúc lẫn dữ liệu:

```text
> DROP TABLE book
ok
> SELECT * FROM book
ERROR 42S04: Table "BOOK" not found (this database is empty)
```

---

## 4.6 Đọc thông báo lỗi

Mỗi lỗi có **SQLState** năm ký tự, hai ký tự đầu là nhóm lỗi. Kết quả thật khi vi phạm ràng buộc:

```text
> INSERT INTO book (id, title) VALUES (1, 'Trùng khóa')
ERROR 23505: Unique index or primary key violation: "PUBLIC.CONSTRAINT_1 PRIMARY KEY ON PUBLIC.BOOK(ID) ..."
> INSERT INTO book (id, author) VALUES (9, 'Thiếu tên')
ERROR 23502: NULL not allowed for column "TITLE"
```

| SQLState | Nghĩa | Gặp ở |
|---|---|---|
| `42001`, `42000` | Sai cú pháp | Gõ sai từ khóa, dùng từ khóa dành riêng làm tên |
| `42S02`, `42S04` | Không tìm thấy bảng | Sai tên bảng, chưa tạo bảng, sai cơ sở dữ liệu |
| `42S22` | Không tìm thấy cột | Sai tên cột, sai hoa thường khi dùng nháy kép |
| `23505` | Trùng khóa chính hoặc giá trị duy nhất | `INSERT` trùng `id` |
| `23502` | Cột `NOT NULL` nhận giá trị rỗng | Bỏ sót cột bắt buộc |

Nhóm `42` là lỗi của **câu lệnh**, sửa câu SQL. Nhóm `23` là lỗi của **dữ liệu**: câu đúng, nhưng dữ liệu vi phạm ràng buộc. Phân biệt hai nhóm này giúp tìm lỗi nhanh.

---

## 4.7 Script bộ dữ liệu mẫu

Lưu nội dung sau thành `shop.sql`. Từ phần 04 trở đi, mỗi thí nghiệm bắt đầu bằng `RUNSCRIPT FROM 'shop.sql';` trên một cơ sở dữ liệu trong bộ nhớ:

```sql
CREATE TABLE category (
  id        INT PRIMARY KEY,
  name      VARCHAR(50) NOT NULL,
  parent_id INT REFERENCES category(id)
);
CREATE TABLE customer (
  id         INT PRIMARY KEY,
  name       VARCHAR(50) NOT NULL,
  email      VARCHAR(100) NOT NULL UNIQUE,
  city       VARCHAR(50),
  created_at DATE NOT NULL
);
CREATE TABLE product (
  id          INT PRIMARY KEY,
  name        VARCHAR(50) NOT NULL,
  category_id INT REFERENCES category(id),
  price       DECIMAL(12,2) NOT NULL CHECK (price >= 0),
  stock       INT NOT NULL DEFAULT 0
);
CREATE TABLE orders (
  id          INT PRIMARY KEY,
  customer_id INT NOT NULL REFERENCES customer(id),
  order_date  DATE NOT NULL,
  status      VARCHAR(20) NOT NULL
);
CREATE TABLE order_item (
  order_id   INT REFERENCES orders(id),
  product_id INT REFERENCES product(id),
  quantity   INT NOT NULL CHECK (quantity > 0),
  unit_price DECIMAL(12,2) NOT NULL,
  PRIMARY KEY (order_id, product_id)
);
INSERT INTO category VALUES
 (1, 'Máy tính', NULL), (2, 'Phụ kiện', 1), (3, 'Màn hình', 1), (4, 'Sách', NULL);
INSERT INTO customer VALUES
 (1, 'An',   'an@example.com',   'Hà Nội',  DATE '2024-01-15'),
 (2, 'Bình', 'binh@example.com', 'Đà Nẵng', DATE '2024-02-20'),
 (3, 'Chi',  'chi@example.com',  'Hà Nội',  DATE '2024-03-05'),
 (4, 'Dũng', 'dung@example.com', NULL,      DATE '2024-04-10'),
 (5, 'Hà',   'ha@example.com',   'Huế',     DATE '2024-05-01');
INSERT INTO product VALUES
 (1, 'Bàn phím',   2, 450000,  30),
 (2, 'Chuột',      2, 180000,  50),
 (3, 'Màn hình 24', 3, 3200000, 10),
 (4, 'Tai nghe',   2, 750000,  0),
 (5, 'Sách SQL',   4, 220000,  15),
 (6, 'Cáp HDMI',   NULL, 90000, 100);
INSERT INTO orders VALUES
 (101, 1, DATE '2024-06-01', 'PAID'),
 (102, 1, DATE '2024-06-15', 'SHIPPED'),
 (103, 2, DATE '2024-06-20', 'PAID'),
 (104, 3, DATE '2024-07-02', 'CANCELLED'),
 (105, 4, DATE '2024-07-10', 'PAID'),
 (106, 1, DATE '2024-07-21', 'NEW');
INSERT INTO order_item VALUES
 (101, 1, 1, 450000), (101, 2, 2, 180000),
 (102, 3, 1, 3200000),
 (103, 2, 1, 180000), (103, 5, 2, 220000),
 (104, 4, 1, 750000),
 (105, 1, 2, 430000), (105, 3, 1, 3100000), (105, 5, 1, 220000),
 (106, 2, 3, 175000);
```

Các kiểu dữ liệu, `REFERENCES`, `CHECK`, `DEFAULT` trong script được giải thích ở phần 01 và 02. Kiểm tra nạp thành công. Kết quả thật:

```text
> SELECT COUNT(*) AS n FROM orders
N
-
6
(1 row)
```

---

## 4.8 Câu hỏi ôn tập

1. CRUD là gì? Mỗi chữ tương ứng lệnh SQL nào?
2. Vì sao nên ghi rõ danh sách cột trong `INSERT`?
3. `DECIMAL(10,2)` nghĩa là gì?
4. Chuyện gì xảy ra với `DELETE FROM book;`?
5. `DELETE FROM book` và `DROP TABLE book` khác nhau thế nào?
6. SQLState `42S02` và `23505` thuộc nhóm lỗi nào? Hướng sửa khác nhau thế nào?
7. Vì sao bộ dữ liệu mẫu cố ý có khách hàng chưa mua gì?
