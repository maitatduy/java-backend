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

Đặt các file script của phần này trong thư mục `joins`:

```text
src/main/resources/sql/
├── shop.sql
├── introduction/
├── datatypes/
├── constraints/
├── dml/
├── querying/
├── aggregation/
└── joins/
    ├── theory/
    │   ├── inner-join.sql
    │   ├── outer-joins.sql
    │   ├── self-cross.sql
    │   └── pitfalls.sql
    └── exercises/
        ├── ex01-order-details.sql
        ├── ex02-uncategorized.sql
        ├── ex03-never-sold.sql
        ├── ex04-customer-stats.sql
        ├── ex05-category-tree.sql
        ├── ex06-duplicates.sql
        ├── ex07-calendar.sql
        ├── ex08-double-count.sql
        ├── ex09-reconcile.sql
        └── ex10-find-bug.sql
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `inner-join.sql` | Ghi chú 1 | Nối hai bảng, dòng mất cặp, cột trùng tên, nối bốn bảng, `USING` và `NATURAL JOIN` sai |
| `outer-joins.sql` | Ghi chú 2 | `LEFT JOIN`, `COUNT(*)` và `COUNT(o.id)`, anti join, `RIGHT JOIN`, thay `FULL JOIN` |
| `self-cross.sql` | Ghi chú 3 | Danh mục cha, ghép cặp `a.id < b.id`, `CROSS JOIN` sinh tổ hợp, cú pháp dấu phẩy |
| `pitfalls.sql` | Ghi chú 4 | Nhân dòng, nhân đôi tổng tiền với `payment`, hai cách sửa, `ON` và `WHERE` |

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `Ambiguous column name` | Cột trùng tên ở hai bảng | Ghi bí danh trước mọi cột |
| Thiếu dòng sau khi nối | `INNER JOIN` loại dòng không có cặp | `LEFT JOIN` |
| Khách 0 đơn đếm ra 1 | `COUNT(*)` qua `LEFT JOIN` | `COUNT(khóa_chính_bên_phải)` |
| `LEFT JOIN` vẫn mất dòng | Điều kiện trên bảng phải nằm trong `WHERE` | Chuyển vào `ON` |
| Tổng tiền gấp đôi, gấp ba | Nối hai bảng con độc lập rồi `SUM` | Gộp từng bảng con trước |
| Số dòng bùng nổ | Thiếu điều kiện nối, tích Descartes | Kiểm tra từng `ON` |
| `JOIN ... USING (id)` trả 0 dòng | Khóa ngoại không tên `id` | `ON` tường minh |
| `FULL OUTER JOIN` lỗi cú pháp trên H2 | H2 không hỗ trợ | `LEFT JOIN` cộng `UNION ALL` anti join |
| Phải thêm `DISTINCT` cho đúng | Phép nối sai | Tìm chỗ nhân dòng |

---

## 5.4 Thử nhanh với dòng lệnh

```text
java -cp h2-2.4.240.jar org.h2.tools.Shell -url jdbc:h2:mem:x -user sa -sql "SELECT a.X, b.X FROM SYSTEM_RANGE(1, 3) a CROSS JOIN SYSTEM_RANGE(1, 2) b"
java -cp h2-2.4.240.jar org.h2.tools.Shell -url jdbc:h2:mem:x -user sa -sql "SELECT a.X, b.X FROM SYSTEM_RANGE(1, 4) a LEFT JOIN SYSTEM_RANGE(3, 6) b ON b.X = a.X"
```

---

## 5.5 Bài tập

1. **Chi tiết đơn**: hiển thị mỗi dòng chi tiết với mã đơn, ngày đặt, tên khách, tên sản phẩm, thành tiền. Đoán số dòng trước khi chạy.

2. **Chưa phân loại**: liệt kê mọi sản phẩm với tên danh mục, hiện `Chưa phân loại` cho sản phẩm không có danh mục.

3. **Chưa từng bán**: tìm sản phẩm chưa có trong đơn nào bằng anti join.

4. **Thống kê khách**: mọi khách hàng, kể cả chưa có đơn, với số đơn, số đơn đã hủy, tổng tiền các đơn không hủy. Khách chưa có đơn hiển thị 0.

5. **Cây danh mục**: thêm danh mục Bàn phím cơ là con của Phụ kiện. Hiển thị mỗi danh mục với tên cha và tên ông bằng hai lần tự nối.

6. **Trùng lặp**: thêm một khách trùng email khác hoa thường với An. Tìm các cặp khách có email trùng nhau khi không phân biệt hoa thường.

7. **Khung báo cáo**: tạo bảng các ngày từ 2024-07-01 đến 2024-07-10. Dùng `LEFT JOIN` để hiển thị số đơn mỗi ngày, kể cả ngày không có đơn.

8. **Nhân đôi**: tạo bảng `payment` như ghi chú 4. Viết truy vấn sai, chỉ ra đơn bị sai, rồi sửa bằng hai cách.

9. **Đối chiếu**: tạo bảng `bank_txn(order_id, amount)` có một giao dịch không khớp đơn nào và thiếu giao dịch cho một đơn đã trả tiền. Tìm cả hai loại chênh lệch trên H2, không dùng `FULL JOIN`.

10. **Tìm bug**: truy vấn sau muốn liệt kê mọi khách hàng với số đơn đã trả tiền và tổng số lượng sản phẩm đã mua. Nó có năm vấn đề. Tìm và sửa:

```sql
SELECT name, COUNT(*) AS paid_orders, SUM(quantity) AS qty
FROM customer c
LEFT JOIN orders o ON o.customer_id = c.id
LEFT JOIN order_item oi USING (id)
WHERE o.status = 'PAID'
GROUP BY name;
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- `INNER JOIN`, điều kiện `ON`, dòng mất cặp, bí danh bảng, nối nhiều bảng theo khóa ngoại, vì sao tránh `USING` sai cột và `NATURAL JOIN`.
- `LEFT JOIN`, đếm qua `LEFT JOIN`, anti join, `RIGHT JOIN`, `FULL JOIN` và cách thay thế.
- Tự nối, ghép cặp, `CROSS JOIN`, cú pháp nối kiểu cũ.
- Nhân dòng, cộng sai khi nối hai bảng con, gộp trước rồi nối, điều kiện trong `ON` và `WHERE`.
