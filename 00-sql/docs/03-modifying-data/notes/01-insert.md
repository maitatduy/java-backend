# 1. INSERT

## Mục lục

1. [Ba dạng INSERT](#11-ba-dạng-insert)
2. [INSERT nhiều dòng](#12-insert-nhiều-dòng)
3. [Câu lệnh là nguyên tử](#13-câu-lệnh-là-nguyên-tử)
4. [INSERT ... SELECT](#14-insert--select)
5. [Giá trị mặc định](#15-giá-trị-mặc-định)
6. [Lấy lại khóa vừa sinh](#16-lấy-lại-khóa-vừa-sinh)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Ba dạng INSERT

| Dạng | Ví dụ | Dùng khi |
|---|---|---|
| Một dòng | `INSERT INTO t (a, b) VALUES (1, 'x')` | Thêm từng bản ghi |
| Nhiều dòng | `INSERT INTO t (a, b) VALUES (1, 'x'), (2, 'y')` | Nạp dữ liệu mẫu, nhập lô nhỏ |
| Từ truy vấn | `INSERT INTO t (a, b) SELECT ...` | Sao chép, lưu trữ, tổng hợp |

Cả ba đều nên ghi rõ danh sách cột. Cột không có trong danh sách nhận giá trị `DEFAULT`, hoặc `NULL` nếu không có `DEFAULT`.

---

## 1.2 INSERT nhiều dòng

```sql
INSERT INTO customer (id, name, email, created_at) VALUES
  (6, 'Giang', 'giang@example.com', DATE '2024-06-01'),
  (7, 'Hùng',  'hung@example.com',  DATE '2024-06-02');
```

Một câu nhiều dòng nhanh hơn nhiều câu một dòng, vì chỉ phân tích cú pháp một lần và chỉ đi một lượt qua mạng tới máy chủ. Với hàng nghìn dòng từ Java, dùng batch của JDBC.

---

## 1.3 Câu lệnh là nguyên tử

Ba khách mới, trong đó khách thứ hai dùng email `an@example.com` đã có. Kết quả thật:

```text
> INSERT INTO customer (id, name, email, created_at) VALUES (6, 'Giang', 'giang@example.com', DATE '2024-06-01'), (7, 'Hùng', 'an@example.com', DATE '2024-06-02'), (8, 'Khoa', 'khoa@example.com', DATE '2024-06-03')
ERROR 23505: Unique index or primary key violation: "PUBLIC.CONSTRAINT_52 INDEX PUBLIC.CONSTRAINT_INDEX_5 ON PUBLIC.CUSTOMER(EMAIL NULLS FIRST) VALUES ( /* 1 */ 'an@example.com' )"
> SELECT COUNT(*) AS customers FROM customer
CUSTOMERS
---------
5
(1 row)
```

Bảng vẫn 5 khách: **không dòng nào** được thêm, kể cả Giang ở trước dòng lỗi và Khoa ở sau. Một câu lệnh SQL hoặc thành công trọn vẹn, hoặc không thay đổi gì. Tính chất này gọi là **nguyên tử**, atomic.

Muốn nhiều **câu lệnh** cùng thành công hoặc cùng thất bại thì cần giao dịch, ghi chú 4 và phần 10.

---

## 1.4 INSERT ... SELECT

Lưu các sản phẩm hết hàng sang bảng lưu trữ:

```sql
CREATE TABLE product_archive (id INT PRIMARY KEY, name VARCHAR(50), price DECIMAL(12,2));
INSERT INTO product_archive (id, name, price)
SELECT id, name, price FROM product WHERE stock = 0;
```

Kết quả thật:

```text
rows affected: 1
> SELECT * FROM product_archive
ID | NAME     | PRICE
---+----------+----------
4  | Tai nghe | 750000.00
(1 row)
```

Cột trong `SELECT` được ghép với danh sách cột của `INSERT` theo **vị trí**, không theo tên. Đổi thứ tự cột trong `SELECT` mà quên đổi trong `INSERT` thì dữ liệu vào sai cột, và nếu hai cột cùng kiểu thì không có lỗi nào báo.

---

## 1.5 Giá trị mặc định

```sql
CREATE TABLE ticket (
  id         BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  title      VARCHAR(50) NOT NULL,
  created_at TIMESTAMP DEFAULT LOCALTIMESTAMP
);
```

`INSERT INTO ticket DEFAULT VALUES` thêm một dòng với mọi cột lấy giá trị mặc định. Ở đây cột `title` bắt buộc mà không có mặc định nên lỗi. Kết quả thật:

```text
> INSERT INTO ticket DEFAULT VALUES
ERROR 23502: NULL not allowed for column "TITLE"
```

Câu lỗi này vẫn **tiêu tốn** một giá trị của bộ đếm identity. Xem mục 1.6.

---

## 1.6 Lấy lại khóa vừa sinh

Sau khi thêm một dòng có khóa tự sinh, ứng dụng thường cần biết khóa đó, ví dụ để thêm các dòng chi tiết đơn hàng. H2 cho phép đọc kết quả của câu `INSERT` như một bảng bằng `FINAL TABLE`. Kết quả thật:

```text
> SELECT id, title FROM FINAL TABLE (INSERT INTO ticket (title) VALUES ('Lỗi đăng nhập'), ('Chậm trang chủ'))
ID | TITLE
---+---------------
1  | Lỗi đăng nhập
2  | Chậm trang chủ
(2 rows)
```

Sau câu `DEFAULT VALUES` bị lỗi ở mục 1.5, thêm một dòng nữa:

```text
> INSERT INTO ticket (title) VALUES ('ok')
rows affected: 1
> SELECT id, title FROM ticket
ID | TITLE
---+---------------
1  | Lỗi đăng nhập
2  | Chậm trang chủ
4  | ok
(3 rows)
```

Số `3` đã bị câu lỗi lấy mất. Đây là một nguồn lỗ hổng của khóa tự sinh.

| Hệ | Lấy khóa vừa sinh |
|---|---|
| H2 | `SELECT ... FROM FINAL TABLE (INSERT ...)` |
| PostgreSQL | `INSERT ... RETURNING id` |
| MySQL | `LAST_INSERT_ID()` |
| Mọi hệ qua JDBC | `prepareStatement(sql, RETURN_GENERATED_KEYS)` rồi `getGeneratedKeys()` |

Từ Java, cách cuối cùng chạy trên mọi hệ và là cách các framework dùng.

---

## 1.7 Câu hỏi ôn tập

1. Ba dạng `INSERT` là gì? Vì sao luôn ghi danh sách cột?
2. `INSERT` ba dòng mà dòng giữa vi phạm `UNIQUE` thì bao nhiêu dòng được thêm?
3. `INSERT ... SELECT` ghép cột theo tên hay theo vị trí? Rủi ro là gì?
4. `INSERT INTO t DEFAULT VALUES` làm gì? Khi nào lỗi?
5. Vì sao câu `INSERT` lỗi vẫn để lại lỗ hổng trong khóa tự sinh?
6. Kể hai cách lấy khóa vừa sinh trên các hệ khác nhau.
