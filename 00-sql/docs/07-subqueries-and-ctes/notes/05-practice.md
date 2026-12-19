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

Đặt các file script của phần này trong thư mục `subqueries`:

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
└── subqueries/
    ├── theory/
    │   ├── subqueries.sql
    │   ├── exists-not-in.sql
    │   ├── set-operations.sql
    │   └── cte-recursive.sql
    └── exercises/
        ├── ex01-above-average.sql
        ├── ex02-cheapest-per-category.sql
        ├── ex03-avg-of-counts.sql
        ├── ex04-not-in-trap.sql
        ├── ex05-semi-join.sql
        ├── ex06-set-ops.sql
        ├── ex07-cte-report.sql
        ├── ex08-category-tree.sql
        ├── ex09-date-series.sql
        └── ex10-find-bug.sql
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `subqueries.sql` | Ghi chú 1 | Vô hướng, lỗi nhiều dòng, `IN`, `ALL` trên tập rỗng, bảng dẫn xuất, tương quan |
| `exists-not-in.sql` | Ghi chú 2 | `EXISTS`, `NOT EXISTS`, `NOT IN` trả 0 dòng, ba cách sửa, `JOIN` nhân dòng so với `IN` |
| `set-operations.sql` | Ghi chú 3 | `UNION`, `UNION ALL`, `INTERSECT`, `EXCEPT`, lỗi số cột và kiểu, `ORDER BY` |
| `cte-recursive.sql` | Ghi chú 4 | Nhiều CTE nối tiếp, cây xuống, lên gốc, cây con, dãy ngày, chặn chu trình |

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `Scalar subquery contains more than one row` | Truy vấn con vô hướng trả nhiều dòng | Dùng hàm gộp, lọc theo khóa, hoặc `IN` |
| Truy vấn con không trả dòng làm câu ngoài trống | Kết quả là `NULL` | `COALESCE` hoặc xem lại điều kiện |
| `NOT IN` trả 0 dòng | Truy vấn con có `NULL` | `NOT EXISTS` |
| Kết quả bị lặp sau khi nối để lọc | Dùng `JOIN` thay vì nửa nối | `EXISTS` hoặc `IN` |
| `Column count does not match` | Hai câu `UNION` khác số cột | Thêm cột hằng hoặc `NULL` |
| Dữ liệu đổ nhầm cột trong `UNION` | Cột ghép theo vị trí | Kiểm tra thứ tự cột |
| CTE đệ quy chạy mãi | Thiếu điều kiện dừng hoặc dữ liệu có chu trình | Điều kiện dừng, giới hạn độ sâu, ghi đường đi |
| Lỗi cú pháp khi đặt tên cột `day` | Từ khóa của H2 | Đổi tên cột |

---

## 5.4 Thử nhanh với dòng lệnh

```text
java -cp h2-2.4.240.jar org.h2.tools.Shell -url jdbc:h2:mem:x -user sa -sql "WITH RECURSIVE n (x) AS (SELECT 1 UNION ALL SELECT x * 2 FROM n WHERE x < 100) SELECT x FROM n"
java -cp h2-2.4.240.jar org.h2.tools.Shell -url jdbc:h2:mem:x -user sa -sql "SELECT X FROM SYSTEM_RANGE(1, 5) WHERE X NOT IN (2, NULL)"
```

---

## 5.5 Bài tập

1. **Trên trung bình**: liệt kê sản phẩm có giá cao hơn giá trung bình của **chính danh mục đó**, kèm giá trung bình danh mục.

2. **Rẻ nhất mỗi danh mục**: tìm sản phẩm rẻ nhất trong từng danh mục bằng truy vấn con tương quan. Nếu hai sản phẩm đồng giá rẻ nhất thì sao?

3. **Trung bình của số đếm**: tính số dòng chi tiết trung bình mỗi đơn hàng. Viết bằng bảng dẫn xuất, rồi bằng CTE.

4. **Bẫy NOT IN**: tìm danh mục không có sản phẩm bằng `NOT IN`, giải thích vì sao sai, sửa bằng ba cách.

5. **Nửa nối**: liệt kê sản phẩm đã từng được bán trong đơn đã giao. Viết bằng `JOIN` có `DISTINCT`, bằng `IN`, bằng `EXISTS`, và so sánh kết quả.

6. **Tập hợp**: tìm khách có đơn trong tháng 6 nhưng không có đơn trong tháng 7 bằng `EXCEPT`. Viết lại bằng `NOT EXISTS` để lấy được cả tên.

7. **Báo cáo bằng CTE**: viết một câu gồm ba CTE: tổng tiền mỗi đơn, số đơn và doanh thu mỗi khách, hạng khách theo doanh thu từ 2 triệu là `VIP`, còn lại là `Thường`. Câu cuối liệt kê mọi khách.

8. **Cây danh mục**: thêm ít nhất ba tầng danh mục. Hiển thị cây có thụt lề, đếm số sản phẩm của mỗi danh mục **kể cả các danh mục con cháu**.

9. **Dãy ngày**: hiển thị doanh thu từng ngày từ 2024-06-01 tới 2024-07-31, ngày không có đơn hiện 0.

10. **Tìm bug**: truy vấn sau có năm vấn đề. Tìm và sửa:

```sql
WITH RECURSIVE sub AS (
  SELECT id, name FROM category WHERE id = 1
  UNION ALL
  SELECT c.id, c.name FROM category c JOIN sub s ON s.id = c.id
)
SELECT name,
       (SELECT id FROM product p WHERE p.category_id = sub.id) AS product_id
FROM sub
WHERE id NOT IN (SELECT category_id FROM product)
ORDER BY name
UNION ALL
SELECT 'Tổng', COUNT(*) FROM category;
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Truy vấn con vô hướng, nhiều dòng, bảng dẫn xuất, tương quan, `ALL` và `ANY`.
- `EXISTS`, `NOT EXISTS`, vì sao `NOT IN` gặp `NULL` trả 0 dòng, nửa nối so với `JOIN`.
- `UNION`, `UNION ALL`, `INTERSECT`, `EXCEPT`, quy tắc cột, `ORDER BY` ở cuối.
- CTE, nhiều CTE nối tiếp, CTE đệ quy hai phần, duyệt cây lên và xuống, dãy ngày, chu trình.
