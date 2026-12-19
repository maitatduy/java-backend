# 3. HAVING và thứ tự xử lý

## Mục lục

1. [Lọc theo kết quả gộp](#31-lọc-theo-kết-quả-gộp)
2. [HAVING](#32-having)
3. [WHERE và HAVING trong cùng câu](#33-where-và-having-trong-cùng-câu)
4. [Điều kiện không gộp nên đặt ở WHERE](#34-điều-kiện-không-gộp-nên-đặt-ở-where)
5. [Nhóm đông nhất](#35-nhóm-đông-nhất)
6. [Toàn bộ thứ tự xử lý](#36-toàn-bộ-thứ-tự-xử-lý)
7. [Câu hỏi ôn tập](#37-câu-hỏi-ôn-tập)

---

## 3.1 Lọc theo kết quả gộp

Tìm khách hàng có nhiều hơn một đơn. Thử đặt điều kiện vào `WHERE`. Kết quả thật:

```text
> SELECT customer_id, COUNT(*) AS n FROM orders WHERE COUNT(*) > 1 GROUP BY customer_id
ERROR 90054: Invalid use of aggregate function "COUNT(*)"
```

`WHERE` lọc **từng dòng** trước khi gom nhóm. Lúc đó chưa có nhóm nào, chưa có `COUNT(*)` để so sánh.

---

## 3.2 HAVING

`HAVING` lọc **nhóm** sau khi đã gộp. Kết quả thật:

```text
> SELECT customer_id, COUNT(*) AS n FROM orders GROUP BY customer_id HAVING COUNT(*) > 1
CUSTOMER_ID | N
------------+--
1           | 3
(1 row)
```

| | `WHERE` | `HAVING` |
|---|---|---|
| Lọc | Dòng | Nhóm |
| Chạy | Trước `GROUP BY` | Sau `GROUP BY` |
| Dùng được hàm gộp | Không | Có |
| Không có `GROUP BY` | Bình thường | Cả bảng là một nhóm |

---

## 3.3 WHERE và HAVING trong cùng câu

Khách hàng có doanh thu trên 1 triệu, **không tính** đơn đã hủy:

```sql
SELECT o.customer_id, SUM(oi.quantity * oi.unit_price) AS revenue
FROM orders o JOIN order_item oi ON oi.order_id = o.id
WHERE o.status <> 'CANCELLED'
GROUP BY o.customer_id
HAVING SUM(oi.quantity * oi.unit_price) > 1000000
ORDER BY revenue DESC;
```

Kết quả thật:

```text
CUSTOMER_ID | REVENUE
------------+-----------
1           | 4535000.00
4           | 4180000.00
(2 rows)
```

`JOIN` ghép mỗi dòng chi tiết với đơn hàng của nó, phần 06 học kỹ. Luồng xử lý:

```text
10 dòng chi tiết đơn
  │ WHERE status <> 'CANCELLED'     bỏ 1 dòng của đơn 104
  ▼
9 dòng
  │ GROUP BY customer_id           khách 1, 2, 4
  ▼
3 nhóm
  │ HAVING SUM(...) > 1000000      bỏ khách 2: 620 nghìn
  ▼
2 nhóm
```

Hai điều kiện ở hai chỗ có nghĩa khác nhau: `WHERE` quyết định **dòng nào được tính**, `HAVING` quyết định **nhóm nào được giữ**.

---

## 3.4 Điều kiện không gộp nên đặt ở WHERE

`HAVING` có thể chứa điều kiện trên cột của `GROUP BY`. Kết quả thật:

```text
> SELECT customer_id, COUNT(*) FROM orders GROUP BY customer_id HAVING customer_id <> 3
CUSTOMER_ID | COUNT(*)
------------+---------
1           | 3
2           | 1
4           | 1
(3 rows)
```

Kết quả đúng, nhưng về mặt logic hệ quản trị gom nhóm khách 3 rồi mới bỏ đi. Đặt `WHERE customer_id <> 3` thì các dòng bị loại **trước khi** gom nhóm, ít việc hơn. Bộ tối ưu của nhiều hệ tự chuyển điều kiện như vậy sang `WHERE`, nhưng viết đúng chỗ ngay từ đầu giúp câu lệnh rõ ý.

Quy tắc: điều kiện có hàm gộp đặt ở `HAVING`, mọi điều kiện còn lại đặt ở `WHERE`.

---

## 3.5 Nhóm đông nhất

Trạng thái nào có nhiều đơn nhất. Kết quả thật:

```text
> SELECT status, COUNT(*) AS n FROM orders GROUP BY status ORDER BY n DESC, status FETCH FIRST 1 ROWS ONLY
STATUS | N
-------+--
PAID   | 3
(1 row)
```

Nếu có hai trạng thái cùng nhiều nhất, `ROWS ONLY` chỉ trả một trong hai. Dùng `WITH TIES` để trả đủ, như phần 04.

---

## 3.6 Toàn bộ thứ tự xử lý

```text
FROM, JOIN   lấy và nối bảng
   ▼
WHERE        lọc dòng: chưa có nhóm, chưa có bí danh
   ▼
GROUP BY     chia nhóm
   ▼
HAVING       lọc nhóm: dùng được hàm gộp
   ▼
SELECT       tính biểu thức, hàm gộp, đặt bí danh
   ▼
DISTINCT     bỏ dòng trùng
   ▼
ORDER BY     sắp xếp: dùng được bí danh
   ▼
FETCH        cắt số dòng
```

| Câu hỏi | Trả lời nhờ thứ tự xử lý |
|---|---|
| Vì sao `WHERE COUNT(*) > 1` lỗi? | `WHERE` chạy trước `GROUP BY` |
| Vì sao `HAVING` dùng được `SUM`? | `HAVING` chạy sau `GROUP BY` |
| Vì sao `ORDER BY revenue` dùng được bí danh? | `ORDER BY` chạy sau `SELECT` |
| `HAVING revenue > 1000000` có chạy không? | Theo chuẩn thì không, vì `HAVING` chạy trước `SELECT`. H2 chấp nhận và trả đúng 2 khách, nhưng hệ khác có thể từ chối: lặp lại biểu thức gộp |

---

## 3.7 Câu hỏi ôn tập

1. Vì sao không viết được `WHERE COUNT(*) > 1`?
2. So sánh `WHERE` và `HAVING` ở bốn điểm.
3. Trong truy vấn doanh thu, bỏ điều kiện `status <> 'CANCELLED'` thì khách 3 có xuất hiện không?
4. Điều kiện `customer_id <> 3` nên đặt ở `WHERE` hay `HAVING`? Vì sao?
5. Viết truy vấn tìm thành phố có nhiều khách nhất, giữ cả các thành phố đồng hạng.
6. Viết thứ tự xử lý logic đầy đủ của câu truy vấn.
