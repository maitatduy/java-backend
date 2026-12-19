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

Đặt các file script của phần này trong thư mục `dml`:

```text
src/main/resources/sql/
├── shop.sql
├── introduction/
├── datatypes/
├── constraints/
└── dml/
    ├── theory/
    │   ├── insert.sql
    │   ├── update-delete.sql
    │   ├── merge.sql
    │   └── safe-changes.sql
    └── exercises/
        ├── ex01-bulk-insert.sql
        ├── ex02-atomic-statement.sql
        ├── ex03-archive.sql
        ├── ex04-stock-check.sql
        ├── ex05-price-history.sql
        ├── ex06-cleanup-customers.sql
        ├── ex07-merge-delivery.sql
        ├── ex08-rollback.sql
        ├── ex09-batch-delete.sql
        └── ex10-find-bug.sql
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `insert.sql` | Ghi chú 1 | Câu nhiều dòng bị lỗi không thêm dòng nào, `INSERT ... SELECT`, `FINAL TABLE`, lỗ hổng identity |
| `update-delete.sql` | Ghi chú 2 | `SET a = b, b = a`, truy vấn con tương quan có `COALESCE`, `= NULL` và `IS NULL`, `NOT EXISTS` |
| `merge.sql` | Ghi chú 3 | `MERGE` hai nhánh, nhánh `DELETE`, lỗi dòng nguồn trùng và cách gộp nguồn |
| `safe-changes.sql` | Ghi chú 4 | `ROLLBACK` sau `UPDATE` thiếu `WHERE`, `TRUNCATE` không hủy được, xóa theo lô |

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| Cả bảng bị sửa hoặc xóa | Thiếu `WHERE` | Xem trước bằng `SELECT`, bọc giao dịch |
| `UPDATE` báo 0 dòng dù có dữ liệu rỗng | `WHERE col = NULL` | `IS NULL` |
| Cột thành `NULL` sau khi trừ theo truy vấn con | `SUM` của tập rỗng là `NULL` | `COALESCE(SUM(...), 0)` |
| Tồn kho âm | Thiếu `CHECK (stock >= 0)` | Thêm ràng buộc |
| Dữ liệu vào sai cột | `INSERT ... SELECT` lệch thứ tự cột | Ghi danh sách cột, đối chiếu thứ tự |
| Lỗi trùng khóa khi hai request cùng thêm | Kiểm tra rồi mới ghi | Upsert bằng một câu lệnh |
| `MERGE` lỗi `duplicate ... already processed` | Nhiều dòng nguồn khớp một dòng đích | Gộp nguồn bằng `GROUP BY` |
| `MERGE` hoặc `ON CONFLICT` chạy trên H2 nhưng lỗi trên hệ thật | Cú pháp upsert khác nhau | Test trên đúng hệ |
| Không lấy lại được dữ liệu sau `TRUNCATE` | `TRUNCATE` không hủy được trên H2, MySQL | Dùng `DELETE` trong giao dịch |
| Hệ thống chậm khi xóa dữ liệu cũ | Một giao dịch xóa hàng triệu dòng | Xóa theo lô |

---

## 5.4 Thử nhanh với dòng lệnh

```text
java -cp h2-2.4.240.jar org.h2.tools.Shell -url jdbc:h2:mem:x -user sa -sql "CREATE TABLE p (a INT, b INT); INSERT INTO p VALUES (10, 20); UPDATE p SET a = b, b = a; SELECT * FROM p"
java -cp h2-2.4.240.jar org.h2.tools.Shell -url jdbc:h2:mem:x -user sa -sql "CREATE TABLE t (id INT GENERATED ALWAYS AS IDENTITY, v VARCHAR(9)); SELECT * FROM FINAL TABLE (INSERT INTO t (v) VALUES ('a'), ('b'))"
```

---

## 5.5 Bài tập

1. **Nạp lô**: thêm 5 khách hàng mới bằng một câu `INSERT`. Viết lại thành 5 câu riêng. Cố tình làm khách thứ ba trùng email ở cả hai cách và so sánh số khách được thêm.

2. **Nguyên tử**: viết một câu `UPDATE` tăng giá mọi sản phẩm lên 1 triệu sau khi đã thêm `CHECK (price < 4000000)`. Chứng minh không sản phẩm nào bị đổi giá dù chỉ một sản phẩm vi phạm.

3. **Lưu trữ đơn**: tạo bảng `orders_archive` cùng cấu trúc với `orders`. Chuyển các đơn `CANCELLED` sang bảng lưu trữ bằng `INSERT ... SELECT` rồi `DELETE`, xử lý dòng chi tiết đơn hàng.

4. **Chặn tồn kho âm**: thêm `CHECK (stock >= 0)` vào `product`. Chạy lại câu trừ 100 sản phẩm bàn phím và đọc lỗi. Viết câu trừ tồn kho chỉ khi đủ hàng: `UPDATE ... WHERE id = 1 AND stock >= 100`, kiểm tra số dòng bị ảnh hưởng.

5. **Lịch sử giá**: tạo bảng `price_history` gồm sản phẩm, giá cũ, giá mới, ngày đổi. Dùng `OLD TABLE` hoặc `NEW TABLE` để ghi lịch sử khi tăng giá phụ kiện 10%.

6. **Dọn khách hàng**: xóa khách hàng không có đơn nào và tạo trước 2024-03-01. Viết `SELECT` xem trước, rồi mới `DELETE`.

7. **MERGE giao hàng**: bảng `delivery` có mã hàng lặp lại. Viết `MERGE` cộng dồn tồn kho, thêm mã mới, xóa mã khi tổng số lượng giao bằng 0.

8. **ROLLBACK**: trong một giao dịch, xóa toàn bộ đơn hàng và dòng chi tiết, đếm lại, rồi `ROLLBACK`. Làm lại với `TRUNCATE` trên một bảng không có khóa ngoại trỏ tới, ghi lại khác biệt.

9. **Xóa theo lô**: tạo bảng 20000 dòng nhật ký. Viết vòng lặp, bằng script hoặc bằng tay, xóa các dòng cũ theo lô 3000 dòng tới khi hết. Ghi số dòng mỗi lô.

10. **Tìm bug**: script dọn dữ liệu sau có năm vấn đề. Tìm và sửa:

```sql
UPDATE customer SET city = 'Hà Nội' WHERE city = NULL;
UPDATE product SET stock = stock - (SELECT SUM(quantity) FROM order_item oi WHERE oi.product_id = product.id);
INSERT INTO orders_archive SELECT customer_id, id, status, order_date FROM orders WHERE status = 'CANCELLED';
DELETE FROM orders WHERE status = 'CANCELLED';
TRUNCATE TABLE order_item;
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- `INSERT` một dòng, nhiều dòng, từ truy vấn; câu lệnh nguyên tử; lấy khóa vừa sinh; lỗ hổng identity.
- `UPDATE` nhiều cột, `SET` dùng giá trị cũ, sửa theo bảng khác, `IS NULL`, `DELETE` với `NOT EXISTS`, 0 dòng không phải lỗi.
- Upsert, lỗi kiểm tra rồi ghi, `MERGE` và các cú pháp riêng, dòng nguồn trùng.
- Xem trước, giao dịch, `OLD TABLE`, `TRUNCATE` khác `DELETE`, xóa theo lô, quy trình sửa dữ liệu thật.
