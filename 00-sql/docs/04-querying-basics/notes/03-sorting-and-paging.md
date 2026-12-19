# 3. Sắp xếp và phân trang

## Mục lục

1. [ORDER BY](#31-order-by)
2. [Vị trí của NULL](#32-vị-trí-của-null)
3. [Sắp xếp tiếng Việt](#33-sắp-xếp-tiếng-việt)
4. [Lấy N dòng đầu](#34-lấy-n-dòng-đầu)
5. [Phân trang bằng OFFSET](#35-phân-trang-bằng-offset)
6. [Thứ tự phải xác định](#36-thứ-tự-phải-xác-định)
7. [Phân trang keyset](#37-phân-trang-keyset)
8. [Câu hỏi ôn tập](#38-câu-hỏi-ôn-tập)

---

## 3.1 ORDER BY

```sql
SELECT name, category_id, price FROM product ORDER BY category_id, price DESC;
```

Kết quả thật:

```text
NAME        | CATEGORY_ID | PRICE
------------+-------------+-----------
Cáp HDMI    | NULL        | 90000.00
Tai nghe    | 2           | 750000.00
Bàn phím    | 2           | 450000.00
Chuột       | 2           | 180000.00
Màn hình 24 | 3           | 3200000.00
Sách SQL    | 4           | 220000.00
(6 rows)
```

Sắp theo `category_id` tăng dần trước, trong cùng danh mục thì theo `price` giảm dần. `ASC` là mặc định, `DESC` là giảm dần, và mỗi cột có chiều riêng.

| Cách viết | Ví dụ | Ghi chú |
|---|---|---|
| Tên cột | `ORDER BY price` | Rõ ràng nhất |
| Bí danh | `ORDER BY sale DESC` | Dùng được vì `ORDER BY` xử lý sau `SELECT` |
| Số thứ tự cột | `ORDER BY 2 DESC` | Ngắn, nhưng dễ sai khi sửa danh sách cột |
| Biểu thức | `ORDER BY price * stock` | |

Không có `ORDER BY` thì **không có thứ tự**. Thứ tự bạn thấy hôm nay có thể đổi ngày mai khi dữ liệu tăng, khi thêm chỉ mục hay khi nâng cấp phiên bản.

---

## 3.2 Vị trí của NULL

Kết quả thật trên H2:

```text
> SELECT name, city FROM customer ORDER BY city
Dũng | NULL
Hà   | Huế
An   | Hà Nội
Chi  | Hà Nội
Bình | Đà Nẵng
> SELECT name, city FROM customer ORDER BY city DESC
Bình | Đà Nẵng
...
Dũng | NULL
> SELECT name, city FROM customer ORDER BY city NULLS LAST
Hà   | Huế
...
Dũng | NULL
```

H2 coi `NULL` nhỏ hơn mọi giá trị: đứng đầu khi tăng dần, cuối khi giảm dần. PostgreSQL làm ngược lại, coi `NULL` lớn hơn mọi giá trị. Khi vị trí của `NULL` quan trọng, ghi rõ `NULLS FIRST` hoặc `NULLS LAST`.

---

## 3.3 Sắp xếp tiếng Việt

Kết quả trên cũng cho thấy một chuyện lạ: `Huế` đứng trước `Hà Nội`, `Đà Nẵng` đứng cuối. Mặc định H2 so sánh theo mã Unicode của từng ký tự: chữ `à` có mã lớn hơn `u`, chữ `Đ` có mã lớn hơn mọi chữ cái không dấu.

H2 cho phép chọn quy tắc so sánh tiếng Việt bằng `SET COLLATION VI`, phải đặt **trước khi tạo bảng**. Kết quả thật trên cùng năm thành phố:

```text
Mặc định              SET COLLATION VI
Bến Tre               Bến Tre
Cần Thơ               Cần Thơ
Huế                   Đà Nẵng
Hà Nội                Hà Nội
Đà Nẵng               Huế
```

Mỗi hệ có cách khai báo quy tắc so sánh riêng, thường đặt khi tạo cơ sở dữ liệu hoặc từng cột. Quy tắc so sánh ảnh hưởng tới `ORDER BY`, `=`, `UNIQUE` và chỉ mục, nên phải chọn từ đầu.

---

## 3.4 Lấy N dòng đầu

Kết quả thật, hai sản phẩm đắt nhất:

```text
> SELECT name, price FROM product ORDER BY price DESC FETCH FIRST 2 ROWS ONLY
NAME        | PRICE
------------+-----------
Màn hình 24 | 3200000.00
Tai nghe    | 750000.00
(2 rows)
```

`LIMIT 2` cho cùng kết quả trên H2, PostgreSQL, MySQL. `FETCH FIRST ... ROWS ONLY` là chuẩn.

`FETCH FIRST n ROWS WITH TIES` lấy thêm các dòng **bằng** dòng cuối cùng về giá trị sắp xếp. Kết quả thật trên bảng có `a` và `b` cùng giá 100, `c` giá 50:

```text
> SELECT name FROM p2 ORDER BY price DESC FETCH FIRST 1 ROWS WITH TIES
NAME
----
a
b
(2 rows)
```

Xin 1 dòng nhưng nhận 2, vì `b` đồng hạng với `a`. Hữu ích cho câu hỏi "ai đứng đầu" mà không muốn loại người đồng hạng một cách ngẫu nhiên.

Lấy N dòng đầu mà **không** có `ORDER BY` thì được N dòng bất kỳ.

---

## 3.5 Phân trang bằng OFFSET

Trang thứ hai, mỗi trang 2 sản phẩm:

```text
> SELECT id, name FROM product ORDER BY id OFFSET 2 ROWS FETCH NEXT 2 ROWS ONLY
ID | NAME
---+------------
3  | Màn hình 24
4  | Tai nghe
(2 rows)
```

Trang `p`, đánh số từ 1, kích thước `n`: `OFFSET (p - 1) * n ROWS FETCH NEXT n ROWS ONLY`. Dạng `LIMIT n OFFSET k` cũng chạy trên H2, PostgreSQL, MySQL.

Vấn đề của `OFFSET`: để bỏ qua `k` dòng, hệ quản trị vẫn phải **đọc** `k` dòng đó. Thí nghiệm trên bảng một triệu bài viết, mỗi truy vấn chạy với một giá trị khác nhau để tránh bộ đệm kết quả của H2. Kết quả thật:

| Truy vấn | Thời gian |
|---|---|
| `OFFSET 11` tới `13` | 0 tới 1 ms |
| `OFFSET 900001` tới `900006` | 80 tới 151 ms |

Trang càng sâu càng chậm. Số đo cụ thể thay đổi giữa các lần chạy và các máy, nhưng xu hướng tăng theo độ sâu thì luôn đúng.

Một vấn đề nữa: nếu có dòng mới được thêm vào giữa hai lần chuyển trang, các dòng bị đẩy xuống và người dùng thấy một dòng hai lần, hoặc bỏ lỡ một dòng.

---

## 3.6 Thứ tự phải xác định

Phân trang theo `ORDER BY score` khi nhiều dòng cùng `score`: thứ tự giữa các dòng đồng hạng **không xác định**, và hai lần truy vấn hai trang liên tiếp có thể xếp chúng khác nhau. Người dùng thấy trùng hoặc thiếu dòng giữa các trang.

Sửa bằng cách thêm một cột duy nhất vào cuối `ORDER BY` để phá thế hòa. Kết quả thật trên 12 bài đầu:

```text
> SELECT id, score FROM post WHERE id <= 12 ORDER BY score DESC, id FETCH FIRST 5 ROWS ONLY
ID | SCORE
---+------
2  | 4
7  | 4
12 | 4
4  | 3
9  | 3
(5 rows)
```

Ba bài cùng điểm 4 luôn xếp theo `id`. Quy tắc: `ORDER BY` dùng cho phân trang phải kết thúc bằng một cột duy nhất, thường là khóa chính.

---

## 3.7 Phân trang keyset

Thay vì "bỏ qua 900000 dòng", hãy nói "lấy các dòng **sau** dòng cuối cùng của trang trước":

```sql
-- trang trước kết thúc ở id = 900000
SELECT id FROM post WHERE id > 900000 ORDER BY id FETCH FIRST 3 ROWS ONLY;
```

Hệ quản trị dùng chỉ mục của khóa chính để nhảy thẳng tới `id = 900000`. Kết quả thật, cùng bảng một triệu dòng:

| Truy vấn | Thời gian |
|---|---|
| `OFFSET 900001` tới `900006` | 80 tới 151 ms |
| `WHERE id > 900001` tới `900006` | 0 tới 5 ms |

Với sắp xếp nhiều cột, điều kiện keyset so sánh cả bộ giá trị: `WHERE (score, id) < (4, 12) ORDER BY score DESC, id DESC`.

| | `OFFSET` | Keyset |
|---|---|---|
| Nhảy tới trang bất kỳ | Có | Không, chỉ trang sau, trang trước |
| Tốc độ trang sâu | Chậm dần | Không đổi |
| Dòng mới chen vào | Trùng hoặc thiếu | Ổn định |
| Hợp với | Danh sách quản trị ít trang | Cuộn vô hạn, API, xuất dữ liệu lớn |

---

## 3.8 Câu hỏi ôn tập

1. Không có `ORDER BY` thì dòng trả về theo thứ tự nào?
2. Trên H2, `NULL` đứng đầu hay cuối khi sắp tăng dần? PostgreSQL thì sao?
3. Vì sao `Đà Nẵng` đứng sau `Huế` với quy tắc so sánh mặc định?
4. `FETCH FIRST 1 ROWS WITH TIES` khác `FETCH FIRST 1 ROWS ONLY` thế nào?
5. Viết câu lấy trang 3, mỗi trang 20 dòng.
6. Vì sao `OFFSET` lớn chậm? Phân trang keyset giải quyết thế nào?
7. Vì sao `ORDER BY` để phân trang phải kết thúc bằng cột duy nhất?
