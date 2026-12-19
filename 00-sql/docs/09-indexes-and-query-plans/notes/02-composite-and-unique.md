# 2. Chỉ mục ghép và chỉ mục unique

## Mục lục

1. [Chỉ mục trên nhiều cột](#21-chỉ-mục-trên-nhiều-cột)
2. [Quy tắc cột bên trái](#22-quy-tắc-cột-bên-trái)
3. [Đo khi bỏ cột đầu](#23-đo-khi-bỏ-cột-đầu)
4. [Chọn thứ tự cột](#24-chọn-thứ-tự-cột)
5. [Chỉ mục unique](#25-chỉ-mục-unique)
6. [Chỉ mục cho khóa ngoại](#26-chỉ-mục-cho-khóa-ngoại)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 Chỉ mục trên nhiều cột

Câu hỏi hay gặp: đơn của một khách từ một ngày trở đi. **Chỉ mục ghép**, composite index, sắp theo cột thứ nhất, trong cùng giá trị cột thứ nhất thì sắp theo cột thứ hai:

```sql
CREATE INDEX idx_cust_created ON big_order (customer_id, created);
```

```text
(customer_id, created)
(4242, 2022-03-15)
(4242, 2022-11-02)
(4242, 2023-04-20)   <- tìm (4242, >= 2023-01-01) bắt đầu ở đây
(4242, 2024-01-08)
(4243, 2022-01-30)   <- dừng ở đây
```

Kết quả thật:

```text
> EXPLAIN SELECT id FROM big_order WHERE customer_id = 4242 AND created >= DATE '2023-01-01'
    /* PUBLIC.IDX_CUST_CREATED: CUSTOMER_ID = 4242
        AND CREATED >= DATE '2023-01-01'
     */
```

Cả hai điều kiện đều nằm trong phần dùng chỉ mục. Thời gian thật: 9 ms và 1 ms.

---

## 2.2 Quy tắc cột bên trái

Chỉ mục ghép giống danh bạ điện thoại sắp theo **họ** rồi tới **tên**. Tìm theo họ thì nhanh, tìm theo họ và tên thì nhanh hơn nữa. Nhưng tìm mọi người tên "An" mà không biết họ thì phải lật hết danh bạ.

| Điều kiện | Dùng được chỉ mục `(customer_id, created)` |
|---|---|
| `customer_id = ?` | Có, cột đầu |
| `customer_id = ? AND created >= ?` | Có, cả hai cột |
| `customer_id = ? ORDER BY created` | Có, kể cả sắp xếp |
| `created = ?` | **Không hiệu quả**, thiếu cột đầu |

Kết quả thật khi chỉ lọc cột đầu:

```text
> EXPLAIN SELECT id FROM big_order WHERE customer_id = 4242
    /* PUBLIC.IDX_CUST_CREATED: CUSTOMER_ID = 4242 */
```

Một chỉ mục `(a, b)` thay được chỉ mục `(a)`. Ở ghi chú 1, chỉ mục riêng trên `customer_id` giờ thừa nếu đã có `(customer_id, created)`.

---

## 2.3 Đo khi bỏ cột đầu

Khi chỉ lọc theo `created`, H2 **vẫn chọn** chỉ mục ghép. Kết quả thật:

```text
> EXPLAIN SELECT id FROM big_order WHERE created = DATE '2023-01-01'
    /* PUBLIC.IDX_CUST_CREATED: CREATED = DATE '2023-01-01' */
```

Kế hoạch trông như dùng được chỉ mục. Nhưng đo trong cùng một lần chạy, mỗi lần một ngày khác nhau, cho kết quả ngược lại:

| Tình huống | Ba lần đo |
|---|---|
| Chưa có chỉ mục nào trên `created`, quét cả bảng | 398, 265, 215 ms |
| Chỉ có chỉ mục ghép `(customer_id, created)` | 653, 422, 377 ms |
| Thêm chỉ mục riêng `(created)` | 31, 16, 15 ms |

Chỉ mục ghép làm câu này **chậm hơn** quét cả bảng: hệ quản trị phải đi hết mọi lá của chỉ mục, vì ngày 2023-01-01 nằm rải rác dưới mọi mã khách, rồi mới quay về bảng lấy dòng. Bài học kép:

- Quy tắc cột bên trái là có thật, dù kế hoạch có ghi tên chỉ mục.
- Đọc kế hoạch chưa đủ, phải **đo**. Ghi chú 3 nói về `EXPLAIN ANALYZE`.

---

## 2.4 Chọn thứ tự cột

| Quy tắc | Lý do |
|---|---|
| Cột so sánh **bằng** đặt trước, cột so sánh **khoảng** đặt sau | Sau một điều kiện khoảng, các cột phía sau không còn được sắp liên tục |
| Đặt trước cột có mặt trong **nhiều** câu truy vấn nhất | Một chỉ mục phục vụ được nhiều câu nhờ quy tắc cột bên trái |
| Thêm cột của `ORDER BY` sau các cột lọc bằng | `WHERE customer_id = ? ORDER BY created` khỏi sắp xếp |

Ví dụ `WHERE status = 'PAID' AND created >= ?`: chỉ mục `(status, created)` tìm đúng khoảng ngày trong nhóm `PAID`. Chỉ mục `(created, status)` phải đi qua mọi trạng thái trong khoảng ngày rồi lọc.

Đừng tạo chỉ mục cho từng tổ hợp cột có thể. Xuất phát từ những câu truy vấn **thật** của ứng dụng, chạy nhiều nhất hoặc chậm nhất.

---

## 2.5 Chỉ mục unique

Chỉ mục unique vừa tăng tốc tìm kiếm, vừa **chặn giá trị trùng**. Ràng buộc `UNIQUE` ở phần 02 được thực hiện chính bằng nó. Kết quả thật khi chèn email đã có:

```text
> CREATE UNIQUE INDEX ux_customer_email ON customer (email)
ok
> INSERT INTO customer (id, name, email, city, created_at) VALUES (9, 'X', 'an@example.com', NULL, DATE '2024-08-01')
ERROR 23505: Unique index or primary key violation: "PUBLIC.CONSTRAINT_52 INDEX PUBLIC.CONSTRAINT_INDEX_5 ON PUBLIC.CUSTOMER(EMAIL NULLS FIRST) VALUES ( /* 1 */ 'an@example.com' )"
```

| Viết | Khác nhau |
|---|---|
| `ALTER TABLE ... ADD CONSTRAINT uq_... UNIQUE (email)` | Là ràng buộc, khóa ngoại trỏ tới được, rõ ý nghĩa nghiệp vụ |
| `CREATE UNIQUE INDEX ux_... ON ... (email)` | Là chỉ mục, một số hệ cho thêm tùy chọn như chỉ mục trên biểu thức hoặc có điều kiện |

Nên dùng ràng buộc `UNIQUE` để diễn đạt quy tắc nghiệp vụ. Dùng chỉ mục unique khi cần tính năng chỉ chỉ mục có, ví dụ PostgreSQL `CREATE UNIQUE INDEX ... ON customer (LOWER(email))` để email không trùng khi bỏ qua hoa thường.

---

## 2.6 Chỉ mục cho khóa ngoại

Cột khóa ngoại được dùng trong hai tình huống:

- Phép nối `JOIN orders o ON o.customer_id = c.id`: tìm các đơn của mỗi khách.
- Xóa hoặc sửa khóa của dòng cha: hệ quản trị phải tìm dòng con để kiểm tra ràng buộc hoặc thực hiện `CASCADE`.

Không có chỉ mục, cả hai đều quét cả bảng con. H2 và MySQL tự tạo chỉ mục cho khóa ngoại, PostgreSQL thì không. Quy tắc an toàn trên mọi hệ: **mọi cột khóa ngoại đều có chỉ mục**, hoặc là cột đầu của một chỉ mục ghép.

Bảng `order_item` có khóa chính `(order_id, product_id)`. Cột `order_id` đã là cột đầu của khóa chính nên tìm theo đơn đã nhanh. Cột `product_id` cần chỉ mục riêng để trả lời "sản phẩm này nằm trong những đơn nào". Kết quả thật cho thấy H2 tạo cả hai:

```text
> SELECT INDEX_NAME, COLUMN_NAME, ORDINAL_POSITION FROM INFORMATION_SCHEMA.INDEX_COLUMNS WHERE TABLE_NAME = 'ORDER_ITEM' ORDER BY INDEX_NAME, ORDINAL_POSITION
INDEX_NAME          | COLUMN_NAME | ORDINAL_POSITION
--------------------+-------------+-----------------
CONSTRAINT_INDEX_4  | ORDER_ID    | 1
CONSTRAINT_INDEX_4B | PRODUCT_ID  | 1
PRIMARY_KEY_4       | ORDER_ID    | 1
PRIMARY_KEY_4       | PRODUCT_ID  | 2
(4 rows)
```

`CONSTRAINT_INDEX_4` trên `order_id` là thừa vì khóa chính đã bắt đầu bằng `order_id`. H2 tạo nó tự động. Trên PostgreSQL, bạn tự quyết định và chỉ cần tạo chỉ mục cho `product_id`.

---

## 2.7 Câu hỏi ôn tập

1. Chỉ mục ghép `(a, b)` được sắp xếp thế nào?
2. Chỉ mục `(customer_id, created)` giúp những điều kiện nào? Không giúp điều kiện nào?
3. Vì sao chỉ mục ghép làm câu lọc theo `created` chậm hơn quét cả bảng?
4. Với `WHERE status = ? AND created BETWEEN ? AND ?`, nên tạo chỉ mục theo thứ tự cột nào?
5. Ràng buộc `UNIQUE` khác chỉ mục unique ở đâu?
6. Vì sao mọi cột khóa ngoại nên có chỉ mục? Trên `order_item`, cột nào cần chỉ mục riêng?
