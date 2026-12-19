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

Đặt các file script của phần này trong thư mục `constraints`:

```text
src/main/resources/sql/
├── shop.sql
├── introduction/
├── datatypes/
└── constraints/
    ├── theory/
    │   ├── primary-keys.sql
    │   ├── unique-check-default.sql
    │   ├── foreign-keys.sql
    │   └── referential-actions.sql
    └── exercises/
        ├── ex01-library-keys.sql
        ├── ex02-duplicate-rows.sql
        ├── ex03-email-unique.sql
        ├── ex04-booking-check.sql
        ├── ex05-default-null.sql
        ├── ex06-clean-then-constrain.sql
        ├── ex07-orphans.sql
        ├── ex08-cascade-count.sql
        ├── ex09-category-tree.sql
        └── ex10-find-bug.sql
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `primary-keys.sql` | Ghi chú 1 | Bảng không khóa có dòng trùng, khóa chính nhiều cột, đặt tên ràng buộc |
| `unique-check-default.sql` | Ghi chú 2 | `UNIQUE` nhận nhiều `NULL`, `UNIQUE` nhiều cột, `CHECK` cho qua `NULL`, `NULL` tường minh không kích hoạt `DEFAULT` |
| `foreign-keys.sql` | Ghi chú 3 | Hai mã lỗi `23506` và `23503`, khóa ngoại rỗng, trỏ tới cột không duy nhất, `DROP TABLE` bảng cha |
| `referential-actions.sql` | Ghi chú 4 | `CASCADE` ba tầng, `ON UPDATE CASCADE`, `SET NULL` và mâu thuẫn với `NOT NULL` |

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| Không xóa được một trong hai dòng trùng | Bảng không có khóa chính | Mọi bảng đều có khóa chính |
| Hai khách cùng email khác hoa thường | `UNIQUE` phân biệt hoa thường | Chuẩn hóa chữ thường, hoặc `UNIQUE` trên cột `LOWER` |
| Sản phẩm không có giá dù có `CHECK (price > 0)` | `CHECK` cho qua `NULL` | Thêm `NOT NULL` |
| Cột có `DEFAULT` vẫn nhận `NULL` hoặc báo lỗi | `INSERT` truyền `NULL` tường minh | Bỏ cột khỏi `INSERT` hoặc dùng `DEFAULT` |
| `23506` khi nạp dữ liệu | Nạp bảng con trước bảng cha | Nạp cha trước |
| `23503` khi xóa | Dòng cha còn con | Xóa con trước, hoặc chọn hành động tham chiếu phù hợp |
| `Constraint "PRIMARY KEY \| UNIQUE" not found` | Khóa ngoại trỏ tới cột không duy nhất | Trỏ tới khóa chính hoặc cột `UNIQUE` |
| Xóa một khách mất cả lịch sử đơn hàng | `ON DELETE CASCADE` sai chỗ | Bỏ `CASCADE`, dùng xóa mềm |
| `NULL not allowed` khi xóa bảng cha | `SET NULL` trên cột `NOT NULL` | Đổi hành động hoặc bỏ `NOT NULL` |
| Xóa khách hàng chậm trên PostgreSQL | Cột khóa ngoại không có chỉ mục | Tạo chỉ mục cho cột khóa ngoại |

---

## 5.4 Thử nhanh với dòng lệnh

```text
java -cp h2-2.4.240.jar org.h2.tools.Shell -url jdbc:h2:mem:x -user sa -sql "CREATE TABLE t (id INT PRIMARY KEY, e VARCHAR(9) UNIQUE); INSERT INTO t VALUES (1, NULL), (2, NULL); SELECT * FROM t"
java -cp h2-2.4.240.jar org.h2.tools.Shell -url jdbc:h2:mem:x -user sa -sql "CREATE TABLE t (p INT CHECK (p > 0)); INSERT INTO t VALUES (NULL); SELECT * FROM t"
```

---

## 5.5 Bài tập

1. **Khóa cho thư viện**: thiết kế ba bảng `book`, `member`, `loan`. Mỗi lần mượn ghi sách, thành viên, ngày mượn, ngày trả. Khai báo đầy đủ khóa chính, khóa ngoại, `NOT NULL`, đặt tên mọi ràng buộc.

2. **Dòng trùng**: tạo bảng không khóa chính, chèn hai dòng giống hệt. Thử xóa đúng một dòng. Thêm khóa chính và giải thích vì sao thêm thất bại, rồi sửa dữ liệu để thêm được.

3. **Email duy nhất**: tạo bảng `account` sao cho email bắt buộc, không trùng kể cả khác hoa thường. Thử chèn `a@x.com`, `A@X.COM`, `NULL`.

4. **Đặt phòng**: bảng `booking` có `check_in`, `check_out`, `guests`. Viết `CHECK` để `check_out` sau `check_in` và số khách từ 1 tới 4. Thử chèn một dòng có `check_out` rỗng và giải thích kết quả.

5. **DEFAULT và NULL**: bảng có cột `status VARCHAR(10) DEFAULT 'NEW'` không có `NOT NULL`. Chèn ba dòng: bỏ cột, truyền `DEFAULT`, truyền `NULL`. So sánh kết quả. Sửa bảng để dòng thứ ba bị từ chối.

6. **Dọn rồi ràng buộc**: bảng `product` có sẵn vài dòng giá âm và giá rỗng. Tìm dữ liệu vi phạm, sửa, rồi thêm `NOT NULL` và `CHECK (price > 0)`.

7. **Tìm mồ côi**: tạo `orders` và `customer` **không** có khóa ngoại, chèn vài đơn trỏ tới khách không tồn tại. Viết truy vấn tìm các đơn mồ côi bằng `NOT EXISTS`, xóa chúng, rồi thêm khóa ngoại.

8. **Đếm dây chuyền**: trên ba tầng `customer`, `orders`, `order_item` có `CASCADE`, đếm số dòng mỗi bảng trước và sau khi xóa một khách. So sánh với số dòng `DELETE` báo.

9. **Cây danh mục**: tạo bảng `category` tự trỏ với `ON DELETE CASCADE`. Xây cây ba tầng, xóa gốc và đếm số danh mục còn lại. Làm lại với `RESTRICT`.

10. **Tìm bug**: script sau có năm vấn đề về ràng buộc. Tìm và sửa:

```sql
CREATE TABLE customer (
  id    INT,
  email VARCHAR(100) UNIQUE
);
CREATE TABLE orders (
  id          INT PRIMARY KEY,
  customer_id INT REFERENCES customer(id) ON DELETE CASCADE,
  total       DECIMAL(12,2) CHECK (total >= 0),
  status      VARCHAR(10) DEFAULT 'NEW'
);
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Vì sao cần ràng buộc, khóa chính duy nhất và không rỗng, khóa nhiều cột, đặt tên ràng buộc.
- `UNIQUE` và `NULL`, `UNIQUE` không phân biệt hoa thường, `CHECK` cho qua `NULL`, `DEFAULT` và `NULL` tường minh.
- Khóa ngoại: dữ liệu mồ côi, `23506` và `23503`, khóa ngoại rỗng, cột được trỏ tới phải duy nhất, chỉ mục.
- `CASCADE`, `SET NULL`, `RESTRICT`, khóa ngoại tự trỏ, chọn hành động theo ý nghĩa nghiệp vụ.
