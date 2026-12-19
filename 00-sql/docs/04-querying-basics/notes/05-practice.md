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

Đặt các file script của phần này trong thư mục `querying`:

```text
src/main/resources/sql/
├── shop.sql
├── introduction/
├── datatypes/
├── constraints/
├── dml/
└── querying/
    ├── theory/
    │   ├── select-where.sql
    │   ├── null-logic.sql
    │   ├── sorting-paging.sql
    │   └── expressions.sql
    └── exercises/
        ├── ex01-product-filter.sql
        ├── ex02-and-or.sql
        ├── ex03-search.sql
        ├── ex04-null-count.sql
        ├── ex05-coalesce.sql
        ├── ex06-top-n.sql
        ├── ex07-keyset.sql
        ├── ex08-segments.sql
        ├── ex09-email-domain.sql
        └── ex10-find-bug.sql
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `select-where.sql` | Ghi chú 1 | Biểu thức, bí danh không dùng trong `WHERE`, `DISTINCT` cả dòng, `AND` và `OR` không ngoặc, `LIKE` có `ESCAPE` |
| `null-logic.sql` | Ghi chú 2 | Bảng chân trị, `<>` bỏ sót `NULL`, `IS DISTINCT FROM`, `COALESCE`, `NULLIF`, `NOT IN` có `NULL` |
| `sorting-paging.sql` | Ghi chú 3 | `NULLS LAST`, `SET COLLATION VI`, `WITH TIES`, `OFFSET` và keyset trên một triệu dòng |
| `expressions.sql` | Ghi chú 4 | `CASE` thứ tự nhánh, thiếu `ELSE`, hàm chuỗi, `CAST` làm tròn, chuyển kiểu ngầm |

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `Column "X" not found` với bí danh | Dùng bí danh trong `WHERE` | Lặp lại biểu thức, hoặc bọc truy vấn con |
| Kết quả có thêm dòng không mong muốn | Trộn `AND` và `OR` không ngoặc | Ghi ngoặc |
| Tìm kiếm bỏ sót chữ hoa | `LIKE` phân biệt hoa thường | `LOWER` hai vế hoặc `ILIKE` |
| Người dùng gõ `%` tìm ra mọi thứ | Không thoát ký tự đại diện | Thoát `%`, `_` và dùng `ESCAPE` |
| `WHERE x = NULL` không ra dòng nào | So sánh với `NULL` | `IS NULL` |
| Đếm theo điều kiện và phủ định không cộng ra tổng | Dòng `NULL` bị loại cả hai phía | `OR col IS NULL` hoặc `IS DISTINCT FROM` |
| `NOT IN` trả 0 dòng | Danh sách có `NULL` | `NOT EXISTS`, phần 07 |
| Tên tiếng Việt sắp sai | Quy tắc so sánh theo mã Unicode | Đặt quy tắc so sánh tiếng Việt |
| Trùng hoặc thiếu dòng giữa các trang | `ORDER BY` không xác định | Thêm khóa chính vào cuối `ORDER BY` |
| Trang sâu rất chậm | `OFFSET` lớn | Phân trang keyset |
| `CASE` ra `NULL` bất ngờ | Thiếu `ELSE` | Luôn viết `ELSE` |

---

## 5.4 Thử nhanh với dòng lệnh

```text
java -cp h2-2.4.240.jar org.h2.tools.Shell -url jdbc:h2:mem:x -user sa -sql "SELECT NULL = NULL, TRUE OR NULL, FALSE AND NULL, CONCAT('a', NULL)"
java -cp h2-2.4.240.jar org.h2.tools.Shell -url jdbc:h2:mem:x -user sa -sql "SELECT X FROM SYSTEM_RANGE(1, 10) ORDER BY X DESC FETCH FIRST 3 ROWS ONLY"
```

---

## 5.5 Bài tập

1. **Lọc sản phẩm**: liệt kê sản phẩm còn hàng, giá từ 100 nghìn tới 1 triệu, thuộc danh mục 2 hoặc 4, sắp giá tăng dần. Viết điều kiện danh mục bằng `OR` có ngoặc và bằng `IN`.

2. **AND và OR**: viết một câu `WHERE` trộn `AND` và `OR` không ngoặc cho kết quả sai trên bộ dữ liệu mẫu. Giải thích cách hệ quản trị hiểu nó.

3. **Tìm kiếm**: tìm khách hàng có tên hoặc email chứa chuỗi người dùng nhập, không phân biệt hoa thường. Thử với chuỗi `%` và `_`, sửa để chúng được tìm đúng nghĩa đen.

4. **Đếm có NULL**: đếm khách hàng ở Hà Nội, không ở Hà Nội, không rõ thành phố. Chứng minh ba số cộng lại bằng tổng.

5. **COALESCE**: liệt kê sản phẩm với tên danh mục, hiển thị `Chưa phân loại` cho sản phẩm không có danh mục. Tính giá sau giảm, coi giá giảm rỗng là không giảm.

6. **Top N**: lấy ba sản phẩm đắt nhất. Thêm một sản phẩm cùng giá với sản phẩm thứ ba và so sánh `ROWS ONLY` với `WITH TIES`.

7. **Keyset**: tạo bảng 500 nghìn dòng, viết truy vấn trang đầu, rồi truy vấn trang sau theo keyset với sắp xếp hai cột `score DESC, id DESC`. Đo thời gian so với `OFFSET`.

8. **Phân khúc**: dùng `CASE` gán phân khúc khách hàng theo ngày tạo tài khoản: trước tháng 3 là `Cũ`, từ tháng 3 tới tháng 4 là `Mới`, còn lại `Rất mới`. Sắp theo phân khúc theo thứ tự `Cũ`, `Mới`, `Rất mới` bằng `CASE` trong `ORDER BY`.

9. **Tên miền email**: lấy phần sau `@` của email khách hàng, viết chữ thường, bỏ trùng.

10. **Tìm bug**: truy vấn sau có năm vấn đề. Tìm và sửa:

```sql
SELECT name, price * 0.9 AS sale
FROM product
WHERE sale > 200000
  AND category_id = 2 OR category_id = 3
  AND category_id != NULL
  AND name LIKE '%' || :keyword || '%'
FETCH FIRST 10 ROWS ONLY;
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Biểu thức, bí danh, `DISTINCT`, ưu tiên `AND` trên `OR`, `IN`, `BETWEEN` bao gồm hai đầu, `LIKE` và ký tự thoát.
- `NULL` là không biết, bảng chân trị ba trị, `WHERE` chỉ giữ `TRUE`, `IS DISTINCT FROM`, `COALESCE`, `NULLIF`, `NOT IN` có `NULL`.
- `ORDER BY` nhiều cột, vị trí `NULL`, quy tắc so sánh tiếng Việt, `FETCH FIRST`, `WITH TIES`, `OFFSET` chậm, keyset.
- `CASE` hai dạng và `ELSE`, hàm chuỗi, `CAST`, chuyển kiểu ngầm, thứ tự xử lý logic của câu truy vấn.
