# 4. LAG, LEAD và top N mỗi nhóm

## Mục lục

1. [LAG và LEAD](#41-lag-và-lead)
2. [Giá trị mặc định khi không có dòng trước](#42-giá-trị-mặc-định-khi-không-có-dòng-trước)
3. [Top N mỗi nhóm](#43-top-n-mỗi-nhóm)
4. [Dòng mới nhất mỗi nhóm](#44-dòng-mới-nhất-mỗi-nhóm)
5. [Xóa bản ghi trùng](#45-xóa-bản-ghi-trùng)
6. [Gộp rồi mở cửa sổ](#46-gộp-rồi-mở-cửa-sổ)
7. [Câu hỏi ôn tập](#47-câu-hỏi-ôn-tập)

---

## 4.1 LAG và LEAD

`LAG(cột)` lấy giá trị của dòng **trước**, `LEAD(cột)` lấy của dòng **sau**, theo thứ tự trong `OVER`. Không cần tự nối bảng với chính nó. Kết quả thật:

```text
> SELECT d, revenue, LAG(revenue) OVER (ORDER BY d) AS prev, revenue - LAG(revenue) OVER (ORDER BY d) AS change, LEAD(revenue) OVER (ORDER BY d) AS next, LAG(revenue, 1, 0) OVER (ORDER BY d) AS prev0 FROM daily ORDER BY d
D          | REVENUE | PREV | CHANGE | NEXT | PREV0
-----------+---------+------+--------+------+------
2024-07-01 | 100     | NULL | NULL   | 300  | 0
2024-07-02 | 300     | 100  | 200    | 200  | 100
2024-07-03 | 200     | 300  | -100   | 400  | 300
2024-07-04 | 400     | 200  | 200    | 100  | 200
2024-07-05 | 100     | 400  | -300   | NULL | 400
(5 rows)
```

Ứng dụng: tăng giảm so với hôm qua, số ngày giữa hai đơn liên tiếp của cùng khách, phát hiện trạng thái thay đổi.

`LAG(cột, n)` lùi `n` dòng: `LAG(revenue, 7)` so với cùng ngày tuần trước nếu mỗi ngày đúng một dòng. Thêm `PARTITION BY customer_id` để so sánh chỉ trong cùng một khách, không lấy nhầm đơn của khách khác.

---

## 4.2 Giá trị mặc định khi không có dòng trước

Ngày đầu tiên không có dòng trước, `LAG` trả `NULL`, kéo theo `change` cũng `NULL`. Tham số thứ ba là giá trị thay thế: `LAG(revenue, 1, 0)` cho cột `prev0` bằng 0.

Cẩn thận khi chọn giá trị mặc định. Đặt 0 thì ngày đầu có `change` bằng 100, trông như doanh thu tăng 100 so với hôm trước, trong khi thực ra không có dữ liệu để so. Với chỉ số tăng giảm, `NULL` thường trung thực hơn.

---

## 4.3 Top N mỗi nhóm

Hai sản phẩm đắt nhất mỗi danh mục. `FETCH FIRST` ở phần 04 chỉ cắt trên toàn bộ kết quả, không cắt được trong từng nhóm. Mẫu chuẩn: đánh số trong nhóm ở CTE, lọc ở câu ngoài:

```sql
WITH ranked AS (
  SELECT name, category_id, price,
         ROW_NUMBER() OVER (PARTITION BY category_id ORDER BY price DESC, id) AS rn
  FROM product
  WHERE category_id IS NOT NULL
)
SELECT category_id, name, price
FROM ranked
WHERE rn <= 2
ORDER BY category_id, rn;
```

Kết quả thật:

```text
CATEGORY_ID | NAME        | PRICE
------------+-------------+-----------
2           | Tai nghe    | 750000.00
2           | Bàn phím    | 450000.00
3           | Màn hình 24 | 3200000.00
4           | Sách SQL    | 220000.00
(4 rows)
```

Danh mục 3 và 4 chỉ có một sản phẩm nên chỉ có một dòng. `id` ở cuối `ORDER BY` để hai sản phẩm cùng giá được xếp ổn định. Muốn giữ cả các sản phẩm đồng giá ở vị trí thứ hai, đổi `ROW_NUMBER` thành `RANK` như ghi chú 2.

Đây là một trong những câu hỏi phỏng vấn SQL gặp nhiều nhất: "top 3 nhân viên lương cao nhất mỗi phòng ban".

---

## 4.4 Dòng mới nhất mỗi nhóm

Đơn gần nhất của mỗi khách, kèm mọi cột của đơn đó. Kết quả thật:

```text
> WITH last_order AS (SELECT o.*, ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY order_date DESC, id DESC) AS rn FROM orders o) SELECT customer_id, id, order_date, status FROM last_order WHERE rn = 1 ORDER BY customer_id
CUSTOMER_ID | ID  | ORDER_DATE | STATUS
------------+-----+------------+----------
1           | 106 | 2024-07-21 | NEW
2           | 103 | 2024-06-20 | PAID
3           | 104 | 2024-07-02 | CANCELLED
4           | 105 | 2024-07-10 | PAID
(4 rows)
```

`MAX(order_date)` với `GROUP BY customer_id` chỉ cho ngày, không cho `id` và `status` của đơn đó, vì quy tắc cột ở phần 05. `ROW_NUMBER` lấy được **cả dòng**. Mẫu này dùng cho giá mới nhất của sản phẩm, trạng thái hiện tại từ bảng lịch sử, lần đăng nhập cuối.

---

## 4.5 Xóa bản ghi trùng

Bảng có email trùng do nhập liệu lỗi, giữ bản ghi tạo sớm nhất của mỗi email, xóa các bản còn lại. Dữ liệu ban đầu: id 1, 3, 4 là `a@x.com`, id 2, 5 là `b@x.com`.

```sql
DELETE FROM dup
WHERE id IN (
  SELECT id FROM (
    SELECT id, ROW_NUMBER() OVER (PARTITION BY email ORDER BY created) AS rn
    FROM dup
  ) t
  WHERE rn > 1
);
```

Kết quả thật:

```text
rows affected: 3
> SELECT * FROM dup ORDER BY id
ID | EMAIL   | CREATED
---+---------+--------
1  | a@x.com | 10
2  | b@x.com | 11
(2 rows)
```

`PARTITION BY` theo cột định nghĩa "trùng", `ORDER BY` quyết định bản nào được giữ: bản có `rn = 1`. Theo phần 03, chạy câu `SELECT` bên trong trước để xem dòng nào sẽ bị xóa, làm trong giao dịch, và thêm ràng buộc `UNIQUE` sau khi dọn để lỗi không lặp lại.

---

## 4.6 Gộp rồi mở cửa sổ

Hàm cửa sổ chạy sau `GROUP BY`, nên có thể mở cửa sổ trên kết quả đã gộp. Tỷ lệ phần trăm số đơn mỗi trạng thái. Kết quả thật:

```text
> SELECT status, COUNT(*) AS n, ROUND(100.0 * COUNT(*) / SUM(COUNT(*)) OVER (), 1) AS pct FROM orders GROUP BY status ORDER BY n DESC, status
STATUS    | N | PCT
----------+---+-----
PAID      | 3 | 50.0
CANCELLED | 1 | 16.7
NEW       | 1 | 16.7
SHIPPED   | 1 | 16.7
(4 rows)
```

`SUM(COUNT(*)) OVER ()` trông lạ nhưng đọc từ trong ra: `COUNT(*)` là hàm gộp, tính số đơn mỗi nhóm. `SUM(...) OVER ()` là hàm cửa sổ, cộng các con số đó trên cả bốn nhóm thành 6. Ở phần 05, câu tương tự phải dùng `FILTER` cho từng trạng thái.

---

## 4.7 Câu hỏi ôn tập

1. Viết truy vấn tính số ngày giữa mỗi đơn và đơn trước của cùng khách.
2. `LAG` trả gì cho dòng đầu tiên? Khi nào nên dùng giá trị mặc định 0, khi nào nên giữ `NULL`?
3. Viết mẫu top N mỗi nhóm. Vì sao không dùng được `FETCH FIRST`?
4. Vì sao `GROUP BY` với `MAX` không lấy được cả dòng mới nhất mỗi nhóm?
5. Viết câu xóa bản ghi trùng, giữ bản mới nhất thay vì bản cũ nhất.
6. Giải thích `SUM(COUNT(*)) OVER ()`.
