# 2. Ngôn ngữ SQL và các phương ngữ

## Mục lục

1. [SQL là ngôn ngữ khai báo](#21-sql-là-ngôn-ngữ-khai-báo)
2. [Năm nhóm lệnh](#22-năm-nhóm-lệnh)
3. [Chuẩn SQL và phương ngữ](#23-chuẩn-sql-và-phương-ngữ)
4. [Tên định danh và chữ hoa chữ thường](#24-tên-định-danh-và-chữ-hoa-chữ-thường)
5. [Từ khóa dành riêng](#25-từ-khóa-dành-riêng)
6. [Chuỗi và chú thích](#26-chuỗi-và-chú-thích)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 SQL là ngôn ngữ khai báo

SQL, Structured Query Language, là ngôn ngữ để định nghĩa và truy vấn dữ liệu quan hệ. Khác với Java, SQL là ngôn ngữ **khai báo**: bạn nói **muốn gì**, không nói **làm thế nào**.

```sql
SELECT name FROM customer WHERE city = 'Hà Nội' ORDER BY name;
```

Câu trên không nói "mở file, duyệt từng dòng, so sánh, sắp xếp". Bộ tối ưu của hệ quản trị tự chọn cách làm: quét cả bảng hay dùng chỉ mục, sắp xếp trong bộ nhớ hay trên đĩa. Viết cùng một ý theo kiểu Java:

```java
List<String> result = new ArrayList<>();
for (Customer c : customers) {
    if ("Hà Nội".equals(c.city())) result.add(c.name());
}
Collections.sort(result);
```

Hệ quả thực tế: hai câu SQL cho cùng kết quả có thể chạy nhanh chậm rất khác nhau, tùy bộ tối ưu chọn kế hoạch gì. Phần 09 học cách đọc kế hoạch thực thi.

---

## 2.2 Năm nhóm lệnh

| Nhóm | Tên đầy đủ | Lệnh tiêu biểu | Tác động |
|---|---|---|---|
| DDL | Data Definition Language | `CREATE`, `ALTER`, `DROP` | Cấu trúc: bảng, cột, chỉ mục |
| DML | Data Manipulation Language | `INSERT`, `UPDATE`, `DELETE`, `MERGE` | Dữ liệu trong bảng |
| DQL | Data Query Language | `SELECT` | Đọc dữ liệu |
| DCL | Data Control Language | `GRANT`, `REVOKE` | Quyền truy cập |
| TCL | Transaction Control Language | `COMMIT`, `ROLLBACK`, `SAVEPOINT` | Giao dịch |

Có tài liệu gộp `SELECT` vào DML. Cách chia không quan trọng bằng việc biết mỗi lệnh tác động lên cái gì.

Ví dụ DCL trên H2, cấp rồi thu hồi quyền đọc bảng `product` cho một tài khoản báo cáo. Kết quả thật:

```text
> GRANT SELECT ON product TO report
ok
> SELECT GRANTEE, TABLE_NAME, PRIVILEGE_TYPE FROM INFORMATION_SCHEMA.TABLE_PRIVILEGES WHERE GRANTEE = 'REPORT'
GRANTEE | TABLE_NAME | PRIVILEGE_TYPE
--------+------------+---------------
REPORT  | PRODUCT    | SELECT
(1 row)
> REVOKE SELECT ON product FROM report
ok
```

Trong thực tế, tài khoản ứng dụng chỉ nên có quyền DML trên các bảng của nó, không có quyền `DROP`. Tài khoản báo cáo chỉ nên có quyền `SELECT`.

---

## 2.3 Chuẩn SQL và phương ngữ

SQL có chuẩn ISO, nhưng mỗi hệ quản trị cài đặt một phần chuẩn và thêm cú pháp riêng, gọi là **phương ngữ**, dialect. Một vài khác biệt hay gặp:

| Việc cần làm | SQL chuẩn | Cú pháp riêng hay gặp |
|---|---|---|
| Lấy 2 dòng đầu | `FETCH FIRST 2 ROWS ONLY` | `LIMIT 2` ở MySQL, PostgreSQL; `TOP 2` ở SQL Server |
| Nối chuỗi | `'a' \|\| 'b'` | `CONCAT('a', 'b')` ở MySQL |
| Tên định danh có ký tự đặc biệt | `"order"` | `` `order` `` ở MySQL |
| Tự tăng khóa chính | `GENERATED ALWAYS AS IDENTITY` | `AUTO_INCREMENT` ở MySQL, `SERIAL` ở PostgreSQL |

H2 chấp nhận khá nhiều biến thể. Kết quả thật trên H2 ở chế độ mặc định, cả ba cách lấy 2 dòng đầu đều chạy:

```text
> SELECT name FROM product ORDER BY price DESC FETCH FIRST 2 ROWS ONLY
NAME
-----------
Màn hình 24
Tai nghe
(2 rows)
```

`LIMIT 2` và `TOP 2` cho cùng kết quả. Khi bật chế độ tương thích `MODE=MySQL` hoặc `MODE=PostgreSQL`, `TOP 2` bị từ chối:

```text
> SELECT TOP 2 name FROM product ORDER BY price DESC
ERROR 42000: Syntax error in SQL statement "SELECT TOP [*]2 name FROM product ORDER BY price DESC"
```

Bài học: câu SQL chạy được trên H2 chưa chắc chạy được trên hệ thật. Module này ưu tiên SQL chuẩn, và ghi rõ khi một cú pháp là riêng của một hệ.

---

## 2.4 Tên định danh và chữ hoa chữ thường

**Từ khóa** không phân biệt hoa thường: `select`, `SELECT`, `Select` như nhau. Quy ước phổ biến là viết từ khóa chữ hoa, tên bảng và cột chữ thường.

**Tên định danh không đặt trong nháy kép** được H2 đổi sang chữ hoa. Kết quả thật:

```text
> create table Student (Id int primary key, FullName varchar(50))
ok
> SELECT id, fullname FROM STUDENT
ID | FULLNAME
---+---------
1  | An
(1 row)
> SELECT TABLE_NAME, COLUMN_NAME FROM INFORMATION_SCHEMA.COLUMNS WHERE TABLE_NAME = 'STUDENT'
TABLE_NAME | COLUMN_NAME
-----------+------------
STUDENT    | ID
STUDENT    | FULLNAME
(2 rows)
```

**Tên trong nháy kép** giữ nguyên hoa thường và phải viết đúng y hệt mỗi lần dùng:

```text
> CREATE TABLE "Teacher" ("Id" INT, "FullName" VARCHAR(50))
ok
> SELECT * FROM Teacher
ERROR 42S03: Table "TEACHER" not found (candidates are: "Teacher")
> SELECT * FROM "Teacher"
Id | FullName
---+---------
(0 rows)
```

PostgreSQL làm ngược lại: đổi tên không nháy sang **chữ thường**. Quy tắc an toàn cho mọi hệ: đặt tên bằng chữ thường, nối bằng dấu gạch dưới, không dùng nháy kép: `order_item`, `created_at`.

---

## 2.5 Từ khóa dành riêng

Một số từ là từ khóa dành riêng, không dùng làm tên bảng hay tên cột nếu không đặt trong nháy kép. Kết quả thật trên H2:

```text
> CREATE TABLE order (id INT)
ERROR 42001: Syntax error in SQL statement "CREATE TABLE [*]order (id INT)"; expected "identifier"
> CREATE TABLE user (id INT)
ERROR 42001: Syntax error in SQL statement "CREATE TABLE [*]user (id INT)"; expected "identifier"
> CREATE TABLE "order" (id INT)
ok
```

Cột tên `year` cũng bị H2 từ chối với cùng lỗi `expected "identifier"`. Dấu `[*]` trong thông báo chỉ đúng vị trí H2 không hiểu.

Đó là lý do bộ dữ liệu mẫu đặt tên bảng là `orders` thay vì `order`. Dùng nháy kép để né thì mọi câu SQL sau này đều phải nhớ nháy kép, dễ quên. Chọn tên khác ngay từ đầu: `orders`, `app_user`, `pub_year`.

---

## 2.6 Chuỗi và chú thích

| Cú pháp | Ý nghĩa | Ví dụ |
|---|---|---|
| `'...'` | Chuỗi ký tự | `'Hà Nội'` |
| `''` trong chuỗi | Một dấu nháy đơn | `'It''s ok'` cho ra `It's ok` |
| `"..."` | Tên định danh, không phải chuỗi | `"Teacher"` |
| `-- ...` | Chú thích tới cuối dòng | `-- lấy khách Hà Nội` |
| `/* ... */` | Chú thích nhiều dòng | |
| `;` | Kết thúc câu lệnh | |

So sánh chuỗi trên H2 **phân biệt hoa thường**. Kết quả thật:

```text
> SELECT 'It''s ok' AS s, 'An' = 'an' AS same_case
S       | SAME_CASE
--------+----------
It's ok | false
(1 row)
> SELECT name FROM customer WHERE city = 'hà nội'
(0 rows)
> SELECT name FROM customer WHERE LOWER(city) = 'hà nội'
NAME
----
An
Chi
(2 rows)
```

MySQL với cấu hình mặc định thường so sánh **không** phân biệt hoa thường. Đây là một khác biệt hay gây lỗi khi chuyển hệ: luôn kiểm tra quy tắc so sánh, collation, của cơ sở dữ liệu bạn dùng.

---

## 2.7 Câu hỏi ôn tập

1. Ngôn ngữ khai báo khác ngôn ngữ mệnh lệnh ở điểm nào? Ai quyết định cách chạy câu SQL?
2. Kể năm nhóm lệnh SQL và một lệnh tiêu biểu của mỗi nhóm.
3. Vì sao câu SQL chạy được trên H2 chưa chắc chạy được trên MySQL?
4. H2 xử lý tên định danh không có nháy kép thế nào? PostgreSQL thì sao?
5. Vì sao không nên đặt tên bảng là `order` hay `user`?
6. Viết chuỗi `Rock'n'Roll` trong SQL.
7. `"name"` và `'name'` khác nhau thế nào?
