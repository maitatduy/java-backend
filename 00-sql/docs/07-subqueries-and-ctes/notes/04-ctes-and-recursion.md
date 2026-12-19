# 4. CTE và CTE đệ quy

## Mục lục

1. [WITH: đặt tên cho truy vấn con](#41-with-đặt-tên-cho-truy-vấn-con)
2. [Nhiều CTE nối tiếp](#42-nhiều-cte-nối-tiếp)
3. [CTE đệ quy hoạt động thế nào](#43-cte-đệ-quy-hoạt-động-thế-nào)
4. [Duyệt cây danh mục từ trên xuống](#44-duyệt-cây-danh-mục-từ-trên-xuống)
5. [Đi ngược lên gốc và lấy cả cây con](#45-đi-ngược-lên-gốc-và-lấy-cả-cây-con)
6. [Sinh dãy số và dãy ngày](#46-sinh-dãy-số-và-dãy-ngày)
7. [Chu trình và vòng lặp vô hạn](#47-chu-trình-và-vòng-lặp-vô-hạn)
8. [Câu hỏi ôn tập](#48-câu-hỏi-ôn-tập)

---

## 4.1 WITH: đặt tên cho truy vấn con

**CTE**, common table expression, là truy vấn con được đặt tên ở **đầu** câu lệnh bằng `WITH`, rồi dùng như một bảng:

```sql
WITH paid_customer AS (
  SELECT DISTINCT customer_id FROM orders WHERE status = 'PAID'
)
SELECT c.name FROM customer c JOIN paid_customer p ON p.customer_id = c.id;
```

So với bảng dẫn xuất lồng trong `FROM`:

| | Bảng dẫn xuất | CTE |
|---|---|---|
| Vị trí | Lồng giữa câu lệnh | Đầu câu lệnh, đọc từ trên xuống |
| Dùng lại nhiều lần trong câu | Phải viết lại | Gọi lại theo tên |
| Đệ quy | Không | Có, với `WITH RECURSIVE` |
| Phạm vi | Một câu lệnh | Một câu lệnh, không lưu lại |

CTE không phải bảng tạm: nó chỉ tồn tại trong câu lệnh chứa nó. Muốn dùng lại ở nhiều câu lệnh, tạo `VIEW` ở phần 10.

---

## 4.2 Nhiều CTE nối tiếp

Doanh thu mỗi khách, kể cả khách chưa mua, không tính đơn hủy. Mỗi CTE là một bước, CTE sau dùng được CTE trước:

```sql
WITH order_total AS (
  SELECT order_id, SUM(quantity * unit_price) AS total
  FROM order_item GROUP BY order_id
),
customer_revenue AS (
  SELECT o.customer_id, SUM(t.total) AS revenue
  FROM orders o JOIN order_total t ON t.order_id = o.id
  WHERE o.status <> 'CANCELLED'
  GROUP BY o.customer_id
)
SELECT c.name, COALESCE(r.revenue, 0) AS revenue
FROM customer c LEFT JOIN customer_revenue r ON r.customer_id = c.id
ORDER BY revenue DESC, c.id;
```

Kết quả thật:

```text
NAME | REVENUE
-----+-----------
An   | 4535000.00
Dũng | 4180000.00
Bình | 620000.00
Chi  | 0
Hà   | 0
(5 rows)
```

Câu này gói gọn bài học của ba phần: gộp trước rồi nối ở phần 06, `LEFT JOIN` giữ khách không có đơn, `COALESCE` cho tổng rỗng ở phần 05. Viết bằng bảng dẫn xuất lồng hai tầng cũng được, nhưng khó đọc hơn nhiều. Mỗi CTE kiểm tra được riêng: đổi câu cuối thành `SELECT * FROM order_total` để xem bước đầu.

---

## 4.3 CTE đệ quy hoạt động thế nào

CTE đệ quy gồm hai phần nối bằng `UNION ALL`:

```sql
WITH RECURSIVE n (x) AS (
  SELECT 1                                  -- phần neo: chạy một lần
  UNION ALL
  SELECT x + 1 FROM n WHERE x < 5           -- phần đệ quy: gọi lại chính n
)
SELECT x FROM n;
```

Kết quả thật: 1, 2, 3, 4, 5.

```text
Vòng 0: phần neo                      -> {1}
Vòng 1: phần đệ quy trên {1}          -> {2}
Vòng 2: phần đệ quy trên {2}          -> {3}
...
Vòng 4: phần đệ quy trên {4}          -> {5}
Vòng 5: phần đệ quy trên {5}, 5 < 5 sai -> {}  dừng
Kết quả: hợp tất cả các vòng
```

Mỗi vòng, phần đệ quy chỉ nhìn thấy các dòng **mới sinh ở vòng trước**, không phải toàn bộ kết quả. Vòng lặp dừng khi một vòng không sinh thêm dòng nào. Điều kiện dừng như `x < 5` là bắt buộc: thiếu nó là vòng lặp vô hạn.

PostgreSQL, MySQL và H2 đều cần từ khóa `RECURSIVE`. Danh sách cột sau tên CTE nên ghi rõ.

---

## 4.4 Duyệt cây danh mục từ trên xuống

Tự nối ở phần 06 chỉ lên được một tầng. Thêm hai tầng nữa: Bàn phím cơ là con của Phụ kiện, Switch là con của Bàn phím cơ. CTE đệ quy duyệt cây sâu bao nhiêu cũng được:

```sql
WITH RECURSIVE tree (id, name, parent_id, depth, path) AS (
  SELECT id, name, parent_id, 0, CAST(name AS VARCHAR(200))
  FROM category WHERE parent_id IS NULL
  UNION ALL
  SELECT c.id, c.name, c.parent_id, t.depth + 1, t.path || ' > ' || c.name
  FROM category c JOIN tree t ON c.parent_id = t.id
)
SELECT id, REPEAT('  ', depth) || name AS name, depth, path
FROM tree ORDER BY path;
```

Kết quả thật:

```text
ID | NAME            | DEPTH | PATH
---+-----------------+-------+-------------------------------------------
1  | Máy tính        | 0     | Máy tính
3  |   Màn hình      | 1     | Máy tính > Màn hình
2  |   Phụ kiện      | 1     | Máy tính > Phụ kiện
5  |     Bàn phím cơ | 2     | Máy tính > Phụ kiện > Bàn phím cơ
6  |       Switch    | 3     | Máy tính > Phụ kiện > Bàn phím cơ > Switch
4  | Sách            | 0     | Sách
(6 rows)
```

| Thành phần | Vai trò |
|---|---|
| Phần neo `parent_id IS NULL` | Bắt đầu từ các gốc |
| `JOIN tree t ON c.parent_id = t.id` | Tìm con của các dòng vòng trước |
| `depth + 1` | Đếm tầng, dùng để thụt lề |
| `path` | Đường đi từ gốc, dùng để sắp xếp đúng thứ tự cây |
| `CAST(name AS VARCHAR(200))` | Đặt kiểu cho cột `path` ngay ở phần neo |

Trên H2, bỏ `CAST` vẫn chạy và cho cùng các đường đi. PostgreSQL thì đòi kiểu cột ở phần neo và phần đệ quy phải khớp nhau, `name` kiểu `VARCHAR(100)` nối thêm chuỗi thì không còn khớp. Ghi `CAST` ở phần neo là cách viết chạy được ở mọi nơi.

---

## 4.5 Đi ngược lên gốc và lấy cả cây con

Đường từ Switch lên gốc, dùng cho thanh điều hướng breadcrumb. Đảo chiều điều kiện nối. Kết quả thật:

```text
> WITH RECURSIVE up (id, name, parent_id) AS (SELECT id, name, parent_id FROM category WHERE id = 6 UNION ALL SELECT c.id, c.name, c.parent_id FROM category c JOIN up ON c.id = up.parent_id) SELECT id, name FROM up
ID | NAME
---+------------
6  | Switch
5  | Bàn phím cơ
2  | Phụ kiện
1  | Máy tính
(4 rows)
```

Mọi sản phẩm thuộc Phụ kiện **và mọi danh mục con cháu**, câu hỏi rất hay gặp ở trang danh sách sản phẩm. Kết quả thật:

```text
> WITH RECURSIVE sub (id) AS (SELECT 2 UNION ALL SELECT c.id FROM category c JOIN sub ON c.parent_id = sub.id) SELECT p.name FROM product p WHERE p.category_id IN (SELECT id FROM sub) ORDER BY p.id
NAME
--------
Bàn phím
Chuột
Tai nghe
(3 rows)
```

| Hướng | Điều kiện nối trong phần đệ quy |
|---|---|
| Xuống: tìm con | `c.parent_id = t.id` |
| Lên: tìm cha | `c.id = t.parent_id` |

---

## 4.6 Sinh dãy số và dãy ngày

CTE đệ quy không cần bảng nào vẫn sinh được dãy. Ứng dụng hay gặp: khung ngày cho báo cáo, để ngày không có đơn vẫn hiện số 0, bài tập khung báo cáo ở phần 06. Kết quả thật:

```text
> WITH RECURSIVE d (dt) AS (SELECT DATE '2024-07-01' UNION ALL SELECT DATEADD(DAY, 1, dt) FROM d WHERE dt < DATE '2024-07-05') SELECT d.dt, COUNT(o.id) AS orders FROM d LEFT JOIN orders o ON o.order_date = d.dt GROUP BY d.dt ORDER BY d.dt
DT         | ORDERS
-----------+-------
2024-07-01 | 0
2024-07-02 | 1
2024-07-03 | 0
2024-07-04 | 0
2024-07-05 | 0
(5 rows)
```

Hai điều phát hiện khi thử trên H2:

- Đặt tên cột là `day` báo lỗi cú pháp, vì `DAY` là từ khóa của H2. Dùng `dt`.
- Viết `dt + 1` trong phần đệ quy báo lỗi `Data conversion error converting "DATE, INTEGER"`, dù `DATE '2024-06-01' + 1` chạy được ngoài CTE như phần 04. Dùng `DATEADD(DAY, 1, dt)` thì chạy.

PostgreSQL có sẵn hàm `generate_series` để sinh dãy, không cần đệ quy. H2 có `SYSTEM_RANGE(1, 10)` cho dãy số.

---

## 4.7 Chu trình và vòng lặp vô hạn

Dữ liệu cây có thể hỏng: cập nhật cha của Phụ kiện thành Switch, tạo vòng `Phụ kiện > Bàn phím cơ > Switch > Phụ kiện`. Khóa ngoại không chặn được, vì mọi `parent_id` vẫn trỏ tới danh mục có thật.

Bắt đầu duyệt từ Phụ kiện. Kết quả thật trên H2: câu lệnh chạy **quá 60 giây không dừng** và phải ngắt. CTE cứ đi vòng quanh 2, 5, 6, 2, 5, 6 mãi.

Hai cách bảo vệ:

**Giới hạn độ sâu.** Thêm `WHERE t.depth < 10` vào phần đệ quy. Kết quả thật: câu lệnh dừng, nhưng trả các dòng lặp lại `2, 5, 6, 2, 5, 6, ...` cho tới độ sâu 10. Ngăn được treo, không cho kết quả đúng.

**Ghi lại đường đi và không thăm lại.** Kết quả thật:

```text
> WITH RECURSIVE tree (id, depth, path) AS (SELECT id, 0, CAST('/' || id || '/' AS VARCHAR(200)) FROM category WHERE id = 2 UNION ALL SELECT c.id, t.depth + 1, t.path || c.id || '/' FROM category c JOIN tree t ON c.parent_id = t.id WHERE t.path NOT LIKE '%/' || c.id || '/%') SELECT id, depth, path FROM tree
ID | DEPTH | PATH
---+-------+--------
2  | 0     | /2/
5  | 1     | /2/5/
6  | 2     | /2/5/6/
(3 rows)
```

Mỗi dòng mang theo danh sách mã đã đi qua. Trước khi đi tiếp tới `c.id`, kiểm tra `c.id` chưa có trong đường đi. Dấu `/` ở hai đầu tránh nhầm mã `2` với mã `12`. PostgreSQL 14 trở lên có cú pháp `CYCLE` làm việc này sẵn.

Trong code thật, nên có cả hai: chặn chu trình khi ghi dữ liệu ở tầng ứng dụng, và giới hạn độ sâu khi đọc như lưới an toàn.

---

## 4.8 Câu hỏi ôn tập

1. CTE khác bảng dẫn xuất ở những điểm nào? CTE có lưu lại sau câu lệnh không?
2. Viết lại một truy vấn có bảng dẫn xuất lồng hai tầng thành hai CTE.
3. CTE đệ quy gồm hai phần nào? Mỗi vòng, phần đệ quy nhìn thấy những dòng nào? Khi nào dừng?
4. Vì sao phải `CAST` cột `path` ở phần neo?
5. Viết CTE lấy mọi danh mục con cháu của Máy tính. Viết CTE đi từ một danh mục lên gốc.
6. Dữ liệu cây có chu trình thì CTE đệ quy làm gì? Nêu hai cách bảo vệ.
