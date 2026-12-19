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

Đặt các file script của phần này trong thư mục `indexes`:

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
├── window/
└── indexes/
    ├── theory/
    │   ├── big-table.sql
    │   ├── composite-unique.sql
    │   ├── explain.sql
    │   └── sargable-cost.sql
    └── exercises/
        ├── ex01-before-after.sql
        ├── ex02-leftmost.sql
        ├── ex03-column-order.sql
        ├── ex04-fk-index.sql
        ├── ex05-scan-count.sql
        ├── ex06-rewrite-sargable.sql
        ├── ex07-like-prefix.sql
        ├── ex08-selectivity.sql
        ├── ex09-write-cost.sql
        └── ex10-find-bug.sql
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `big-table.sql` | Ghi chú 1 | Tạo bảng một triệu dòng bằng `SYSTEM_RANGE`, đo quét cả bảng, tạo chỉ mục, đo lại |
| `composite-unique.sql` | Ghi chú 2 | Chỉ mục ghép, quy tắc cột bên trái, đo khi thiếu cột đầu, chỉ mục unique |
| `explain.sql` | Ghi chú 3 | `EXPLAIN`, `EXPLAIN ANALYZE` với `scanCount`, `index sorted`, kế hoạch phép nối |
| `sargable-cost.sql` | Ghi chú 4 | `LOWER`, phép tính, `EXTRACT`, `LIKE '%...'`, độ chọn lọc, chi phí ghi |

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| Có chỉ mục nhưng vẫn chậm | Điều kiện không sargable | Viết lại để cột đứng một mình |
| Kế hoạch ghi tên chỉ mục nhưng chậm | Đọc toàn bộ chỉ mục, không kèm điều kiện | Xem có điều kiện sau dấu hai chấm không |
| Chỉ mục ghép không giúp | Thiếu cột đầu trong điều kiện | Đổi thứ tự cột hoặc thêm chỉ mục |
| Phép nối chậm trên PostgreSQL | Cột khóa ngoại không có chỉ mục | Tạo chỉ mục cho khóa ngoại |
| Chèn dữ liệu chậm dần | Quá nhiều chỉ mục | Bỏ chỉ mục thừa |
| Đo lần hai nhanh bất thường | Bộ nhớ đệm kết quả của H2 | Đổi giá trị mỗi lần đo |
| Chỉ mục trên trạng thái không giúp | Độ chọn lọc thấp | Chỉ mục ghép hoặc bỏ |

---

## 5.4 Thử nhanh với dòng lệnh

```text
java -cp h2-2.4.240.jar org.h2.tools.Shell -url jdbc:h2:mem:x -user sa -sql "CREATE TABLE t AS SELECT X AS id, MOD(X, 1000) AS k FROM SYSTEM_RANGE(1, 100000); EXPLAIN ANALYZE SELECT * FROM t WHERE k = 7"
java -cp h2-2.4.240.jar org.h2.tools.Shell -url jdbc:h2:mem:x -user sa -sql "CREATE TABLE t AS SELECT X AS id, MOD(X, 1000) AS k FROM SYSTEM_RANGE(1, 100000); CREATE INDEX ik ON t (k); EXPLAIN ANALYZE SELECT * FROM t WHERE k = 7"
```

---

## 5.5 Bài tập

1. **Trước và sau**: tạo bảng một triệu dòng có cột `phone`. Đo tìm theo số điện thoại trước và sau khi tạo chỉ mục, ghi `scanCount` cả hai lần.

2. **Cột bên trái**: tạo chỉ mục `(customer_id, status, created)`. Với mỗi điều kiện sau, đoán rồi kiểm tra chỉ mục có được dùng để tìm không: chỉ `customer_id`, `customer_id` và `status`, `customer_id` và `created`, chỉ `status`.

3. **Thứ tự cột**: câu `WHERE status = ? AND created BETWEEN ? AND ?` chạy rất nhiều. So sánh chỉ mục `(status, created)` với `(created, status)` bằng `scanCount`.

4. **Khóa ngoại**: liệt kê chỉ mục của mọi bảng trong bộ dữ liệu mẫu từ `INFORMATION_SCHEMA.INDEXES`. Chỉ ra chỉ mục nào phục vụ khóa ngoại nào. Nếu dùng PostgreSQL, cần tạo tay những chỉ mục nào?

5. **Đọc kế hoạch**: chạy `EXPLAIN ANALYZE` cho truy vấn nối bốn bảng ở phần 06. Ghi lại thứ tự nối, cách truy cập từng bảng, `scanCount` từng bước.

6. **Viết lại**: mỗi điều kiện sau không sargable, viết lại để dùng được chỉ mục và chứng minh bằng `EXPLAIN`: `YEAR(created) = 2023 AND MONTH(created) = 6`, `amount / 100 > 50`, `SUBSTRING(email, 1, 4) = 'user'`.

7. **Tìm theo tiền tố**: so sánh thời gian của `LIKE 'user12%'`, `LIKE '%12@example.com'`, `LOWER(email) LIKE 'user12%'`.

8. **Độ chọn lọc**: tạo cột `is_vip` có 1 phần trăm là đúng. Đo lọc `is_vip = TRUE` và `is_vip = FALSE` có và không có chỉ mục.

9. **Chi phí ghi**: đo thời gian chèn 200 nghìn dòng vào bảng có 0, 2, 5 chỉ mục phụ. Vẽ bảng kết quả.

10. **Tìm bug**: một bạn muốn tăng tốc truy vấn "đơn hàng năm 2024 của khách theo email, mới nhất trước". Đoạn sau có năm vấn đề. Tìm và sửa:

```sql
CREATE INDEX idx1 ON big_order (created, customer_id);
CREATE INDEX idx2 ON big_order (customer_id);
CREATE INDEX idx3 ON big_order (status);

SELECT o.id, o.created, o.amount
FROM big_order o
JOIN customer c ON c.id = o.customer_id
WHERE LOWER(c.email) = LOWER(:email)
  AND EXTRACT(YEAR FROM o.created) = 2024
ORDER BY o.created DESC;
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Quét cả bảng, chỉ mục như mục lục, cây B và vì sao nó thấp, chỉ mục tạo tự động.
- Chỉ mục ghép, quy tắc cột bên trái, chọn thứ tự cột, chỉ mục unique, chỉ mục cho khóa ngoại.
- `EXPLAIN`, `EXPLAIN ANALYZE`, `scanCount`, đọc kế hoạch của H2, nested loop.
- Điều kiện sargable, `LIKE` theo tiền tố, độ chọn lọc, chi phí ghi, quy trình xử lý câu chậm.
