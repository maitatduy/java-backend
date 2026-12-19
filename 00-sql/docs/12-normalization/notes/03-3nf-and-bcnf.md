# 3. Dạng chuẩn 3 và BCNF

## Mục lục

1. [Phụ thuộc bắc cầu](#31-phụ-thuộc-bắc-cầu)
2. [Dạng chuẩn 3](#32-dạng-chuẩn-3)
3. [Tách order_flat hoàn chỉnh](#33-tách-order_flat-hoàn-chỉnh)
4. [Tách không mất thông tin](#34-tách-không-mất-thông-tin)
5. [Ba bất thường biến mất](#35-ba-bất-thường-biến-mất)
6. [BCNF](#36-bcnf)
7. [Cái giá của BCNF](#37-cái-giá-của-bcnf)
8. [Câu hỏi ôn tập](#38-câu-hỏi-ôn-tập)

---

## 3.1 Phụ thuộc bắc cầu

Bảng nhân viên lưu cả thông tin phòng ban:

```text
employee_bad (id, name, dept_id, dept_name, dept_floor)
id → dept_id → dept_name, dept_floor
```

`dept_name` phụ thuộc vào `id` nhưng **qua** `dept_id`, một cột không phải khóa. Đó là **phụ thuộc bắc cầu**. Hậu quả giống hệt bất thường khi sửa. Kết quả thật, sửa tầng của phòng qua một nhân viên:

```text
> UPDATE employee_bad SET dept_floor = 4 WHERE id = 1
rows affected: 1
> SELECT dept_id, dept_name, dept_floor, COUNT(*) AS n FROM employee_bad GROUP BY dept_id, dept_name, dept_floor ORDER BY dept_id, dept_floor
DEPT_ID | DEPT_NAME  | DEPT_FLOOR | N
--------+------------+------------+--
10      | Kỹ thuật   | 3          | 1
10      | Kỹ thuật   | 4          | 1
20      | Kinh doanh | 5          | 1
(3 rows)
```

Phòng Kỹ thuật vừa ở tầng 3 vừa ở tầng 4.

---

## 3.2 Dạng chuẩn 3

Một bảng đạt **3NF** khi đạt 2NF và **không cột không khóa nào phụ thuộc bắc cầu** vào khóa, tức là không cột không khóa nào xác định cột không khóa khác.

Cách sửa: tách phần phụ thuộc bắc cầu ra bảng riêng, khóa là cột trung gian.

```text
employee_bad (id, name, dept_id, dept_name, dept_floor)
    │
    ├── employee   (id, name, dept_id)          dept_id là khóa ngoại
    └── department (dept_id, dept_name, dept_floor)
```

Tương tự với `orders2` ở ghi chú 2: `order_id → customer_email → customer_name, customer_city`. Thông tin khách tách ra bảng `customer`.

---

## 3.3 Tách order_flat hoàn chỉnh

Từ bảng phẳng ban đầu, bốn bảng đạt 3NF, cũng chính là cấu trúc của bộ dữ liệu mẫu:

```sql
CREATE TABLE n_customer (id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email VARCHAR(100) NOT NULL UNIQUE, name VARCHAR(50) NOT NULL, city VARCHAR(50));
CREATE TABLE n_product (id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(50) NOT NULL UNIQUE, price DECIMAL(12,2) NOT NULL);
CREATE TABLE n_orders (id INT PRIMARY KEY,
    customer_id INT NOT NULL REFERENCES n_customer (id), order_date DATE NOT NULL);
CREATE TABLE n_order_item (order_id INT REFERENCES n_orders (id),
    product_id INT REFERENCES n_product (id), quantity INT NOT NULL,
    unit_price DECIMAL(12,2) NOT NULL, PRIMARY KEY (order_id, product_id));
```

Chuyển dữ liệu bằng `INSERT ... SELECT DISTINCT`, đúng cách làm khi tách một bảng cũ. Kết quả thật:

```text
> INSERT INTO n_customer (email, name, city) SELECT DISTINCT customer_email, customer_name, customer_city FROM order_flat ORDER BY customer_email
rows affected: 2
> INSERT INTO n_product (name, price) SELECT DISTINCT product_name, product_price FROM order_flat ORDER BY product_name
rows affected: 4
> INSERT INTO n_orders SELECT DISTINCT f.order_id, c.id, f.order_date FROM order_flat f JOIN n_customer c ON c.email = f.customer_email
rows affected: 3
> INSERT INTO n_order_item SELECT f.order_id, p.id, f.quantity, f.product_price FROM order_flat f JOIN n_product p ON p.name = f.product_name
rows affected: 5
```

Hai khách, bốn sản phẩm, ba đơn, năm dòng đơn. Mỗi sự thật một nơi. Nếu `SELECT DISTINCT` cho khách trả về nhiều dòng hơn số email, dữ liệu cũ đã có bất thường khi sửa, cần làm sạch trước.

---

## 3.4 Tách không mất thông tin

Một cách tách **không mất thông tin**, lossless, khi nối các bảng lại cho **đúng** bảng ban đầu, không thiếu, không thừa. Kiểm tra bằng `EXCEPT` hai chiều như phần 07. Kết quả thật:

```text
> SELECT COUNT(*) AS only_in_flat FROM (SELECT * FROM order_flat EXCEPT SELECT * FROM v_rebuilt) x
ONLY_IN_FLAT
------------
0
(1 row)
> SELECT COUNT(*) AS only_in_rebuilt FROM (SELECT * FROM v_rebuilt EXCEPT SELECT * FROM order_flat) x
ONLY_IN_REBUILT
---------------
0
(1 row)
```

`v_rebuilt` là view nối bốn bảng mới. Hai chiều đều 0: tách đúng.

Tách **sai** thì nối lại sinh ra dòng giả. Bảng gốc có hai dòng: An học SQL, Chi học Java, cả hai ở Hà Nội. Tách thành `(student, city)` và `(course, city)` rồi nối lại theo `city`. Kết quả thật:

```text
> SELECT sc.student, cc.course FROM sc JOIN cc ON cc.city = sc.city ORDER BY 1, 2
STUDENT | COURSE
--------+-------
An      | Java
An      | SQL
Chi     | Java
Chi     | SQL
(4 rows)
```

Hai dòng thành bốn, trong đó hai dòng **sai**. Quy tắc: cột dùng để nối hai phần phải là **khóa** của ít nhất một phần. `city` không xác định được sinh viên hay khóa học nên tách theo nó làm mất thông tin.

---

## 3.5 Ba bất thường biến mất

Lặp lại ba thao tác ở ghi chú 1 trên thiết kế mới. Kết quả thật:

```text
> UPDATE n_customer SET city = 'Hải Phòng' WHERE email = 'an@example.com'
rows affected: 1
> SELECT DISTINCT customer_name, customer_city FROM v_rebuilt ORDER BY customer_name
CUSTOMER_NAME | CUSTOMER_CITY
--------------+--------------
An            | Hải Phòng
Bình          | Đà Nẵng
(2 rows)
> INSERT INTO n_customer (email, name, city) VALUES ('ha@example.com', 'Hà', 'Huế')
rows affected: 1
> INSERT INTO n_product (name, price) VALUES ('Tai nghe', 750000)
rows affected: 1
> DELETE FROM n_order_item WHERE order_id = 103
rows affected: 2
> DELETE FROM n_orders WHERE id = 103
rows affected: 1
> SELECT name, city FROM n_customer ORDER BY id
NAME | CITY
-----+----------
An   | Hải Phòng
Bình | Đà Nẵng
Hà   | Huế
(3 rows)
```

| Bất thường | Bảng phẳng | Sau chuẩn hóa |
|---|---|---|
| Khi sửa | Sửa 2 dòng, An ở hai nơi | Sửa 1 dòng, mọi đơn thấy ngay |
| Khi chèn | Không thêm được khách chưa có đơn | Thêm thẳng vào `n_customer` |
| Khi xóa | Xóa đơn 103 mất luôn Bình | Bình vẫn còn |

---

## 3.6 BCNF

3NF chỉ đòi hỏi về cột **không khóa**. **BCNF**, dạng chuẩn Boyce Codd, chặt hơn: **mọi** phụ thuộc hàm `X → Y` không tầm thường thì X phải là siêu khóa. Hai dạng chỉ khác nhau khi có nhiều khóa ứng viên chồng lên nhau, khá hiếm.

Ví dụ kinh điển: dạy kèm. Mỗi sinh viên học mỗi môn với một giáo viên, mỗi giáo viên chỉ dạy một môn.

```text
tutoring (student, subject, teacher)
student, subject → teacher      khóa chính
teacher → subject               giáo viên chỉ dạy một môn
```

Bảng đạt 3NF vì `subject` là thuộc tính khóa. Nhưng `teacher` không phải siêu khóa mà lại xác định `subject`, nên vi phạm BCNF. Hậu quả: quy tắc "một giáo viên một môn" không được bảo vệ. Kết quả thật:

```text
> INSERT INTO tutoring VALUES ('Dũng', 'Hóa', 'Cô Lan')
rows affected: 1
> SELECT teacher, COUNT(DISTINCT subject) AS subjects FROM tutoring GROUP BY teacher HAVING COUNT(DISTINCT subject) > 1
TEACHER | SUBJECTS
--------+---------
Cô Lan  | 2
(1 row)
```

Cô Lan giờ dạy cả Toán và Hóa. Tách theo BCNF:

```text
teacher_subject (teacher PK, subject)
student_teacher (student, teacher, PK cả hai)
```

Giờ khóa chính chặn quy tắc bị vi phạm. Kết quả thật:

```text
> INSERT INTO teacher_subject VALUES ('Cô Lan', 'Hóa')
ERROR 23505: Unique index or primary key violation: "PUBLIC.CONSTRAINT_6 INDEX PUBLIC.PRIMARY_KEY_6 ON PUBLIC.TEACHER_SUBJECT(TEACHER) ..."
```

---

## 3.7 Cái giá của BCNF

Tách theo BCNF có thể làm **mất một phụ thuộc**. Quy tắc ban đầu "mỗi sinh viên mỗi môn một giáo viên" giờ nằm trải trên hai bảng, không khóa nào bảo vệ nó. Kết quả thật:

```text
> INSERT INTO student_teacher VALUES ('An', 'Thầy Minh')
rows affected: 1
> SELECT st.student, ts.subject, COUNT(*) AS teachers FROM student_teacher st JOIN teacher_subject ts ON ts.teacher = st.teacher GROUP BY st.student, ts.subject HAVING COUNT(*) > 1
STUDENT | SUBJECT | TEACHERS
--------+---------+---------
An      | Toán    | 2
(1 row)
```

An giờ có hai giáo viên Toán: Cô Lan và Thầy Minh.

| Thiết kế | Bảo vệ "giáo viên một môn" | Bảo vệ "sinh viên mỗi môn một giáo viên" |
|---|---|---|
| 3NF, một bảng | Không | Có, khóa chính |
| BCNF, hai bảng | Có, khóa chính | Không |

Không có thiết kế nào bảo vệ cả hai chỉ bằng khóa. Phải chọn bảng nào bảo vệ quy tắc nào, quy tắc còn lại để ứng dụng kiểm tra. Đây là lý do nhiều tài liệu coi **3NF là mục tiêu thực tế**, BCNF khi không mất phụ thuộc quan trọng.

---

## 3.8 Câu hỏi ôn tập

1. Phụ thuộc bắc cầu là gì? Cho ví dụ ngoài bảng nhân viên.
2. Tách `employee_bad` về 3NF.
3. Làm sao kiểm tra một cách tách là không mất thông tin bằng SQL?
4. Vì sao tách theo `city` ở mục 3.4 sinh ra dòng giả? Quy tắc nào giúp tránh?
5. BCNF khác 3NF ở đâu? Giải thích bằng ví dụ dạy kèm.
6. Tách theo BCNF có thể mất gì? Khi đó nên chọn thế nào?
