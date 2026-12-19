# 3. Tổng lũy kế và khung cửa sổ

## Mục lục

1. [ORDER BY trong OVER tạo tổng lũy kế](#31-order-by-trong-over-tạo-tổng-lũy-kế)
2. [Khung cửa sổ](#32-khung-cửa-sổ)
3. [Trung bình trượt](#33-trung-bình-trượt)
4. [Bẫy khung mặc định: RANGE và ROWS](#34-bẫy-khung-mặc-định-range-và-rows)
5. [FIRST_VALUE và LAST_VALUE](#35-first_value-và-last_value)
6. [Tổng lũy kế trong từng nhóm](#36-tổng-lũy-kế-trong-từng-nhóm)
7. [Câu hỏi ôn tập](#37-câu-hỏi-ôn-tập)

---

## 3.1 ORDER BY trong OVER tạo tổng lũy kế

Doanh thu năm ngày đầu tháng 7. Kết quả thật:

```text
> SELECT d, revenue, SUM(revenue) OVER (ORDER BY d) AS running, SUM(revenue) OVER () AS total FROM daily ORDER BY d
D          | REVENUE | RUNNING | TOTAL
-----------+---------+---------+------
2024-07-01 | 100     | 100     | 1100
2024-07-02 | 300     | 400     | 1100
2024-07-03 | 200     | 600     | 1100
2024-07-04 | 400     | 1000    | 1100
2024-07-05 | 100     | 1100    | 1100
(5 rows)
```

Chỉ thêm `ORDER BY d` vào `OVER` mà kết quả đổi hẳn: không có `ORDER BY`, mỗi dòng thấy cả cửa sổ. Có `ORDER BY`, mỗi dòng chỉ thấy **từ đầu tới chính nó**. Đó là tổng lũy kế, running total.

`ORDER BY` trong `OVER` và `ORDER BY` cuối câu là hai thứ độc lập. Cái thứ nhất quyết định cách tính, cái thứ hai quyết định thứ tự hiển thị.

---

## 3.2 Khung cửa sổ

**Khung**, frame, là tập dòng trong cửa sổ mà hàm thực sự nhìn vào, tính tương đối so với dòng hiện tại:

```sql
ROWS BETWEEN <bắt đầu> AND <kết thúc>
```

| Mốc | Nghĩa |
|---|---|
| `UNBOUNDED PRECEDING` | Dòng đầu tiên của cửa sổ |
| `n PRECEDING` | `n` dòng trước dòng hiện tại |
| `CURRENT ROW` | Dòng hiện tại |
| `n FOLLOWING` | `n` dòng sau |
| `UNBOUNDED FOLLOWING` | Dòng cuối cùng của cửa sổ |

```text
dòng       1    2    3    4    5
                     ▲ dòng hiện tại
2 PRECEDING ... CURRENT ROW:   [2    3    4]  khi đứng ở 4
UNBOUNDED PRECEDING ... CURRENT ROW:  [1  2  3]  khi đứng ở 3
```

Khung mặc định khi **có** `ORDER BY` là `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`, khi **không có** `ORDER BY` là cả cửa sổ. Điều này giải thích kết quả ở mục 3.1.

---

## 3.3 Trung bình trượt

Trung bình ba ngày gần nhất, làm mượt số liệu dao động. Kết quả thật:

```text
> SELECT d, revenue, ROUND(AVG(revenue) OVER (ORDER BY d ROWS BETWEEN 2 PRECEDING AND CURRENT ROW), 1) AS ma3, COUNT(*) OVER (ORDER BY d ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) AS n FROM daily ORDER BY d
D          | REVENUE | MA3   | N
-----------+---------+-------+--
2024-07-01 | 100     | 100.0 | 1
2024-07-02 | 300     | 200.0 | 2
2024-07-03 | 200     | 200.0 | 3
2024-07-04 | 400     | 300.0 | 3
2024-07-05 | 100     | 233.3 | 3
(5 rows)
```

Hai ngày đầu chưa đủ ba ngày, khung chỉ có 1 và 2 dòng, cột `n` cho thấy điều đó. Trung bình ngày 1 tháng 7 là 100 không phải trung bình ba ngày thật. Báo cáo nghiêm túc nên ẩn những dòng có `n` nhỏ hơn 3.

`ROWS` đếm **dòng**, không đếm ngày. Nếu bảng thiếu một ngày không có doanh thu, "2 dòng trước" có thể là 3 ngày trước. Muốn đúng theo ngày, tạo khung đủ ngày bằng dãy ngày ở phần 07 rồi `LEFT JOIN` dữ liệu vào trước.

---

## 3.4 Bẫy khung mặc định: RANGE và ROWS

Khung mặc định dùng `RANGE`, không phải `ROWS`. Hai thứ khác nhau khi `ORDER BY` có giá trị trùng. Bảng giao dịch, mã 2 có hai dòng. Kết quả thật:

```text
> SELECT id, amount, SUM(amount) OVER (ORDER BY id) AS range_default, SUM(amount) OVER (ORDER BY id ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS rows_frame FROM tx ORDER BY id, amount
ID | AMOUNT | RANGE_DEFAULT | ROWS_FRAME
---+--------+---------------+-----------
1  | 10     | 10            | 10
2  | 20     | 60            | 30
2  | 30     | 60            | 60
3  | 40     | 100           | 100
(4 rows)
```

| Khung | Dòng hiện tại có `id = 2` thấy | Tổng |
|---|---|---|
| `RANGE`, mặc định | Mọi dòng có `id` nhỏ hơn hoặc **bằng** 2 | 60 cho cả hai dòng |
| `ROWS` | Mọi dòng tới **chính dòng này** | 30 rồi 60 |

Với `RANGE`, các dòng đồng giá trị `ORDER BY` được coi là "cùng vị trí" và luôn đi cùng nhau. Tổng lũy kế nhảy cóc qua 30, trông như lỗi khi hiển thị trên sao kê.

Quy tắc: viết **tường minh** `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` cho tổng lũy kế, và thêm khóa chính vào `ORDER BY` để thứ tự xác định.

---

## 3.5 FIRST_VALUE và LAST_VALUE

Lấy giá trị của dòng đầu hoặc dòng cuối trong khung. Kết quả thật:

```text
> SELECT d, revenue, FIRST_VALUE(revenue) OVER (ORDER BY d) AS first_v, LAST_VALUE(revenue) OVER (ORDER BY d) AS last_default, LAST_VALUE(revenue) OVER (ORDER BY d ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) AS last_full FROM daily ORDER BY d
D          | REVENUE | FIRST_V | LAST_DEFAULT | LAST_FULL
-----------+---------+---------+--------------+----------
2024-07-01 | 100     | 100     | 100          | 100
2024-07-02 | 300     | 100     | 300          | 100
2024-07-03 | 200     | 100     | 200          | 100
2024-07-04 | 400     | 100     | 400          | 100
2024-07-05 | 100     | 100     | 100          | 100
(5 rows)
```

`LAST_VALUE` với khung mặc định trả **chính dòng hiện tại**, vì khung mặc định kết thúc ở `CURRENT ROW`. Đây là bẫy kinh điển. Muốn giá trị của ngày cuối cùng, mở khung tới `UNBOUNDED FOLLOWING`. Cột `last_full` cho đúng 100, doanh thu ngày 5.

Cách đơn giản hơn: `FIRST_VALUE(revenue) OVER (ORDER BY d DESC)`. Sắp ngược thì dòng cuối thành dòng đầu, không phải lo khung.

---

## 3.6 Tổng lũy kế trong từng nhóm

Kết hợp `PARTITION BY` và `ORDER BY`: tổng chi tiêu lũy kế của từng khách qua các đơn, đơn thứ mấy của khách đó. Kết quả thật:

```text
> SELECT o.id, o.customer_id, o.order_date, t.total, SUM(t.total) OVER (PARTITION BY o.customer_id ORDER BY o.order_date, o.id) AS customer_running, ROW_NUMBER() OVER (PARTITION BY o.customer_id ORDER BY o.order_date, o.id) AS nth_order FROM orders o JOIN (SELECT order_id, SUM(quantity * unit_price) AS total FROM order_item GROUP BY order_id) t ON t.order_id = o.id ORDER BY o.customer_id, o.order_date
ID  | CUSTOMER_ID | ORDER_DATE | TOTAL      | CUSTOMER_RUNNING | NTH_ORDER
----+-------------+------------+------------+------------------+----------
101 | 1           | 2024-06-01 | 810000.00  | 810000.00        | 1
102 | 1           | 2024-06-15 | 3200000.00 | 4010000.00       | 2
106 | 1           | 2024-07-21 | 525000.00  | 4535000.00       | 3
103 | 2           | 2024-06-20 | 620000.00  | 620000.00        | 1
104 | 3           | 2024-07-02 | 750000.00  | 750000.00        | 1
105 | 4           | 2024-07-10 | 4180000.00 | 4180000.00       | 1
(6 rows)
```

Tổng lũy kế bắt đầu lại ở mỗi khách. Ứng dụng: khách vượt mốc chi tiêu ở đơn thứ mấy, số dư tài khoản sau từng giao dịch.

---

## 3.7 Câu hỏi ôn tập

1. Thêm `ORDER BY` vào `OVER` làm thay đổi kết quả của `SUM` thế nào? Vì sao?
2. Khung mặc định khi có và khi không có `ORDER BY` là gì?
3. Viết trung bình trượt 7 dòng. Vì sao `ROWS` không đảm bảo 7 ngày?
4. `RANGE` và `ROWS` khác nhau khi nào? Cho ví dụ.
5. Vì sao `LAST_VALUE` với khung mặc định trả chính dòng hiện tại? Nêu hai cách sửa.
6. Viết số dư lũy kế của từng tài khoản sau mỗi giao dịch.
