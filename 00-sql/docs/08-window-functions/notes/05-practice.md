# 5. Thực hành

## Mục lục

1. [Cấu trúc thư mục gợi ý](#51-cấu-trúc-thư-mục-gợi-ý)
2. [Nội dung từng file](#52-nội-dung-từng-file)
3. [Lỗi thường gặp](#53-lỗi-thường-gặp)
4. [Thử nhanh với dòng lệnh](#54-thử-nhanh-với-dòng-lệnh)
5. [Bài tập](#55-bài-tập)
6. [Tự kiểm tra](#56-tự-kiểm-tra)

---

## 5.1 Cấu trúc thư mục gợi ý

Đặt các file script của phần này trong thư mục `window`:

```text
src/main/resources/sql/
├── shop.sql
├── introduction/
├── datatypes/
├── constraints/
├── dml/
├── querying/
├── aggregation/
├── joins/
├── subqueries/
└── window/
    ├── theory/
    │   ├── window-basics.sql
    │   ├── ranking.sql
    │   ├── frames.sql
    │   └── lag-lead-top-n.sql
    └── exercises/
        ├── ex01-vs-category-avg.sql
        ├── ex02-share.sql
        ├── ex03-rank-ties.sql
        ├── ex04-running-balance.sql
        ├── ex05-moving-average.sql
        ├── ex06-day-over-day.sql
        ├── ex07-top-n.sql
        ├── ex08-latest-status.sql
        ├── ex09-dedupe.sql
        └── ex10-find-bug.sql
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `window-basics.sql` | Ghi chú 1 | `OVER ()`, `PARTITION BY`, so với `GROUP BY`, phần trăm, hàm cửa sổ trong `WHERE` trả sai, `WINDOW` |
| `ranking.sql` | Ghi chú 2 | Bốn hàm xếp hạng trên dữ liệu đồng hạng, thứ tự xác định, `RANK` so với `ROW_NUMBER` khi lấy top |
| `frames.sql` | Ghi chú 3 | Tổng lũy kế, trung bình trượt, `RANGE` và `ROWS`, `LAST_VALUE` với khung mặc định |
| `lag-lead-top-n.sql` | Ghi chú 4 | `LAG`, `LEAD`, top N mỗi nhóm, dòng mới nhất, xóa trùng, `SUM(COUNT(*)) OVER ()` |

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| Lọc theo hàm cửa sổ trả 0 dòng trên H2 | Hàm cửa sổ trong `WHERE` | Tính trong CTE, lọc ở câu ngoài |
| Tổng cửa sổ nhỏ hơn mong đợi | `WHERE` đã lọc trước | Kiểm tra điều kiện lọc |
| Số thứ tự đổi giữa các lần chạy | `ORDER BY` trong `OVER` không xác định | Thêm khóa chính |
| Top 2 trả 3 dòng | Dùng `RANK` khi có đồng hạng | `ROW_NUMBER` nếu cần đúng N |
| Tổng lũy kế nhảy cóc | Khung mặc định `RANGE` gặp giá trị trùng | `ROWS BETWEEN ...` tường minh |
| `LAST_VALUE` trả dòng hiện tại | Khung mặc định dừng ở `CURRENT ROW` | Mở khung tới `UNBOUNDED FOLLOWING` |
| Trung bình trượt sai khi thiếu ngày | `ROWS` đếm dòng | Tạo khung đủ ngày trước |
| `LAG` lấy nhầm dữ liệu khách khác | Thiếu `PARTITION BY` | Thêm `PARTITION BY` |

---

## 5.4 Thử nhanh với dòng lệnh

```text
java -cp h2-2.4.240.jar org.h2.tools.Shell -url jdbc:h2:mem:x -user sa -sql "SELECT X, SUM(X) OVER (ORDER BY X) AS running, LAG(X) OVER (ORDER BY X) AS prev FROM SYSTEM_RANGE(1, 5)"
java -cp h2-2.4.240.jar org.h2.tools.Shell -url jdbc:h2:mem:x -user sa -sql "SELECT MOD(X, 2) AS g, X, ROW_NUMBER() OVER (PARTITION BY MOD(X, 2) ORDER BY X DESC) AS rn FROM SYSTEM_RANGE(1, 6)"
```

---

## 5.5 Bài tập

1. **So với trung bình danh mục**: liệt kê sản phẩm với giá, giá trung bình danh mục, và nhãn `Trên`, `Dưới` hoặc `Bằng`. Chỉ giữ sản phẩm trên trung bình danh mục, không dùng truy vấn con tương quan.

2. **Tỷ trọng**: mỗi dòng chi tiết đơn với thành tiền và tỷ lệ phần trăm trên tổng đơn hàng đó.

3. **Đồng hạng**: tạo bảng điểm có ít nhất hai cặp đồng hạng. So sánh `ROW_NUMBER`, `RANK`, `DENSE_RANK` và giải thích từng con số.

4. **Số dư**: tạo bảng giao dịch gồm tài khoản, thời điểm, số tiền có thể âm. Tính số dư sau mỗi giao dịch của từng tài khoản. Tạo hai giao dịch cùng thời điểm và chứng minh khung mặc định cho kết quả sai.

5. **Trung bình trượt**: tạo doanh thu 10 ngày có thiếu hai ngày. Tính trung bình 3 ngày theo dòng, rồi theo ngày thật bằng dãy ngày.

6. **Tăng giảm**: với mỗi đơn hàng, tính số ngày kể từ đơn trước của cùng khách. Đơn đầu tiên hiển thị `Đơn đầu`.

7. **Top N**: ba sản phẩm bán chạy nhất theo số lượng trong mỗi danh mục, tính cả đơn đã giao và đã trả tiền.

8. **Trạng thái hiện tại**: tạo bảng `order_status_history(order_id, status, changed_at)`. Lấy trạng thái mới nhất của mỗi đơn bằng `ROW_NUMBER`, rồi bằng `NOT EXISTS`.

9. **Xóa trùng**: tạo bảng khách hàng có email trùng khác hoa thường. Giữ bản có `id` nhỏ nhất, xóa còn lại, rồi thêm ràng buộc chống trùng.

10. **Tìm bug**: truy vấn sau muốn lấy đơn gần nhất của mỗi khách và tổng chi tiêu lũy kế tới đơn đó. Nó có năm vấn đề. Tìm và sửa:

```sql
SELECT customer_id, id, order_date,
       RANK() OVER (ORDER BY order_date DESC) AS rn,
       SUM(total) OVER (PARTITION BY customer_id) AS running,
       LAST_VALUE(id) OVER (PARTITION BY customer_id ORDER BY order_date) AS last_id
FROM orders o
JOIN (SELECT order_id, SUM(quantity * unit_price) AS total FROM order_item GROUP BY order_id) t
  ON t.order_id = o.id
WHERE rn = 1;
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- `OVER`, `PARTITION BY`, khác biệt với `GROUP BY`, hàm cửa sổ chạy sau `WHERE`, mẫu tính trong lọc ngoài.
- `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `NTILE`, thứ tự xác định, chọn hàm theo câu hỏi.
- Tổng lũy kế, khung mặc định, `ROWS` và `RANGE`, trung bình trượt, `LAST_VALUE`.
- `LAG`, `LEAD`, top N mỗi nhóm, dòng mới nhất mỗi nhóm, xóa trùng, gộp rồi mở cửa sổ.
