# 4. Chọn khóa và quy ước đặt tên

## Mục lục

1. [Khóa tự nhiên và khóa thay thế](#41-khóa-tự-nhiên-và-khóa-thay-thế)
2. [Khi khóa tự nhiên thay đổi](#42-khi-khóa-tự-nhiên-thay-đổi)
3. [Số tự tăng hay UUID](#43-số-tự-tăng-hay-uuid)
4. [Đo tốc độ chèn](#44-đo-tốc-độ-chèn)
5. [Từ khóa và chữ hoa chữ thường](#45-từ-khóa-và-chữ-hoa-chữ-thường)
6. [Quy ước đặt tên](#46-quy-ước-đặt-tên)
7. [Câu hỏi ôn tập](#47-câu-hỏi-ôn-tập)

---

## 4.1 Khóa tự nhiên và khóa thay thế

| Loại | Nghĩa | Ví dụ |
|---|---|---|
| Khóa tự nhiên | Thuộc tính có sẵn trong nghiệp vụ, vốn đã duy nhất | Email, số căn cước, mã ISBN, mã tiền tệ `VND` |
| Khóa thay thế | Giá trị do hệ thống sinh ra, không mang nghĩa nghiệp vụ | `id` tự tăng, UUID |

Thực tế, đa số bảng dùng **khóa thay thế** làm khóa chính, và giữ khóa tự nhiên bằng ràng buộc `UNIQUE`, như bảng `customer` có `id` là khóa chính và `email UNIQUE`. Lý do:

- Khóa tự nhiên **có thể đổi**: người dùng đổi email, căn cước đổi định dạng.
- Khóa tự nhiên **có thể không có** lúc tạo: khách chưa cung cấp số điện thoại.
- Khóa tự nhiên thường **dài**: mọi bảng con lặp lại nó trong cột khóa ngoại và chỉ mục.
- Cái tưởng duy nhất **hóa ra không**: hai người dùng chung một email gia đình.

Khóa tự nhiên vẫn hợp với bảng tra cứu nhỏ, ổn định, được chuẩn quốc tế quy định: mã quốc gia `VN`, mã tiền tệ `USD`.

---

## 4.2 Khi khóa tự nhiên thay đổi

Bảng `member` dùng email làm khóa chính, bảng `post` trỏ tới bằng email. Người dùng đổi email. Kết quả thật:

```text
> UPDATE member SET email = 'an@new.com' WHERE email = 'an@old.com'
ERROR 23503: Referential integrity constraint violation: "CONSTRAINT_25: PUBLIC.POST FOREIGN KEY(AUTHOR_EMAIL) REFERENCES PUBLIC.MEMBER(EMAIL) ('an@old.com')"
```

Khóa ngoại chặn việc đổi vì các bài viết vẫn trỏ tới email cũ. Thêm `ON UPDATE CASCADE`. Kết quả thật:

```text
> CREATE TABLE post (id INT PRIMARY KEY, author_email VARCHAR(100) REFERENCES member (email) ON UPDATE CASCADE, title VARCHAR(50))
ok
> UPDATE member SET email = 'an@new.com' WHERE email = 'an@old.com'
rows affected: 1
> SELECT * FROM post ORDER BY id
ID | AUTHOR_EMAIL | TITLE
---+--------------+------
1  | an@new.com   | Bài 1
2  | an@new.com   | Bài 2
(2 rows)
```

Chạy được, nhưng đổi một email phải sửa **mọi dòng** ở **mọi bảng** trỏ tới nó, khóa tất cả các dòng đó trong giao dịch. Bộ nhớ đệm, log, hệ thống khác lưu email cũ cũng bị lệch. Với khóa thay thế, đổi email chỉ sửa một ô.

---

## 4.3 Số tự tăng hay UUID

Hai lựa chọn phổ biến cho khóa thay thế:

```sql
id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY   -- số tự tăng
id UUID DEFAULT RANDOM_UUID() PRIMARY KEY            -- UUID, cú pháp H2
```

UUID là số 128 bit, thường viết thành chuỗi 36 ký tự. Kết quả thật:

```text
> SELECT RANDOM_UUID() AS u1, RANDOM_UUID() AS u2
U1                                   | U2
-------------------------------------+-------------------------------------
4d849d03-b494-45b0-9f1b-6aadeb0d7cb2 | 3b0e3d77-f173-4415-89bd-8a6d11e0577d
(1 row)
> SELECT OCTET_LENGTH(CAST(RANDOM_UUID() AS VARCHAR(36))) AS as_text, OCTET_LENGTH(CAST(RANDOM_UUID() AS BINARY(16))) AS as_binary, OCTET_LENGTH(CAST(1 AS BIGINT)) AS bigint_bytes
AS_TEXT | AS_BINARY | BIGINT_BYTES
--------+-----------+-------------
36      | 16        | 8
(1 row)
```

| | `BIGINT` tự tăng | UUID |
|---|---|---|
| Kích thước | 8 byte | 16 byte kiểu nhị phân, 36 byte nếu lưu chuỗi |
| Sinh ở đâu | Cơ sở dữ liệu, phải chèn mới biết | Bất cứ đâu, kể cả ứng dụng trước khi chèn |
| Đoán được | Có: `/orders/1001` gợi ý có `/orders/1002` | Không |
| Gộp dữ liệu nhiều nguồn | Dễ trùng | Gần như không trùng |
| Thứ tự chèn | Tăng dần, chèn vào cuối chỉ mục | UUID ngẫu nhiên rải khắp chỉ mục |
| Đọc và gõ | Dễ | Khó |

Lưu UUID bằng kiểu riêng: `UUID` của PostgreSQL và H2, `BINARY(16)` của MySQL. Lưu dạng `VARCHAR(36)` tốn hơn gấp đôi.

**UUID phiên bản 7** có phần đầu là thời gian nên tăng dần theo thời điểm tạo, giữ được ưu điểm của UUID mà giảm nhược điểm chèn ngẫu nhiên. Một cách dung hòa khác: khóa chính `BIGINT` dùng nội bộ, thêm cột UUID `UNIQUE` để lộ ra API.

---

## 4.4 Đo tốc độ chèn

Ba bảng giống nhau, chỉ khác khóa chính, mỗi lần chèn 500 nghìn dòng. Thời gian thật:

| Khóa chính | Chèn lần 1 | Xóa hết | Chèn lần 2 |
|---|---|---|---|
| `BIGINT` tự tăng | 4452 ms | 1974 ms | 3164 ms |
| `UUID` ngẫu nhiên | 7795 ms | 5028 ms | 8194 ms |
| `VARCHAR(36)` chứa UUID | 9037 ms | 6823 ms | 7199 ms |

Khóa UUID ngẫu nhiên chậm hơn khoảng hai lần trên H2. Nguyên nhân: giá trị tăng dần luôn được thêm vào lá cuối cùng của cây B, còn giá trị ngẫu nhiên phải chèn vào giữa cây, làm nhiều trang phải tách và ghi lại. Ba dòng đầu theo thứ tự chỉ mục cho thấy UUID không theo thứ tự chèn. Kết quả thật:

```text
> SELECT id FROM k_uuid FETCH FIRST 3 ROWS ONLY
00002710-f20c-4f34-8500-4603a754ae35
00004178-c14f-4e9d-b1bf-d94168644208
0000536f-a327-451a-a1f7-f518b9f5527f
```

Mức chênh lệch phụ thuộc hệ quản trị. MySQL InnoDB lưu cả dòng theo thứ tự khóa chính nên chịu ảnh hưởng rõ rệt.

---

## 4.5 Từ khóa và chữ hoa chữ thường

Một số tên tự nhiên lại là **từ khóa** SQL. Kết quả thật:

```text
> CREATE TABLE order (id INT PRIMARY KEY)
ERROR 42001: Syntax error in SQL statement "CREATE TABLE [*]order (id INT PRIMARY KEY)"; expected "identifier"
> CREATE TABLE user (id INT PRIMARY KEY)
ERROR 42001: Syntax error in SQL statement "CREATE TABLE [*]user (id INT PRIMARY KEY)"; expected "identifier"
```

Vì vậy bộ dữ liệu mẫu dùng `orders` và các ví dụ dùng `app_user`. Có thể đặt tên trong dấu nháy kép, nhưng sau đó **mọi** câu lệnh đều phải nháy. Kết quả thật:

```text
> CREATE TABLE "Order" (id INT PRIMARY KEY)
ok
> SELECT * FROM Order
ERROR 42001: Syntax error in SQL statement "SELECT * FROM [*]Order"; expected "identifier"
```

Tên không có nháy bị chuyển thành chữ hoa trên H2, chữ thường trên PostgreSQL. Tên kiểu camelCase vì thế mất ranh giới từ. Kết quả thật:

```text
> CREATE TABLE OrderItem (id INT PRIMARY KEY, productId INT)
ok
> SELECT TABLE_NAME, COLUMN_NAME FROM INFORMATION_SCHEMA.COLUMNS WHERE TABLE_NAME IN ('ORDERITEM', 'Order') ORDER BY TABLE_NAME, COLUMN_NAME
TABLE_NAME | COLUMN_NAME
-----------+------------
ORDERITEM  | ID
ORDERITEM  | PRODUCTID
Order      | ID
(3 rows)
```

`OrderItem` thành `ORDERITEM`, `productId` thành `PRODUCTID`. Đó là lý do SQL dùng **snake_case**: `order_item`, `product_id` vẫn đọc được dù hoa hay thường.

---

## 4.6 Quy ước đặt tên

Không có chuẩn duy nhất. Điều quan trọng là **nhất quán** trong cả dự án. Một bộ quy ước phổ biến:

| Đối tượng | Quy ước | Ví dụ |
|---|---|---|
| Bảng | snake_case, số ít hoặc số nhiều nhưng thống nhất | `customer`, `order_item` |
| Khóa chính | `id` | `customer.id` |
| Khóa ngoại | tên bảng số ít cộng `_id` | `customer_id`, `parent_id` cho tự tham chiếu |
| Cột đúng sai | tiền tố `is_`, `has_` | `is_active`, `has_paid` |
| Thời điểm | hậu tố `_at` | `created_at`, `deleted_at` |
| Ngày | hậu tố `_date` hoặc `_on` | `birth_date`, `order_date` |
| Bảng trung gian | tên quan hệ hoặc ghép hai bảng | `enrollment`, `student_course` |
| Chỉ mục | `idx_bảng_cột` | `idx_orders_customer_id` |
| Ràng buộc | `pk_`, `fk_`, `uq_`, `ck_` cộng bảng và cột | `fk_orders_customer`, `uq_customer_email` |

Đặt tên ràng buộc rõ ràng giúp đọc lỗi dễ hơn nhiều. So sánh `CONSTRAINT_25` trong lỗi ở mục 4.2 với `fk_post_member` khi tạo bằng `CONSTRAINT fk_post_member FOREIGN KEY ...`.

Tránh:

- Từ khóa SQL: `order`, `user`, `group`, `key`, `value`, `day`. Trên H2 2.4.240, dùng cả sáu tên này không có nháy đều báo lỗi `42001`.
- Viết tắt khó hiểu: `cst_nm` thay vì `customer_name`.
- Tiền tố kiểu `tbl_customer`, `col_name`: không thêm thông tin.
- Trộn ngôn ngữ: `khach_hang` cạnh `order_item`.

---

## 4.7 Câu hỏi ôn tập

1. Phân biệt khóa tự nhiên và khóa thay thế. Vì sao đa số bảng dùng khóa thay thế?
2. Điều gì xảy ra khi đổi giá trị khóa tự nhiên đang được bảng khác tham chiếu?
3. So sánh `BIGINT` tự tăng và UUID về kích thước, khả năng đoán, tốc độ chèn.
4. Vì sao UUID ngẫu nhiên làm chèn chậm hơn? UUID phiên bản 7 giải quyết thế nào?
5. Vì sao SQL dùng snake_case thay vì camelCase?
6. Đặt tên cho: khóa ngoại từ `order_item` tới `product`, cột thời điểm xóa, ràng buộc email duy nhất của `customer`.
