# 1. Chỉ mục hoạt động thế nào

## Mục lục

1. [Quét cả bảng](#11-quét-cả-bảng)
2. [Chỉ mục giống mục lục cuối sách](#12-chỉ-mục-giống-mục-lục-cuối-sách)
3. [Cây B](#13-cây-b)
4. [Tạo chỉ mục và đo lại](#14-tạo-chỉ-mục-và-đo-lại)
5. [Chỉ mục có sẵn](#15-chỉ-mục-có-sẵn)
6. [Chỉ mục giúp gì ngoài WHERE](#16-chỉ-mục-giúp-gì-ngoài-where)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Quét cả bảng

Bảng `big_order` có một triệu đơn hàng, mỗi khách khoảng 10 đơn. Tìm đơn của khách 4242 khi chưa có chỉ mục:

```sql
CREATE TABLE big_order (
  id BIGINT PRIMARY KEY, customer_id INT NOT NULL, status VARCHAR(10) NOT NULL,
  created DATE NOT NULL, amount INT NOT NULL, email VARCHAR(50) NOT NULL
);
INSERT INTO big_order SELECT X, MOD(X * 7919, 100000), ..., 'user' || X || '@example.com'
FROM SYSTEM_RANGE(1, 1000000);
```

Kết quả thật, rút gọn danh sách cột:

```text
> EXPLAIN SELECT * FROM big_order WHERE customer_id = 4242
SELECT ...
FROM "PUBLIC"."BIG_ORDER"
    /* PUBLIC.BIG_ORDER.tableScan */
WHERE "CUSTOMER_ID" = 4242
```

`tableScan` nghĩa là **quét cả bảng**: đọc lần lượt một triệu dòng, kiểm tra từng dòng có `customer_id = 4242` không, để tìm ra 10 dòng. Thời gian thật trên máy thử, mỗi lần một mã khách khác nhau để tránh bộ nhớ đệm kết quả của H2:

| Lần | Thời gian |
|---|---|
| Khách 4242 | 246 ms |
| Khách 4243 | 135 ms |
| Khách 4244 | 117 ms |

Vài trăm mili giây cho một câu có vẻ chấp nhận được. Nhưng nếu trang web gọi câu này 100 lần mỗi giây, cơ sở dữ liệu không theo kịp. Và bảng tăng gấp mười thì thời gian cũng tăng gấp mười.

---

## 1.2 Chỉ mục giống mục lục cuối sách

Tìm mọi trang nhắc tới "khóa ngoại" trong một cuốn sách 500 trang: đọc hết từng trang là quét cả bảng. Mục lục cuối sách liệt kê các từ khóa **theo thứ tự chữ cái**, kèm số trang. Tra mục lục rồi lật thẳng tới trang cần.

**Chỉ mục**, index, là cấu trúc dữ liệu riêng, lưu giá trị của một hoặc vài cột **đã sắp xếp**, kèm vị trí của dòng tương ứng trong bảng:

```text
Chỉ mục trên customer_id         Bảng big_order
customer_id | vị trí dòng
4241        | ...
4242        | dòng 94318  ──────► id 94318, khách 4242, ...
4242        | dòng 194318 ──────► id 194318, khách 4242, ...
4242        | ...
4243        | ...
```

Vì đã sắp xếp, tìm `4242` không cần đọc hết mà tìm kiếm nhị phân được.

---

## 1.3 Cây B

Hầu hết hệ quản trị lưu chỉ mục dưới dạng **cây B**, B-tree, cụ thể là biến thể B+ tree:

```text
                     [ 30000 | 60000 ]                    gốc
                    /        |        \
       [10000|20000]   [40000|50000]   [70000|80000|90000] nhánh
        /    |    \
  [... 4241 4242 4242 4243 ...]  ...                      lá: giá trị + vị trí dòng
```

| Đặc điểm | Hệ quả |
|---|---|
| Mỗi nút chứa hàng trăm khóa | Cây rất thấp: một triệu dòng chỉ cần khoảng 3 tầng |
| Lá được sắp xếp và nối với nhau | Tìm khoảng `BETWEEN`, `>`, `LIKE 'abc%'` nhanh: tìm đầu khoảng rồi đi dọc lá |
| Tìm một giá trị đi từ gốc xuống lá | Số bước tăng theo logarit số dòng, không tăng tuyến tính |

Một triệu dòng cần khoảng 3 bước, một tỷ dòng cần khoảng 4 hoặc 5 bước. Đó là lý do chỉ mục giữ thời gian gần như không đổi khi bảng lớn lên.

---

## 1.4 Tạo chỉ mục và đo lại

```sql
CREATE INDEX idx_order_customer ON big_order (customer_id);
```

Kết quả thật:

```text
> EXPLAIN SELECT * FROM big_order WHERE customer_id = 4242
SELECT ...
FROM "PUBLIC"."BIG_ORDER"
    /* PUBLIC.IDX_ORDER_CUSTOMER: CUSTOMER_ID = 4242 */
WHERE "CUSTOMER_ID" = 4242
```

Kế hoạch giờ dùng `IDX_ORDER_CUSTOMER` với điều kiện `CUSTOMER_ID = 4242`. Thời gian thật:

| Lần | Không chỉ mục | Có chỉ mục |
|---|---|---|
| 1 | 246 ms | 3 ms |
| 2 | 135 ms | 0 ms |
| 3 | 117 ms | 0 ms |

Nhanh hơn khoảng 100 lần, và câu truy vấn **không đổi một chữ**. Chỉ mục là cơ chế vật lý trong suốt với câu SQL: bộ tối ưu tự quyết định có dùng hay không.

Đặt tên chỉ mục theo quy ước để dễ quản lý, ví dụ `idx_<bảng>_<cột>`. Xóa bằng `DROP INDEX idx_order_customer`.

---

## 1.5 Chỉ mục có sẵn

Khóa chính luôn có chỉ mục. Kết quả thật:

```text
> EXPLAIN SELECT * FROM big_order WHERE id = 500000
    /* PUBLIC.PRIMARY_KEY_2: ID = CAST(500000 AS BIGINT) */
```

Ràng buộc `UNIQUE` cũng được thực hiện bằng chỉ mục unique. Trên bộ dữ liệu mẫu, H2 còn tự tạo chỉ mục cho **mọi khóa ngoại**. Kết quả thật:

```text
> SELECT TABLE_NAME, INDEX_NAME, INDEX_TYPE_NAME FROM INFORMATION_SCHEMA.INDEXES WHERE TABLE_SCHEMA = 'PUBLIC' ORDER BY TABLE_NAME, INDEX_NAME
TABLE_NAME | INDEX_NAME          | INDEX_TYPE_NAME
-----------+---------------------+----------------
CATEGORY   | CONSTRAINT_INDEX_3  | INDEX
CATEGORY   | PRIMARY_KEY_3       | PRIMARY KEY
CUSTOMER   | CONSTRAINT_INDEX_5  | UNIQUE INDEX
CUSTOMER   | PRIMARY_KEY_5       | PRIMARY KEY
ORDERS     | CONSTRAINT_INDEX_8  | INDEX
ORDERS     | PRIMARY_KEY_8       | PRIMARY KEY
ORDER_ITEM | CONSTRAINT_INDEX_4  | INDEX
ORDER_ITEM | CONSTRAINT_INDEX_4B | INDEX
ORDER_ITEM | PRIMARY_KEY_4       | PRIMARY KEY
PRODUCT    | CONSTRAINT_INDEX_1  | INDEX
PRODUCT    | PRIMARY_KEY_1       | PRIMARY KEY
(11 rows)
```

| Hệ | Khóa chính, `UNIQUE` | Khóa ngoại |
|---|---|---|
| H2 | Tự tạo chỉ mục | Tự tạo chỉ mục |
| MySQL InnoDB | Tự tạo chỉ mục | Tự tạo nếu chưa có chỉ mục phù hợp |
| PostgreSQL | Tự tạo chỉ mục | **Không** tự tạo, phải tạo tay |

Trên PostgreSQL, quên chỉ mục cho cột khóa ngoại làm phép nối chậm, và xóa dòng cha phải quét cả bảng con để kiểm tra ràng buộc. Ghi chú 2 nói thêm.

---

## 1.6 Chỉ mục giúp gì ngoài WHERE

| Thao tác | Chỉ mục giúp bằng cách |
|---|---|
| `WHERE col = ?`, `>`, `BETWEEN` | Tìm thẳng tới khoảng giá trị |
| `JOIN ... ON b.fk = a.id` | Tìm dòng khớp ở bảng kia cho mỗi dòng bên này |
| `ORDER BY col` | Đọc dọc lá theo thứ tự sẵn có, khỏi sắp xếp |
| `MIN(col)`, `MAX(col)` | Lấy lá đầu hoặc cuối |
| Phân trang keyset ở phần 04 | `WHERE id > ? ORDER BY id` đi thẳng tới vị trí |
| Kiểm tra `UNIQUE`, khóa ngoại | Tìm nhanh giá trị trùng hoặc dòng cha |

---

## 1.7 Câu hỏi ôn tập

1. `tableScan` trong kế hoạch của H2 nghĩa là gì? Vì sao nó chậm dần khi bảng lớn lên?
2. Giải thích chỉ mục bằng ví dụ mục lục sách.
3. Vì sao cây B một triệu dòng chỉ cần khoảng 3 tầng? Vì sao lá được nối với nhau?
4. Thêm chỉ mục có phải sửa câu truy vấn không?
5. Những chỉ mục nào được tạo tự động? PostgreSQL khác H2 ở điểm nào?
6. Kể bốn loại thao tác mà chỉ mục giúp nhanh hơn.
