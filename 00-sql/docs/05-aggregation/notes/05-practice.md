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

Đặt các file script của phần này trong thư mục `aggregation`:

```text
src/main/resources/sql/
├── shop.sql
├── introduction/
├── datatypes/
├── constraints/
├── dml/
├── querying/
└── aggregation/
    ├── theory/
    │   ├── aggregate-functions.sql
    │   ├── group-by.sql
    │   ├── having.sql
    │   └── conditional.sql
    └── exercises/
        ├── ex01-count-forms.sql
        ├── ex02-avg-null.sql
        ├── ex03-empty-set.sql
        ├── ex04-orders-per-customer.sql
        ├── ex05-monthly.sql
        ├── ex06-having.sql
        ├── ex07-pivot.sql
        ├── ex08-percent.sql
        ├── ex09-subtotal.sql
        └── ex10-find-bug.sql
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `aggregate-functions.sql` | Ghi chú 1 | Ba dạng `COUNT`, `AVG` bỏ qua `NULL`, tập rỗng, cột thường cạnh hàm gộp |
| `group-by.sql` | Ghi chú 2 | Nhóm một cột, nhiều cột, biểu thức, nhóm `NULL`, tổng tiền mỗi đơn |
| `having.sql` | Ghi chú 3 | `WHERE COUNT(*)` lỗi, `HAVING`, `WHERE` và `HAVING` cùng câu |
| `conditional.sql` | Ghi chú 4 | `FILTER`, `SUM(CASE)`, xoay bảng, phần trăm, `STRING_AGG`, dòng tổng bằng `UNION ALL` |

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `Column "X" must be in the GROUP BY list` | Cột thường cạnh hàm gộp | Thêm vào `GROUP BY` hoặc bọc hàm gộp |
| `Invalid use of aggregate function` | Hàm gộp trong `WHERE` | Chuyển sang `HAVING` |
| Trung bình cao hơn mong đợi | `AVG` bỏ qua `NULL` | Xác định rõ mẫu số |
| Tổng hiển thị trống | `SUM` trên tập rỗng ra `NULL` | `COALESCE(SUM(x), 0)` |
| Phần trăm ra 0 | Chia số nguyên trước khi nhân 100 | `100.0 *` đặt trước |
| Khách không có đơn bị thiếu | `GROUP BY` chỉ tạo nhóm từ dòng có thật | `LEFT JOIN` từ bảng khách, phần 06 |
| Tháng 6 hai năm bị gộp chung | Nhóm theo tháng không kèm năm | Thêm năm vào `GROUP BY` |
| Chuỗi gộp đổi thứ tự mỗi lần chạy | Thiếu `ORDER BY` trong hàm gộp chuỗi | Ghi `ORDER BY` bên trong |
| `Function "ROLLUP" not found` | H2 không hỗ trợ | `UNION ALL` các mức gộp |

---

## 5.4 Thử nhanh với dòng lệnh

```text
java -cp h2-2.4.240.jar org.h2.tools.Shell -url jdbc:h2:mem:x -user sa -sql "SELECT COUNT(*), SUM(X), AVG(X) FROM SYSTEM_RANGE(1, 10) WHERE X > 100"
java -cp h2-2.4.240.jar org.h2.tools.Shell -url jdbc:h2:mem:x -user sa -sql "SELECT MOD(X, 3) AS r, COUNT(*), SUM(X) FROM SYSTEM_RANGE(1, 10) GROUP BY MOD(X, 3)"
```

---

## 5.5 Bài tập

1. **Ba dạng COUNT**: đếm số sản phẩm, số sản phẩm có danh mục, số danh mục khác nhau đang có sản phẩm. Giải thích vì sao ba số khác nhau.

2. **AVG và NULL**: tạo bảng đánh giá có điểm rỗng. Tính trung bình theo hai cách cho ra hai kết quả khác nhau và giải thích cách nào hợp với điểm trung bình sản phẩm.

3. **Tập rỗng**: viết truy vấn tổng số lượng đã bán của một sản phẩm chưa bán được cái nào. Sửa để kết quả là 0 thay vì `NULL`.

4. **Đơn theo khách**: với mỗi khách có đơn, liệt kê số đơn, ngày đơn đầu, ngày đơn gần nhất, danh sách mã đơn theo thứ tự.

5. **Theo tháng**: đếm số đơn và tổng tiền theo năm và tháng, không tính đơn hủy.

6. **HAVING**: liệt kê sản phẩm đã bán tổng cộng từ 2 cái trở lên, chỉ tính đơn đã trả tiền hoặc đã giao.

7. **Xoay bảng**: mỗi danh mục một dòng, các cột là số sản phẩm còn hàng, số sản phẩm hết hàng, tổng tồn kho.

8. **Phần trăm**: tính tỷ lệ phần trăm doanh thu của từng danh mục trên tổng doanh thu, làm tròn một chữ số.

9. **Tổng phụ**: báo cáo doanh thu theo trạng thái đơn hàng, thêm dòng `Tổng` ở cuối. Viết bằng `UNION ALL` cho H2, rồi viết bản `ROLLUP` cho PostgreSQL.

10. **Tìm bug**: truy vấn sau có năm vấn đề. Tìm và sửa:

```sql
SELECT customer_id, order_date, COUNT(*) AS n,
       COUNT(*) FILTER (WHERE status = 'CANCELLED') / COUNT(*) * 100 AS cancel_pct,
       STRING_AGG(status, ', ') AS statuses
FROM orders
WHERE COUNT(*) >= 1
GROUP BY customer_id
HAVING customer_id <> 3;
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Hàm gộp, ba dạng `COUNT`, hàm gộp bỏ qua `NULL`, `AVG` khác `SUM / COUNT(*)`, gộp trên tập rỗng.
- `GROUP BY`, quy tắc cột trong `SELECT`, nhóm `NULL`, nhóm theo biểu thức và nhiều cột.
- `WHERE` lọc dòng, `HAVING` lọc nhóm, thứ tự xử lý logic đầy đủ.
- `FILTER`, `SUM(CASE)`, xoay bảng, phần trăm, gộp chuỗi, `ROLLUP` và cách thay thế.
