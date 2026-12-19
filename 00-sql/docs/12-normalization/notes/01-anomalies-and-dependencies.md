# 1. Bất thường và phụ thuộc hàm

## Mục lục

1. [Một bảng chứa tất cả](#11-một-bảng-chứa-tất-cả)
2. [Bất thường khi sửa](#12-bất-thường-khi-sửa)
3. [Bất thường khi chèn](#13-bất-thường-khi-chèn)
4. [Bất thường khi xóa](#14-bất-thường-khi-xóa)
5. [Phụ thuộc hàm](#15-phụ-thuộc-hàm)
6. [Tìm phụ thuộc hàm bằng SQL](#16-tìm-phụ-thuộc-hàm-bằng-sql)
7. [Khóa ứng viên](#17-khóa-ứng-viên)
8. [Câu hỏi ôn tập](#18-câu-hỏi-ôn-tập)

---

## 1.1 Một bảng chứa tất cả

Cách thiết kế "tự nhiên" của người mới, hay của một file Excel: một bảng chứa mọi thứ về đơn hàng.

```text
> SELECT * FROM order_flat ORDER BY order_id, product_name
ORDER_ID | ORDER_DATE | CUSTOMER_NAME | CUSTOMER_EMAIL   | CUSTOMER_CITY | PRODUCT_NAME | PRODUCT_PRICE | QUANTITY
---------+------------+---------------+------------------+---------------+--------------+---------------+---------
101      | 2024-06-01 | An            | an@example.com   | Hà Nội        | Bàn phím     | 450000.00     | 1
101      | 2024-06-01 | An            | an@example.com   | Hà Nội        | Chuột        | 180000.00     | 2
102      | 2024-06-15 | An            | an@example.com   | Hà Nội        | Màn hình 24  | 3200000.00    | 1
103      | 2024-06-20 | Bình          | binh@example.com | Đà Nẵng       | Chuột        | 180000.00     | 1
103      | 2024-06-20 | Bình          | binh@example.com | Đà Nẵng       | Sách SQL     | 220000.00     | 2
(5 rows)
```

Khóa chính là `(order_id, product_name)`. Truy vấn rất dễ, không cần nối. Nhưng nhìn kỹ: thông tin của An lặp ba lần, ngày của đơn 101 lặp hai lần, giá chuột lặp hai lần. **Dữ liệu dư thừa** là nguồn gốc của ba loại bất thường.

**Chuẩn hóa**, normalization, là quá trình tách bảng để mỗi sự thật được lưu **đúng một nơi**.

---

## 1.2 Bất thường khi sửa

An chuyển tới Hải Phòng. Ứng dụng sửa theo đơn đang xem. Kết quả thật:

```text
> UPDATE order_flat SET customer_city = 'Hải Phòng' WHERE order_id = 101
rows affected: 2
> SELECT DISTINCT customer_name, customer_city FROM order_flat ORDER BY customer_name, customer_city
CUSTOMER_NAME | CUSTOMER_CITY
--------------+--------------
An            | Hà Nội
An            | Hải Phòng
Bình          | Đà Nẵng
(3 rows)
```

Giờ An ở hai thành phố. Dữ liệu **mâu thuẫn**, và không ai biết giá trị nào đúng. Muốn sửa đúng phải sửa **mọi** dòng của An, và nhớ làm vậy ở mọi chỗ trong mã nguồn.

---

## 1.3 Bất thường khi chèn

Khách hàng mới Hà đăng ký nhưng chưa đặt đơn. Kết quả thật:

```text
> INSERT INTO order_flat (order_id, order_date, customer_name, customer_email, customer_city) VALUES (NULL, CURRENT_DATE, 'Hà', 'ha@example.com', 'Huế')
ERROR 23502: NULL not allowed for column "ORDER_ID"
```

Không lưu được khách hàng nếu chưa có đơn. Tương tự, không lưu được sản phẩm mới chưa ai mua, trừ khi bịa ra một "đơn giả". Kết quả thật:

```text
> INSERT INTO order_flat (order_id, order_date, product_name, product_price) VALUES (0, DATE '1900-01-01', 'Tai nghe', 750000)
rows affected: 1
```

Đơn số 0 ngày 1900 là dữ liệu rác, mọi báo cáo về sau phải nhớ loại nó ra.

---

## 1.4 Bất thường khi xóa

Bình hủy đơn 103, đơn duy nhất của Bình. Kết quả thật:

```text
> DELETE FROM order_flat WHERE order_id = 103
rows affected: 2
> SELECT COUNT(*) AS binh_rows FROM order_flat WHERE customer_email = 'binh@example.com'
BINH_ROWS
---------
0
(1 row)
> SELECT COUNT(*) AS sach_rows FROM order_flat WHERE product_name = 'Sách SQL'
SACH_ROWS
---------
0
(1 row)
```

Xóa một đơn hàng làm mất luôn thông tin khách Bình và sản phẩm Sách SQL, vì chúng chỉ tồn tại bên trong đơn đó.

| Bất thường | Nguyên nhân chung |
|---|---|
| Khi sửa | Một sự thật lưu ở nhiều dòng |
| Khi chèn | Một sự thật không thể tồn tại nếu thiếu sự thật khác |
| Khi xóa | Xóa sự thật này kéo theo mất sự thật khác |

Cả ba đều vì bảng trộn **nhiều chủ đề**: khách hàng, sản phẩm, đơn hàng, dòng đơn.

---

## 1.5 Phụ thuộc hàm

Để nói chính xác "trộn nhiều chủ đề", lý thuyết chuẩn hóa dùng khái niệm **phụ thuộc hàm**, functional dependency.

`X → Y` đọc là "X xác định Y": hai dòng bất kỳ có cùng giá trị X thì **luôn** có cùng giá trị Y. Trong bảng `order_flat`:

| Phụ thuộc hàm | Nghĩa |
|---|---|
| `order_id → order_date, customer_email` | Mỗi đơn có một ngày, một khách |
| `customer_email → customer_name, customer_city` | Mỗi email ứng với một khách |
| `product_name → product_price` | Mỗi sản phẩm có một giá |
| `order_id, product_name → quantity` | Số lượng của một sản phẩm trong một đơn |

Phụ thuộc hàm đến từ **nghiệp vụ**, không phải từ dữ liệu đang có. Dữ liệu chỉ có thể **bác bỏ** một phụ thuộc, không chứng minh được nó. Ví dụ, `product_name → product_price` đúng nếu giá cố định, nhưng sai nếu giá thay đổi theo thời gian. Khi đó giá phải là thuộc tính của dòng đơn, như `unit_price` trong bộ dữ liệu mẫu.

Các dạng chuẩn ở ghi chú 2 và 3 đều nói về một điều: **mọi phụ thuộc hàm nên xuất phát từ khóa**.

---

## 1.6 Tìm phụ thuộc hàm bằng SQL

Kiểm tra `X → Y` trên dữ liệu thật: nhóm theo X, đếm số giá trị Y khác nhau. Nếu nhóm nào có hơn một, phụ thuộc bị vi phạm. Kết quả thật sau bất thường ở mục 1.2:

```text
> SELECT customer_email, COUNT(DISTINCT customer_city) AS cities FROM order_flat GROUP BY customer_email HAVING COUNT(DISTINCT customer_city) > 1
CUSTOMER_EMAIL | CITIES
---------------+-------
an@example.com | 2
(1 row)
```

Trên dữ liệu ban đầu, kiểm tra hai phụ thuộc khác. Kết quả thật:

```text
> SELECT order_id, COUNT(DISTINCT order_date) AS d, COUNT(DISTINCT customer_email) AS c FROM order_flat GROUP BY order_id
ORDER_ID | D | C
---------+---+--
101      | 1 | 1
102      | 1 | 1
103      | 1 | 1
(3 rows)
```

Mọi nhóm đều là 1: dữ liệu phù hợp với `order_id → order_date, customer_email`. Mẫu truy vấn này rất có ích khi tiếp nhận một bảng cũ, hoặc một file nhập từ Excel, và cần tìm cách tách nó.

---

## 1.7 Khóa ứng viên

| Khái niệm | Nghĩa | Trong `order_flat` |
|---|---|---|
| Siêu khóa | Tập cột xác định mọi cột khác | `(order_id, product_name, quantity)` |
| Khóa ứng viên | Siêu khóa tối thiểu, bỏ cột nào cũng không còn là siêu khóa | `(order_id, product_name)` |
| Khóa chính | Khóa ứng viên được chọn | `(order_id, product_name)` |
| Thuộc tính khóa | Cột nằm trong một khóa ứng viên nào đó | `order_id`, `product_name` |

Một bảng có thể có nhiều khóa ứng viên. Bảng `customer` có `id` và `email`, cả hai đều xác định mọi cột khác. Ta chọn `id` làm khóa chính và giữ `email` bằng `UNIQUE`, như phần 11.

---

## 1.8 Câu hỏi ôn tập

1. Kể ba loại bất thường, cho ví dụ mỗi loại trên bảng `order_flat`.
2. Nguyên nhân chung của ba loại bất thường là gì?
3. Phụ thuộc hàm `X → Y` nghĩa là gì? Vì sao dữ liệu không chứng minh được một phụ thuộc hàm?
4. Viết câu SQL kiểm tra `product_name → product_price` trên một bảng.
5. Phân biệt siêu khóa, khóa ứng viên, khóa chính.
6. Vì sao `product_name → product_price` có thể sai trong thực tế?
