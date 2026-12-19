# 4. Hành động tham chiếu

## Mục lục

1. [Khi cha bị xóa thì con ra sao](#41-khi-cha-bị-xóa-thì-con-ra-sao)
2. [ON DELETE CASCADE](#42-on-delete-cascade)
3. [ON UPDATE CASCADE](#43-on-update-cascade)
4. [ON DELETE SET NULL](#44-on-delete-set-null)
5. [RESTRICT và NO ACTION](#45-restrict-và-no-action)
6. [Khóa ngoại tự trỏ](#46-khóa-ngoại-tự-trỏ)
7. [Chọn hành động nào](#47-chọn-hành-động-nào)
8. [Câu hỏi ôn tập](#48-câu-hỏi-ôn-tập)

---

## 4.1 Khi cha bị xóa thì con ra sao

Mặc định, xóa dòng cha còn con bị từ chối. Có thể khai báo hành vi khác ngay trên khóa ngoại:

```sql
FOREIGN KEY (cột) REFERENCES cha(id)
  ON DELETE <hành động>
  ON UPDATE <hành động>
```

| Hành động | Khi dòng cha bị xóa hoặc đổi khóa |
|---|---|
| `NO ACTION` | Mặc định. Từ chối nếu còn con |
| `RESTRICT` | Từ chối nếu còn con |
| `CASCADE` | Xóa theo các dòng con, hoặc đổi khóa theo |
| `SET NULL` | Đặt cột khóa ngoại của con thành `NULL` |
| `SET DEFAULT` | Đặt cột khóa ngoại của con về giá trị mặc định |

---

## 4.2 ON DELETE CASCADE

Ba tầng: khách hàng, đơn hàng, dòng chi tiết. Đơn hàng và dòng chi tiết đều khai báo `ON DELETE CASCADE`:

```sql
CREATE TABLE orders (
  id          INT PRIMARY KEY,
  customer_id INT REFERENCES customer(id) ON DELETE CASCADE ON UPDATE CASCADE
);
CREATE TABLE order_item (
  order_id INT REFERENCES orders(id) ON DELETE CASCADE,
  line     INT,
  qty      INT,
  PRIMARY KEY (order_id, line)
);
```

Dữ liệu: khách 1 có đơn 101, 102 với ba dòng chi tiết; khách 2 có đơn 103 với một dòng chi tiết. Xóa khách 1. Kết quả thật:

```text
> DELETE FROM customer WHERE id = 10
rows affected: 1
> SELECT (SELECT COUNT(*) FROM orders) AS orders_left, (SELECT COUNT(*) FROM order_item) AS items_left
ORDERS_LEFT | ITEMS_LEFT
------------+-----------
1           | 1
(1 row)
```

Khách 1 lúc này mang `id = 10` vì vừa đổi khóa ở mục 4.3. Câu `DELETE` báo **1 dòng**, nhưng thực tế xóa 1 khách, 2 đơn và 3 dòng chi tiết. Số dòng bị ảnh hưởng không cho thấy những gì bị xóa theo dây chuyền.

Đây là sức mạnh và cũng là nguy hiểm của `CASCADE`: một câu lệnh nhỏ có thể xóa hàng nghìn dòng ở nhiều bảng. Xóa nhầm một khách hàng là mất luôn lịch sử mua hàng, dữ liệu kế toán cần giữ.

---

## 4.3 ON UPDATE CASCADE

Cùng bảng trên, đổi khóa của khách 1 thành 10. Kết quả thật:

```text
> UPDATE customer SET id = 10 WHERE id = 1
rows affected: 1
> SELECT * FROM orders ORDER BY id
ID  | CUSTOMER_ID
----+------------
101 | 10
102 | 10
103 | 2
(3 rows)
```

Các đơn hàng tự cập nhật theo. `ON UPDATE CASCADE` hữu ích khi khóa chính là khóa tự nhiên có thể đổi. Với khóa thay thế như `id` tự tăng, khóa không bao giờ đổi nên không cần.

---

## 4.4 ON DELETE SET NULL

Nhân viên có người quản lý. Người quản lý nghỉ việc thì nhân viên tạm thời không có quản lý, chứ không bị xóa theo:

```sql
CREATE TABLE employee (
  id         INT PRIMARY KEY,
  name       VARCHAR(20),
  manager_id INT REFERENCES employee(id) ON DELETE SET NULL
);
```

Kết quả thật khi xóa trưởng phòng, người quản lý của nhân viên số 3:

```text
> DELETE FROM employee WHERE id = 2
rows affected: 1
> SELECT * FROM employee ORDER BY id
ID | NAME      | MANAGER_ID
---+-----------+-----------
1  | Giám đốc  | NULL
3  | Nhân viên | NULL
(2 rows)
```

`SET NULL` mâu thuẫn với `NOT NULL`. H2 cho tạo khóa ngoại như vậy, nhưng lỗi khi thật sự xóa. Kết quả thật:

```text
> CREATE TABLE staff (id INT PRIMARY KEY, dept_id INT NOT NULL REFERENCES dept(id) ON DELETE SET NULL)
ok
> DELETE FROM dept WHERE id = 1
ERROR 23502: NULL not allowed for column "DEPT_ID"
```

Lỗi chỉ lộ ra lúc chạy, có thể rất lâu sau khi tạo bảng. Kiểm tra sự nhất quán giữa hành động tham chiếu và `NOT NULL` khi thiết kế.

---

## 4.5 RESTRICT và NO ACTION

Cả hai đều từ chối xóa cha còn con. Kết quả thật với danh mục cha có danh mục con:

```text
> DELETE FROM cat WHERE id = 1
ERROR 23503: Referential integrity constraint violation: "CONSTRAINT_103: PUBLIC.CAT FOREIGN KEY(PARENT_ID) REFERENCES PUBLIC.CAT(ID) (1)"
```

Khác biệt giữa hai cái nằm ở **thời điểm** kiểm tra: `RESTRICT` kiểm tra ngay, `NO ACTION` có thể kiểm tra muộn hơn, cuối câu lệnh hoặc cuối giao dịch ở các hệ hỗ trợ ràng buộc trì hoãn. Trong thực hành thông thường, hai cái cho kết quả như nhau.

---

## 4.6 Khóa ngoại tự trỏ

Khóa ngoại có thể trỏ về **chính bảng đó**. Bảng `category` của bộ dữ liệu mẫu:

```sql
CREATE TABLE category (
  id        INT PRIMARY KEY,
  name      VARCHAR(50) NOT NULL,
  parent_id INT REFERENCES category(id)
);
```

```text
Máy tính, id 1, parent_id NULL
├── Phụ kiện, id 2, parent_id 1
└── Màn hình, id 3, parent_id 1
Sách, id 4, parent_id NULL
```

Cấu trúc này biểu diễn cây: danh mục, sơ đồ tổ chức, bình luận trả lời bình luận. Gốc cây có `parent_id` rỗng. Phần 07 dùng CTE đệ quy để duyệt cây.

---

## 4.7 Chọn hành động nào

| Quan hệ | Hành động gợi ý | Lý do |
|---|---|---|
| Đơn hàng và dòng chi tiết | `CASCADE` | Dòng chi tiết là một phần của đơn, không tồn tại riêng |
| Khách hàng và đơn hàng | Mặc định, từ chối | Đơn hàng là dữ liệu kế toán, không được mất theo |
| Nhân viên và người quản lý | `SET NULL` | Nhân viên vẫn tồn tại khi quản lý nghỉ |
| Sản phẩm và danh mục | Mặc định, hoặc `SET NULL` | Chuyển sản phẩm sang danh mục khác trước khi xóa danh mục |

Quy tắc chung:

- `CASCADE` chỉ dùng khi dòng con là **một phần** của dòng cha.
- Dữ liệu quan trọng như đơn hàng, giao dịch tiền thường không xóa thật. Dùng **xóa mềm**: thêm cột `deleted_at`, phần 13.
- Khi không chắc, để mặc định. Lỗi `23503` dễ xử lý hơn dữ liệu đã mất.

---

## 4.8 Câu hỏi ôn tập

1. Liệt kê năm hành động tham chiếu và ý nghĩa.
2. Xóa một khách hàng với `CASCADE` ba tầng, câu `DELETE` báo bao nhiêu dòng? Thực tế xóa bao nhiêu?
3. Khi nào `ON UPDATE CASCADE` hữu ích? Vì sao khóa thay thế không cần?
4. `ON DELETE SET NULL` kết hợp `NOT NULL` thì chuyện gì xảy ra, và lúc nào?
5. `RESTRICT` và `NO ACTION` khác nhau ở đâu?
6. Khóa ngoại tự trỏ dùng để biểu diễn gì? Gốc cây có đặc điểm gì?
7. Vì sao không nên dùng `CASCADE` từ khách hàng sang đơn hàng?
