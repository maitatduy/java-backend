# 1. Hàm gộp

## Mục lục

1. [Từ nhiều dòng thành một giá trị](#11-từ-nhiều-dòng-thành-một-giá-trị)
2. [Ba dạng COUNT](#12-ba-dạng-count)
3. [SUM, AVG, MIN, MAX](#13-sum-avg-min-max)
4. [Hàm gộp bỏ qua NULL](#14-hàm-gộp-bỏ-qua-null)
5. [AVG trên cột số nguyên](#15-avg-trên-cột-số-nguyên)
6. [Gộp trên tập rỗng](#16-gộp-trên-tập-rỗng)
7. [Cột thường cạnh hàm gộp](#17-cột-thường-cạnh-hàm-gộp)
8. [Câu hỏi ôn tập](#18-câu-hỏi-ôn-tập)

---

## 1.1 Từ nhiều dòng thành một giá trị

Các hàm ở phần 04 như `UPPER` hay `ROUND` tính **trên từng dòng**: vào một dòng, ra một giá trị. **Hàm gộp**, aggregate function, tính **trên nhiều dòng**: vào nhiều dòng, ra một giá trị.

```text
price                          SUM(price)
450000                    ┐
180000                    │
3200000                   ├──►  4890000
750000                    │
220000                    │
90000                     ┘
```

| Hàm | Trả về |
|---|---|
| `COUNT` | Số dòng hoặc số giá trị |
| `SUM` | Tổng |
| `AVG` | Trung bình cộng |
| `MIN`, `MAX` | Nhỏ nhất, lớn nhất |

---

## 1.2 Ba dạng COUNT

Kết quả thật trên bảng `customer`, năm khách, Dũng không có thành phố, hai người ở Hà Nội:

```text
> SELECT COUNT(*) AS all_rows, COUNT(city) AS with_city, COUNT(DISTINCT city) AS cities FROM customer
ALL_ROWS | WITH_CITY | CITIES
---------+-----------+-------
5        | 4         | 3
(1 row)
```

| Dạng | Đếm |
|---|---|
| `COUNT(*)` | Số **dòng**, kể cả dòng toàn `NULL` |
| `COUNT(cột)` | Số giá trị **khác `NULL`** của cột |
| `COUNT(DISTINCT cột)` | Số giá trị **khác nhau** và khác `NULL` |

`COUNT(DISTINCT city)` ra 3: Hà Nội, Đà Nẵng, Huế. Khác với `SELECT DISTINCT city` ở phần 04 trả 4 dòng vì tính cả `NULL`.

Chọn đúng dạng theo câu hỏi: "có bao nhiêu khách" là `COUNT(*)`, "bao nhiêu khách đã khai thành phố" là `COUNT(city)`.

---

## 1.3 SUM, AVG, MIN, MAX

Kết quả thật trên bảng `product`:

```text
> SELECT SUM(price) AS total, AVG(price) AS avg_price, MIN(price) AS min_p, MAX(price) AS max_p FROM product
TOTAL      | AVG_PRICE           | MIN_P    | MAX_P
-----------+---------------------+----------+-----------
4890000.00 | 815000.000000000000 | 90000.00 | 3200000.00
(1 row)
```

`MIN` và `MAX` chạy trên mọi kiểu so sánh được, không chỉ số. Kết quả thật:

```text
> SELECT MIN(created_at) AS first_signup, MAX(created_at) AS last_signup FROM customer
FIRST_SIGNUP | LAST_SIGNUP
-------------+------------
2024-01-15   | 2024-05-01
(1 row)
```

`MIN(name)` trả tên đứng đầu theo thứ tự chữ cái, theo quy tắc so sánh của cơ sở dữ liệu.

---

## 1.4 Hàm gộp bỏ qua NULL

Bốn đánh giá: 5 sao, 3 sao, chưa chấm, 4 sao. Kết quả thật:

```text
> SELECT AVG(stars) AS avg_ignore_null, SUM(stars) * 1.0 / COUNT(*) AS avg_null_as_zero, AVG(COALESCE(stars, 0)) AS avg_coalesce FROM rating
AVG_IGNORE_NULL | AVG_NULL_AS_ZERO                          | AVG_COALESCE
----------------+-------------------------------------------+-------------
4.0             | 3.000000000000000000000000000000000000000 | 3.0
(1 row)
```

| Cách tính | Kết quả | Ý nghĩa |
|---|---|---|
| `AVG(stars)` | 4.0 | Trung bình của 3 người **đã chấm**: 12 chia 3 |
| `SUM(stars) / COUNT(*)` | 3.0 | Chia cho cả 4 người: 12 chia 4 |
| `AVG(COALESCE(stars, 0))` | 3.0 | Coi chưa chấm là 0 sao |

Mọi hàm gộp trừ `COUNT(*)` đều **bỏ qua `NULL`**. Con số nào đúng phụ thuộc câu hỏi nghiệp vụ: điểm trung bình của sản phẩm thường là cách thứ nhất, còn "chưa chấm là 0" sẽ kéo điểm xuống sai.

Điều cần nhớ là `AVG(x)` khác `SUM(x) / COUNT(*)` khi cột có `NULL`.

---

## 1.5 AVG trên cột số nguyên

Kết quả thật với cột `stock` kiểu `INT`:

```text
> SELECT AVG(stock) AS avg_stock, AVG(CAST(stock AS DECIMAL(10,2))) AS avg_dec, SUM(stock) * 1.0 / COUNT(*) AS manual FROM product
AVG_STOCK          | AVG_DEC         | MANUAL
-------------------+-----------------+-------------------------------------------
34.166666666666664 | 34.166666666667 | 34.166666666666666666666666666666666666667
(1 row)
```

Trên H2, `AVG` của cột số nguyên trả số thực có phần lẻ. Một số hệ khác, như SQL Server, trả **số nguyên** và cắt mất phần lẻ. Cách viết an toàn trên mọi hệ: ép sang `DECIMAL` trước khi tính trung bình, rồi `ROUND` theo số chữ số cần hiển thị.

---

## 1.6 Gộp trên tập rỗng

Không sản phẩm nào giá trên 99 triệu. Kết quả thật:

```text
> SELECT COUNT(*) AS n, SUM(price) AS s, AVG(price) AS a, MAX(price) AS m FROM product WHERE price > 99999999
N | S    | A    | M
--+------+------+-----
0 | NULL | NULL | NULL
(1 row)
```

`COUNT` của tập rỗng là **0**, còn `SUM`, `AVG`, `MIN`, `MAX` là **`NULL`**. Truy vấn vẫn trả **một dòng**, không phải 0 dòng.

`SUM` ra `NULL` thay vì 0 là nguồn của nhiều lỗi: tổng tiền hiển thị trống, hoặc phép trừ `stock - SUM(...)` ra `NULL` như ở phần 03. Dùng `COALESCE(SUM(x), 0)` khi cần số 0.

---

## 1.7 Cột thường cạnh hàm gộp

Muốn biết sản phẩm nào đắt nhất. Kết quả thật:

```text
> SELECT name, MAX(price) FROM product
ERROR 90016: Column "NAME" must be in the GROUP BY list
```

Hàm gộp biến sáu dòng thành một. Cột `name` có sáu giá trị, hệ quản trị không biết lấy giá trị nào để đặt cạnh `MAX(price)`. Vì vậy câu lệnh bị từ chối.

Cách đúng cho câu hỏi "dòng nào có giá lớn nhất":

```sql
SELECT name, price FROM product ORDER BY price DESC FETCH FIRST 1 ROWS WITH TIES;
```

Hoặc dùng truy vấn con `WHERE price = (SELECT MAX(price) FROM product)`, phần 07, hoặc hàm cửa sổ, phần 08.

MySQL ở một số cấu hình cũ cho phép câu lệnh như trên và trả một `name` tùy ý, kết quả sai mà không báo lỗi. Các bản MySQL mới mặc định bật chế độ `ONLY_FULL_GROUP_BY` để từ chối giống H2.

---

## 1.8 Câu hỏi ôn tập

1. Hàm gộp khác hàm trên từng dòng thế nào?
2. `COUNT(*)`, `COUNT(city)`, `COUNT(DISTINCT city)` khác nhau thế nào? Cho kết quả trên bộ dữ liệu mẫu.
3. Vì sao `AVG(x)` có thể khác `SUM(x) / COUNT(*)`?
4. `SUM` trên tập rỗng trả gì? Hệ quả và cách xử lý?
5. Vì sao `SELECT name, MAX(price) FROM product` bị từ chối? Viết lại cho đúng ý.
6. Cách tính trung bình an toàn trên mọi hệ cho cột số nguyên?
