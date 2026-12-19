# 2. Dạng chuẩn 1 và dạng chuẩn 2

## Mục lục

1. [Các bậc dạng chuẩn](#21-các-bậc-dạng-chuẩn)
2. [Dạng chuẩn 1: giá trị nguyên tử](#22-dạng-chuẩn-1-giá-trị-nguyên-tử)
3. [Nhóm cột lặp lại](#23-nhóm-cột-lặp-lại)
4. [Đưa về dạng chuẩn 1](#24-đưa-về-dạng-chuẩn-1)
5. [Dạng chuẩn 2: không phụ thuộc một phần](#25-dạng-chuẩn-2-không-phụ-thuộc-một-phần)
6. [Đưa order_flat về dạng chuẩn 2](#26-đưa-order_flat-về-dạng-chuẩn-2)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 Các bậc dạng chuẩn

Mỗi dạng chuẩn là một điều kiện, dạng sau chặt hơn dạng trước:

| Dạng chuẩn | Điều kiện thêm | Một câu dễ nhớ |
|---|---|---|
| 1NF | Mỗi ô một giá trị, không nhóm lặp | Không danh sách trong ô |
| 2NF | 1NF và không cột nào phụ thuộc vào **một phần** khóa | Phụ thuộc vào **cả** khóa |
| 3NF | 2NF và không cột không khóa nào phụ thuộc vào cột không khóa khác | Và **chỉ** vào khóa |
| BCNF | Mọi phụ thuộc hàm đều xuất phát từ một siêu khóa | Không ngoại lệ |

Câu tóm tắt quen thuộc trong giới cơ sở dữ liệu: mỗi cột không khóa phải phụ thuộc vào **khóa**, **cả khóa**, và **chỉ khóa**. Ba vế ứng với 1NF, 2NF, 3NF.

Còn các dạng chuẩn 4, 5 xử lý phụ thuộc đa trị, hiếm gặp trong ứng dụng thông thường. Thực tế, thiết kế đạt 3NF hoặc BCNF là mục tiêu.

---

## 2.2 Dạng chuẩn 1: giá trị nguyên tử

Một bảng đạt **1NF** khi mỗi ô chứa **một** giá trị, không phải danh sách hay cấu trúc. Lưu nhiều số điện thoại trong một ô. Kết quả thật:

```text
> INSERT INTO contact_bad VALUES (1, 'An', '0901111111, 0902222222'), (2, 'Bình', '0903333333')
rows affected: 2
> SELECT name FROM contact_bad WHERE phones = '0902222222'
NAME
----
(0 rows)
```

Tìm theo số điện thoại không ra An, dù An có số đó. Phải dùng `LIKE '%0902222222%'`, vừa chậm vừa dễ sai như phần 11 đã thấy với mã khóa học.

"Nguyên tử" phụ thuộc vào cách dùng. Một địa chỉ `'12 Lê Lợi, Huế'` là nguyên tử nếu ứng dụng chỉ hiển thị nó, nhưng không nguyên tử nếu cần lọc theo thành phố. Quy tắc thực tế: nếu cần tìm, lọc, sắp xếp hay nối theo một phần của giá trị, phần đó nên là cột riêng.

---

## 2.3 Nhóm cột lặp lại

Cách "sửa" thường gặp: thêm cột `phone1`, `phone2`, `phone3`. Kết quả thật:

```text
> SELECT name FROM contact_cols WHERE phone1 = '0902222222' OR phone2 = '0902222222' OR phone3 = '0902222222'
NAME
----
An
(1 row)
```

Tìm được, nhưng:

- Mọi truy vấn phải liệt kê đủ ba cột.
- Người có bốn số thì không lưu được. Thêm `phone4` nghĩa là sửa bảng và mọi truy vấn.
- Phần lớn ô là `NULL`.
- Không có `UNIQUE` chung cho ba cột: một số có thể lặp trong `phone1` của người này và `phone2` của người khác.

Nhóm cột lặp lại cũng vi phạm tinh thần của 1NF.

---

## 2.4 Đưa về dạng chuẩn 1

Tách danh sách thành bảng con, một dòng cho mỗi giá trị:

```sql
CREATE TABLE contact (id INT PRIMARY KEY, name VARCHAR(50));
CREATE TABLE contact_phone (
    contact_id INT REFERENCES contact (id),
    phone      VARCHAR(15),
    PRIMARY KEY (contact_id, phone)
);
```

Kết quả thật:

```text
> INSERT INTO contact_phone VALUES (1, '0901111111'), (1, '0902222222'), (2, '0903333333')
rows affected: 3
> SELECT c.name FROM contact c JOIN contact_phone p ON p.contact_id = c.id WHERE p.phone = '0902222222'
NAME
----
An
(1 row)
```

Một điều kiện duy nhất, dùng được chỉ mục, không giới hạn số lượng. Muốn biết số nào là số chính, thêm cột `is_primary` hoặc `type` vào `contact_phone`.

---

## 2.5 Dạng chuẩn 2: không phụ thuộc một phần

2NF chỉ có ý nghĩa với bảng có **khóa ghép**. Một bảng đạt **2NF** khi đạt 1NF và không cột không khóa nào phụ thuộc vào **một phần** của khóa ứng viên.

Bảng `order_flat` có khóa `(order_id, product_name)`. Xét từng cột:

| Cột | Phụ thuộc vào | Vi phạm 2NF? |
|---|---|---|
| `quantity` | `(order_id, product_name)`, cả khóa | Không |
| `order_date` | `order_id`, một phần | Có |
| `customer_name`, `customer_email`, `customer_city` | `order_id`, một phần, qua email | Có |
| `product_price` | `product_name`, một phần | Có |

Phụ thuộc một phần là lý do `order_date` lặp lại ở mỗi dòng của cùng đơn, và giá chuột lặp lại ở mỗi đơn có chuột.

Bảng có khóa chính một cột, như `id`, **tự động** đạt 2NF nếu đã đạt 1NF, vì không có "một phần" nào của khóa.

---

## 2.6 Đưa order_flat về dạng chuẩn 2

Tách mỗi nhóm cột ra bảng có khóa là phần khóa mà chúng phụ thuộc:

```text
order_flat (order_id, product_name, order_date, customer_*, product_price, quantity)
    │
    ├── orders2     (order_id, order_date, customer_name, customer_email, customer_city)
    ├── product2    (product_name, product_price)
    └── order_line2 (order_id, product_name, quantity)
```

Giờ `order_date` lưu một lần mỗi đơn, giá lưu một lần mỗi sản phẩm. Thêm sản phẩm mới không cần đơn hàng.

Nhưng `orders2` vẫn còn vấn đề: thông tin khách lặp lại ở mỗi đơn của An, và bất thường ở mục 1.2 vẫn xảy ra. Đó là việc của 3NF ở ghi chú 3.

---

## 2.7 Câu hỏi ôn tập

1. Nêu điều kiện của 1NF, 2NF, 3NF trong một câu.
2. Vì sao lưu nhiều số điện thoại trong một ô vi phạm 1NF? Nhóm cột `phone1`, `phone2` có giải quyết được không?
3. Một địa chỉ đầy đủ trong một cột có vi phạm 1NF không? Tùy vào điều gì?
4. Phụ thuộc một phần là gì? Vì sao bảng có khóa chính một cột tự động đạt 2NF?
5. Trong `order_flat`, những cột nào vi phạm 2NF? Chúng phụ thuộc vào phần nào của khóa?
6. Sau khi đưa về 2NF, bất thường nào vẫn còn?
