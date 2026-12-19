# 1. Tạo, sửa, xóa bảng

## Mục lục

1. [CREATE TABLE](#11-create-table)
2. [IF NOT EXISTS và cái bẫy của nó](#12-if-not-exists-và-cái-bẫy-của-nó)
3. [Thêm cột vào bảng đã có dữ liệu](#13-thêm-cột-vào-bảng-đã-có-dữ-liệu)
4. [Đổi tên, đổi kiểu, xóa cột](#14-đổi-tên-đổi-kiểu-xóa-cột)
5. [Xem cấu trúc bảng](#15-xem-cấu-trúc-bảng)
6. [Sao chép bảng](#16-sao-chép-bảng)
7. [DROP TABLE](#17-drop-table)
8. [Câu hỏi ôn tập](#18-câu-hỏi-ôn-tập)

---

## 1.1 CREATE TABLE

```sql
CREATE TABLE employee (
  id   INT PRIMARY KEY,
  name VARCHAR(50) NOT NULL
);
```

Cú pháp chung:

```text
CREATE TABLE tên_bảng (
  tên_cột kiểu_dữ_liệu [ràng buộc của cột],
  ...
  [ràng buộc của bảng]
);
```

Mỗi cột cần ít nhất tên và kiểu. Ràng buộc như `PRIMARY KEY`, `NOT NULL`, `DEFAULT` là tùy chọn, nhưng một bảng thật hầu như luôn có khóa chính. Phần 02 học kỹ các ràng buộc.

Tạo trùng tên báo lỗi. Kết quả thật:

```text
> CREATE TABLE employee (id INT PRIMARY KEY)
ERROR 42S01: Table "EMPLOYEE" already exists
```

---

## 1.2 IF NOT EXISTS và cái bẫy của nó

`IF NOT EXISTS` bỏ qua lệnh khi bảng đã tồn tại:

```text
> CREATE TABLE IF NOT EXISTS employee (id INT PRIMARY KEY)
ok
```

Câu trên báo `ok` dù định nghĩa **khác hẳn** bảng hiện có: chỉ có một cột `id`. H2 không so sánh cấu trúc, chỉ thấy tên đã có và bỏ qua. Bảng `employee` vẫn giữ nguyên cột `name`.

Hệ quả: sửa định nghĩa trong script `CREATE TABLE IF NOT EXISTS` rồi chạy lại **không** cập nhật bảng. Muốn đổi cấu trúc bảng đã có, phải dùng `ALTER TABLE`, hoặc dùng công cụ quản lý phiên bản lược đồ như Flyway, phần 13.

---

## 1.3 Thêm cột vào bảng đã có dữ liệu

Bảng có hai nhân viên. Thêm cột cho phép rỗng thì dòng cũ nhận `NULL`:

```sql
ALTER TABLE employee ADD COLUMN salary DECIMAL(12,2);
```

Thêm cột **bắt buộc** mà không có giá trị mặc định thì thất bại, vì các dòng cũ không có giá trị nào hợp lệ. Kết quả thật:

```text
> ALTER TABLE employee ADD COLUMN dept VARCHAR(20) NOT NULL
ERROR 23502: NULL not allowed for column "DEPT"
> ALTER TABLE employee ADD COLUMN dept VARCHAR(20) NOT NULL DEFAULT 'IT'
ok
> SELECT * FROM employee
ID | NAME | SALARY | DEPT
---+------+--------+-----
1  | An   | NULL   | IT
2  | Bình | NULL   | IT
(2 rows)
```

| Muốn thêm | Cách làm |
|---|---|
| Cột tùy chọn | `ADD COLUMN c kiểu` |
| Cột bắt buộc, có giá trị chung hợp lý | `ADD COLUMN c kiểu NOT NULL DEFAULT giá_trị` |
| Cột bắt buộc, giá trị khác nhau từng dòng | Thêm cột cho phép rỗng, `UPDATE` điền dữ liệu, rồi `ALTER COLUMN c SET NOT NULL` |

---

## 1.4 Đổi tên, đổi kiểu, xóa cột

```sql
ALTER TABLE employee RENAME COLUMN name TO full_name;
ALTER TABLE employee ALTER COLUMN full_name SET DATA TYPE VARCHAR(100);
ALTER TABLE employee DROP COLUMN salary;
ALTER TABLE employee RENAME TO staff;
```

Thu nhỏ kiểu mà dữ liệu hiện có không vừa thì H2 từ chối. Kết quả thật khi đổi sang `VARCHAR(3)` trong khi đã có tên `Bình` dài 4 ký tự:

```text
> ALTER TABLE employee ALTER COLUMN full_name SET DATA TYPE VARCHAR(3)
ERROR 22001: Value too long for column "FULL_NAME CHARACTER VARYING(3)": "U&'B\\00ecnh' (4)"
```

H2 in chuỗi có dấu dạng mã Unicode: `\00ec` là chữ `ì`. Số `(4)` là độ dài giá trị.

Cú pháp `ALTER TABLE` khác nhau nhiều giữa các hệ. Ví dụ MySQL dùng `MODIFY COLUMN` để đổi kiểu. Trên bảng lớn của hệ thật, đổi kiểu cột hoặc thêm cột có thể khóa bảng lâu. Phần 13 bàn cách thay đổi lược đồ an toàn.

---

## 1.5 Xem cấu trúc bảng

Mọi hệ quản trị lưu mô tả của chính nó trong các bảng hệ thống. `INFORMATION_SCHEMA` là chuẩn SQL, có trên H2, PostgreSQL, MySQL:

```sql
SELECT COLUMN_NAME, DATA_TYPE, CHARACTER_MAXIMUM_LENGTH, IS_NULLABLE, COLUMN_DEFAULT
FROM INFORMATION_SCHEMA.COLUMNS
WHERE TABLE_NAME = 'EMPLOYEE'
ORDER BY ORDINAL_POSITION;
```

Kết quả thật sau các lệnh `ALTER` ở trên:

```text
COLUMN_NAME | DATA_TYPE         | CHARACTER_MAXIMUM_LENGTH | IS_NULLABLE | COLUMN_DEFAULT
------------+-------------------+--------------------------+-------------+---------------
ID          | INTEGER           | NULL                     | NO          | NULL
FULL_NAME   | CHARACTER VARYING | 100                      | NO          | NULL
DEPT        | CHARACTER VARYING | 20                       | NO          | 'IT'
(3 rows)
```

Hai điều đáng chú ý: tên bảng trong điều kiện phải viết **chữ hoa** vì H2 lưu tên đã đổi sang chữ hoa; H2 hiển thị `INT` dưới tên chuẩn `INTEGER` và `VARCHAR` dưới tên `CHARACTER VARYING`.

| Bảng | Chứa |
|---|---|
| `INFORMATION_SCHEMA.TABLES` | Danh sách bảng |
| `INFORMATION_SCHEMA.COLUMNS` | Cột, kiểu, cho phép rỗng, mặc định |
| `INFORMATION_SCHEMA.TABLE_CONSTRAINTS` | Khóa chính, khóa ngoại, `UNIQUE`, `CHECK` |
| `INFORMATION_SCHEMA.INDEXES` | Chỉ mục, riêng của H2 |

---

## 1.6 Sao chép bảng

```sql
CREATE TABLE staff_backup AS SELECT * FROM staff;
```

Bảng mới có đủ cột và dữ liệu. Nhưng **ràng buộc không được sao chép**. Kết quả thật khi đếm khóa chính của bảng sao:

```text
> SELECT COUNT(*) AS pk FROM INFORMATION_SCHEMA.TABLE_CONSTRAINTS WHERE TABLE_NAME = 'STAFF_BACKUP' AND CONSTRAINT_TYPE = 'PRIMARY KEY'
PK
--
0
(1 row)
```

Dùng `CREATE TABLE ... AS SELECT` cho bản sao tạm trước khi sửa dữ liệu hàng loạt, hoặc để lưu kết quả một báo cáo. Đừng dùng nó để tạo bảng chính thức.

---

## 1.7 DROP TABLE

```text
> DROP TABLE staff_backup
ok
> DROP TABLE staff_backup
ERROR 42S02: Table "STAFF_BACKUP" not found
> DROP TABLE IF EXISTS staff_backup
ok
```

`DROP TABLE` xóa cả cấu trúc lẫn dữ liệu và thường không có cách lấy lại ngoài bản sao lưu. Bảng đang được khóa ngoại của bảng khác trỏ tới thì không xóa được, phần 02.

| Lệnh | Xóa dữ liệu | Giữ cấu trúc | Ghi chú |
|---|---|---|---|
| `DELETE FROM t` | Có | Có | Từng dòng, lọc được bằng `WHERE` |
| `TRUNCATE TABLE t` | Có | Có | Xóa nhanh toàn bộ, phần 03 |
| `DROP TABLE t` | Có | Không | Mất bảng |

---

## 1.8 Câu hỏi ôn tập

1. `CREATE TABLE IF NOT EXISTS` với định nghĩa khác bảng hiện có thì chuyện gì xảy ra?
2. Vì sao thêm cột `NOT NULL` không có `DEFAULT` vào bảng có dữ liệu bị lỗi? Kể hai cách khắc phục.
3. Đổi `VARCHAR(100)` thành `VARCHAR(3)` thành công khi nào, thất bại khi nào?
4. Truy vấn `INFORMATION_SCHEMA.COLUMNS` để làm gì? Vì sao tên bảng viết chữ hoa?
5. `CREATE TABLE ... AS SELECT` sao chép những gì và bỏ sót gì?
6. So sánh `DELETE`, `TRUNCATE`, `DROP`.
