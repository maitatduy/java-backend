# 2. NOT NULL, UNIQUE, CHECK, DEFAULT

## Mục lục

1. [NOT NULL](#21-not-null)
2. [UNIQUE và NULL](#22-unique-và-null)
3. [UNIQUE không phân biệt hoa thường](#23-unique-không-phân-biệt-hoa-thường)
4. [UNIQUE nhiều cột](#24-unique-nhiều-cột)
5. [CHECK](#25-check)
6. [CHECK cho qua NULL](#26-check-cho-qua-null)
7. [DEFAULT](#27-default)
8. [Thêm ràng buộc vào bảng đã có dữ liệu](#28-thêm-ràng-buộc-vào-bảng-đã-có-dữ-liệu)
9. [Câu hỏi ôn tập](#29-câu-hỏi-ôn-tập)

---

## 2.1 NOT NULL

Cột không ghi gì thì **được phép rỗng**. Với mỗi cột, hãy hỏi: dòng này có nghĩa không nếu cột rỗng? Đơn hàng không có khách, sản phẩm không có giá thì không có nghĩa: khai báo `NOT NULL`.

Mặc định nên là `NOT NULL`, chỉ bỏ đi khi có lý do rõ ràng. Cột cho phép rỗng làm mọi truy vấn phức tạp hơn vì logic ba trị, phần 04.

---

## 2.2 UNIQUE và NULL

Kết quả thật với cột `email VARCHAR(50) UNIQUE`:

```text
> INSERT INTO u VALUES (1, 'a@x.com'), (2, NULL), (3, NULL)
rows affected: 3
> INSERT INTO u VALUES (4, 'a@x.com')
ERROR 23505: Unique index or primary key violation: "PUBLIC.CONSTRAINT_55 INDEX PUBLIC.CONSTRAINT_INDEX_5 ON PUBLIC.U(EMAIL NULLS FIRST) VALUES ( /* 1 */ 'a@x.com' )"
```

Hai dòng cùng `NULL` **không** vi phạm `UNIQUE`. Lý do: `NULL` nghĩa là "không biết", và hai giá trị không biết không được coi là bằng nhau. Muốn mỗi dòng bắt buộc có email và email không trùng, khai báo cả hai: `NOT NULL UNIQUE`.

Hầu hết các hệ cho phép nhiều `NULL` trong cột `UNIQUE`. SQL Server là ngoại lệ hay được nhắc tới. Kiểm tra trên hệ của bạn.

Một quan sát phụ từ cùng thí nghiệm: `SELECT * FROM u` không có `ORDER BY` trả các dòng theo thứ tự `2, 3, 5, 1`, không phải thứ tự chèn. Đúng như ghi chú nhập môn: không có `ORDER BY` thì không có thứ tự.

---

## 2.3 UNIQUE không phân biệt hoa thường

So sánh chuỗi trên H2 phân biệt hoa thường, nên `UNIQUE` cũng vậy. Kết quả thật:

```text
> INSERT INTO u VALUES (5, 'A@x.com')
rows affected: 1
```

`A@x.com` và `a@x.com` là cùng một hộp thư nhưng cả hai đều được lưu. Một cách chặn trên H2 là thêm **cột sinh tự động** chứa email chữ thường và đặt `UNIQUE` trên cột đó:

```sql
CREATE TABLE u2 (
  id        INT PRIMARY KEY,
  email     VARCHAR(50) NOT NULL,
  email_key VARCHAR(50) GENERATED ALWAYS AS (LOWER(email)) UNIQUE
);
```

Kết quả thật:

```text
> INSERT INTO u2 (id, email) VALUES (1, 'a@x.com')
rows affected: 1
> INSERT INTO u2 (id, email) VALUES (2, 'A@X.com')
ERROR 23505: Unique index or primary key violation: "PUBLIC.CONSTRAINT_A7 INDEX PUBLIC.CONSTRAINT_INDEX_A ON PUBLIC.U2(EMAIL_KEY NULLS FIRST) VALUES ( /* 1 */ 'a@x.com' )"
```

PostgreSQL cho phép chỉ mục duy nhất trên biểu thức `LOWER(email)` trực tiếp. Cách đơn giản nhất ở mọi hệ: chuẩn hóa email về chữ thường trong ứng dụng trước khi lưu.

---

## 2.4 UNIQUE nhiều cột

Một tòa nhà không có hai phòng cùng số, nhưng hai tòa khác nhau có thể có cùng số phòng:

```sql
CONSTRAINT uq_room UNIQUE (building, number)
```

Kết quả thật:

```text
> INSERT INTO room VALUES (1, 'A', 101), (2, 'A', 102), (3, 'B', 101)
rows affected: 3
> INSERT INTO room VALUES (4, 'A', 101)
ERROR 23505: Unique index or primary key violation: "PUBLIC.UQ_ROOM INDEX PUBLIC.UQ_ROOM_INDEX_2 ON PUBLIC.ROOM(BUILDING NULLS FIRST, NUMBER NULLS FIRST) VALUES ( /* key:1 */ 'A', 101)"
```

`UNIQUE (a, b)` khác với `UNIQUE (a)` cộng `UNIQUE (b)`. Cái đầu chỉ cấm trùng cả cặp, cái sau cấm trùng từng cột.

---

## 2.5 CHECK

`CHECK` kiểm tra một điều kiện trên giá trị của dòng. Điều kiện có thể dùng một cột hoặc nhiều cột:

```sql
CREATE TABLE product (
  id         INT PRIMARY KEY,
  price      DECIMAL(10,2) CONSTRAINT ck_price_positive CHECK (price > 0),
  sale_price DECIMAL(10,2),
  stock      INT NOT NULL DEFAULT 0,
  created_on DATE DEFAULT CURRENT_DATE,
  CONSTRAINT ck_sale_le_price CHECK (sale_price <= price)
);
```

Kết quả thật:

```text
> INSERT INTO product (id, price) VALUES (1, -5)
ERROR 23513: Check constraint violation: "CK_PRICE_POSITIVE: "
> INSERT INTO product (id, price, sale_price) VALUES (2, 100, 120)
ERROR 23513: Check constraint violation: "CK_SALE_LE_PRICE: "
```

Nhờ đặt tên, thông báo lỗi nói rõ quy tắc nào bị vi phạm.

| Nên dùng `CHECK` cho | Không dùng `CHECK` cho |
|---|---|
| Khoảng giá trị: giá dương, phần trăm từ 0 tới 100 | Điều kiện cần đọc bảng khác: dùng khóa ngoại |
| Tập giá trị: `status IN (...)` | Quy tắc nghiệp vụ hay thay đổi theo cấu hình |
| Quan hệ giữa các cột cùng dòng: ngày kết thúc sau ngày bắt đầu | Quy tắc trên nhiều dòng: tổng tiền theo khách |

---

## 2.6 CHECK cho qua NULL

Kết quả thật, cùng bảng `product` ở trên:

```text
> INSERT INTO product (id, price) VALUES (3, NULL)
rows affected: 1
> INSERT INTO product (id, price, sale_price) VALUES (4, 100, NULL)
rows affected: 1
```

`price > 0` với `price` rỗng cho kết quả **không biết**, không phải sai. `CHECK` chỉ từ chối khi điều kiện **sai hẳn**, nên dòng có `NULL` lọt qua.

Đây là cái bẫy hay gặp: tưởng `CHECK (price > 0)` đảm bảo mọi sản phẩm có giá dương, nhưng sản phẩm không có giá vẫn vào được. Cần kết hợp `NOT NULL`:

```sql
price DECIMAL(10,2) NOT NULL CONSTRAINT ck_price_positive CHECK (price > 0)
```

Với `sale_price` thì `NULL` là hợp lý, nghĩa là không giảm giá, nên `CHECK (sale_price <= price)` cho qua `NULL` là đúng ý.

---

## 2.7 DEFAULT

`DEFAULT` là giá trị dùng khi câu `INSERT` không truyền cột đó. Kết quả thật:

```text
> SELECT id, price, sale_price, stock, created_on IS NOT NULL AS has_date FROM product
ID | PRICE  | SALE_PRICE | STOCK | HAS_DATE
---+--------+------------+-------+---------
3  | NULL   | NULL       | 0     | true
4  | 100.00 | NULL       | 0     | true
(2 rows)
> INSERT INTO product (id, price, stock) VALUES (5, 50, NULL)
ERROR 23502: NULL not allowed for column "STOCK"
> INSERT INTO product (id, price, stock) VALUES (6, 50, DEFAULT)
rows affected: 1
```

Điểm quan trọng: truyền `NULL` **tường minh** không kích hoạt `DEFAULT`. `DEFAULT` chỉ dùng khi bỏ cột khỏi danh sách hoặc viết từ khóa `DEFAULT`. Vì vậy cột có `DEFAULT` vẫn nên có `NOT NULL` nếu không được phép rỗng.

Lỗi thường gặp với ORM: entity Java có field `stock` bằng `null`, framework sinh câu `INSERT` có cả cột `stock` với giá trị `NULL`, `DEFAULT` không có tác dụng.

---

## 2.8 Thêm ràng buộc vào bảng đã có dữ liệu

Khi thêm ràng buộc, hệ quản trị kiểm tra **mọi dòng hiện có**. Kết quả thật với bảng có một người tuổi `-1`:

```text
> ALTER TABLE person ADD CONSTRAINT ck_age CHECK (age >= 0)
ERROR 23513: Check constraint violation: "CK_AGE"
> DELETE FROM person WHERE age < 0
rows affected: 1
> ALTER TABLE person ADD CONSTRAINT ck_age CHECK (age >= 0)
ok
> ALTER TABLE person DROP CONSTRAINT ck_age
ok
```

Quy trình thêm ràng buộc vào hệ thống đang chạy:

1. Tìm dữ liệu vi phạm bằng `SELECT` với điều kiện ngược lại: `WHERE NOT (age >= 0)`.
2. Sửa hoặc xóa dữ liệu vi phạm.
3. Thêm ràng buộc.
4. Sửa code để không sinh dữ liệu vi phạm nữa, nếu không lần ghi sau sẽ lỗi.

Thêm ràng buộc càng muộn thì càng nhiều dữ liệu bẩn phải dọn. Khai báo ràng buộc ngay khi tạo bảng.

---

## 2.9 Câu hỏi ôn tập

1. Vì sao nên mặc định `NOT NULL`?
2. Cột `UNIQUE` có nhận hai dòng `NULL` không? Vì sao?
3. Làm thế nào chặn email trùng khi khác hoa thường?
4. `UNIQUE (a, b)` khác `UNIQUE (a)` cộng `UNIQUE (b)` thế nào?
5. Vì sao `CHECK (price > 0)` không chặn được `price` rỗng?
6. Truyền `NULL` tường minh vào cột có `DEFAULT` thì sao?
7. Các bước thêm `CHECK` vào bảng đang có dữ liệu vi phạm?
