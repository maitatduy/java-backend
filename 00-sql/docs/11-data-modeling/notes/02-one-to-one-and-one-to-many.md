# 2. Quan hệ một một và một nhiều

## Mục lục

1. [Một nhiều: khóa ngoại ở bên nhiều](#21-một-nhiều-khóa-ngoại-ở-bên-nhiều)
2. [Bắt buộc hay tùy chọn](#22-bắt-buộc-hay-tùy-chọn)
3. [Xóa bên một](#23-xóa-bên-một)
4. [Tự tham chiếu](#24-tự-tham-chiếu)
5. [Một một: hai cách làm](#25-một-một-hai-cách-làm)
6. [Khi nào tách bảng một một](#26-khi-nào-tách-bảng-một-một)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 Một nhiều: khóa ngoại ở bên nhiều

Quan hệ 1-N luôn được thể hiện bằng **khóa ngoại ở bảng bên nhiều**, trỏ về khóa chính của bảng bên một:

```sql
CREATE TABLE orders (
    id          INT PRIMARY KEY,
    customer_id INT NOT NULL REFERENCES customer (id),
    ...
);
```

Vì sao không đặt ở bên một? Bảng `customer` cần một cột chứa **danh sách** mã đơn, điều mà một ô không làm được nếu tuân thủ chuẩn hóa ở phần 12. Mỗi dòng `orders` chỉ thuộc một khách, nên một cột `customer_id` là đủ.

Mẹo nhớ: khóa ngoại nằm ở bảng mà mỗi dòng "thuộc về" một dòng khác. Đơn thuộc về khách, sản phẩm thuộc về danh mục, bình luận thuộc về bài viết.

Đừng quên chỉ mục cho cột khóa ngoại như phần 09, nhất là trên PostgreSQL.

---

## 2.2 Bắt buộc hay tùy chọn

Tính bắt buộc ở ghi chú 1 trở thành `NOT NULL` hoặc không:

| Quan hệ | Cột | Ý nghĩa |
|---|---|---|
| Đơn hàng phải có khách | `orders.customer_id INT NOT NULL` | Không tạo được đơn mồ côi |
| Sản phẩm có thể chưa có danh mục | `product.category_id INT`, cho phép `NULL` | Cáp HDMI có `category_id` là `NULL` |

Cột khóa ngoại cho phép `NULL` khiến mọi phép nối phải cân nhắc `LEFT JOIN` như phần 06. Nếu nghiệp vụ cho phép, bắt buộc hóa thường làm truy vấn đơn giản hơn. Ví dụ tạo danh mục "Chưa phân loại" thay vì để `NULL`. Đây là đánh đổi, không phải quy tắc.

---

## 2.3 Xóa bên một

Khi xóa một dòng ở bên một, các dòng bên nhiều trỏ tới nó xử lý thế nào? Phần 02 đã giới thiệu các tùy chọn `ON DELETE`. Chọn theo **nghĩa nghiệp vụ**:

| Quan hệ | Lựa chọn hợp lý | Lý do |
|---|---|---|
| Đơn hàng và dòng đơn | `CASCADE` | Dòng đơn không có nghĩa khi đơn không còn |
| Khách hàng và đơn hàng | Mặc định, chặn xóa | Đơn là dữ liệu kế toán, không được mất. Thường dùng xóa mềm, phần 13 |
| Danh mục và sản phẩm | `SET NULL` | Sản phẩm vẫn bán được khi danh mục bị xóa |
| Người dùng và hồ sơ 1-1 | `CASCADE` | Hồ sơ là một phần của người dùng |

Quy tắc an toàn: mặc định **chặn xóa**, chỉ dùng `CASCADE` khi bảng con thực sự là "một phần" của bảng cha.

---

## 2.4 Tự tham chiếu

Một bảng có khóa ngoại trỏ về **chính nó** biểu diễn quan hệ 1-N giữa các dòng cùng loại: danh mục cha và con, nhân viên và người quản lý, bình luận và trả lời. Kết quả thật:

```text
> CREATE TABLE employee (id INT PRIMARY KEY, name VARCHAR(50), manager_id INT REFERENCES employee (id))
ok
> INSERT INTO employee VALUES (1, 'Giám đốc', NULL), (2, 'Trưởng phòng', 1), (3, 'Nhân viên', 2)
rows affected: 3
> SELECT e.name, m.name AS manager FROM employee e LEFT JOIN employee m ON m.id = e.manager_id ORDER BY e.id
NAME         | MANAGER
-------------+-------------
Giám đốc     | NULL
Trưởng phòng | Giám đốc
Nhân viên    | Trưởng phòng
(3 rows)
```

Cột `manager_id` phải cho phép `NULL` vì người đứng đầu không có quản lý. Truy vấn một cấp dùng tự nối như phần 06, nhiều cấp dùng CTE đệ quy như phần 07. Phần 13 bàn các cách lưu cây khác.

---

## 2.5 Một một: hai cách làm

Người dùng có tối đa một hồ sơ chi tiết. Có hai cách thể hiện.

**Cách 1: dùng chung khóa chính.** Khóa chính của bảng con đồng thời là khóa ngoại. Kết quả thật:

```text
> CREATE TABLE user_profile (user_id BIGINT PRIMARY KEY REFERENCES app_user (id) ON DELETE CASCADE, full_name VARCHAR(100), bio VARCHAR(500))
ok
> INSERT INTO user_profile VALUES (1, 'Nguyễn An', 'Thích SQL')
rows affected: 1
> INSERT INTO user_profile VALUES (1, 'An khác', NULL)
ERROR 23505: Unique index or primary key violation: "PUBLIC.CONSTRAINT_C PRIMARY KEY ON PUBLIC.USER_PROFILE(USER_ID) ..."
> INSERT INTO user_profile VALUES (9, 'Ma', NULL)
ERROR 23506: Referential integrity constraint violation: "CONSTRAINT_CE: PUBLIC.USER_PROFILE FOREIGN KEY(USER_ID) REFERENCES PUBLIC.APP_USER(ID) (CAST(9 AS BIGINT))"
```

Khóa chính chặn hồ sơ thứ hai cho cùng người dùng. Khóa ngoại chặn hồ sơ cho người dùng không tồn tại. Người dùng 2 chưa có hồ sơ, nối trái cho `NULL`:

```text
> SELECT u.id, u.email, p.full_name FROM app_user u LEFT JOIN user_profile p ON p.user_id = u.id ORDER BY u.id
ID | EMAIL            | FULL_NAME
---+------------------+----------
1  | an@example.com   | Nguyễn An
2  | binh@example.com | NULL
(2 rows)
```

**Cách 2: khóa ngoại có `UNIQUE`.** Bảng con có khóa chính riêng, cột khóa ngoại thêm `UNIQUE`. Kết quả thật:

```text
> CREATE TABLE passport (id INT PRIMARY KEY, user_id BIGINT NOT NULL UNIQUE REFERENCES app_user (id), number VARCHAR(20))
ok
> INSERT INTO passport VALUES (1, 2, 'B123')
rows affected: 1
> INSERT INTO passport VALUES (2, 2, 'B999')
ERROR 23505: Unique index or primary key violation: "PUBLIC.CONSTRAINT_772 INDEX PUBLIC.CONSTRAINT_INDEX_77 ON PUBLIC.PASSPORT(USER_ID NULLS FIRST) VALUES ( /* 1 */ CAST(2 AS BIGINT) )"
```

**Thiếu `UNIQUE` thì quan hệ thành 1-N** mà không ai để ý. Kết quả thật với bảng không có `UNIQUE`:

```text
> INSERT INTO passport_nouniq VALUES (1, 2), (2, 2)
rows affected: 2
> SELECT COUNT(*) FROM passport_nouniq WHERE user_id = 2
COUNT(*)
--------
2
(1 row)
```

| | Dùng chung khóa chính | Khóa ngoại `UNIQUE` |
|---|---|---|
| Cột | Một cột vừa là khóa chính vừa là khóa ngoại | Khóa chính riêng và cột khóa ngoại |
| Ý nghĩa | Bảng con là phần mở rộng của bảng cha | Bảng con là thực thể riêng, có danh tính riêng |
| JPA | `@OneToOne` với `@MapsId` | `@OneToOne` với `@JoinColumn(unique = true)` |

---

## 2.6 Khi nào tách bảng một một

Quan hệ 1-1 bắt buộc hai chiều thường nên **gộp** thành một bảng. Tách ra có lý do khi:

| Lý do | Ví dụ |
|---|---|
| Phần lớn dòng không có dữ liệu phần mở rộng | Chỉ 5 phần trăm người dùng điền hồ sơ chi tiết |
| Cột lớn ít khi đọc | Ảnh đại diện, tiểu sử dài. Truy vấn danh sách người dùng không phải đọc chúng |
| Quyền truy cập khác nhau | Thông tin lương tách khỏi thông tin nhân viên, chỉ phòng nhân sự được đọc |
| Vòng đời khác nhau | Thông tin thanh toán được tạo sau, xóa trước |

Nếu không có lý do nào, giữ một bảng: ít phép nối hơn, ít chỗ sai hơn.

---

## 2.7 Câu hỏi ôn tập

1. Trong quan hệ 1-N, khóa ngoại đặt ở bảng nào? Vì sao?
2. Khi nào cột khóa ngoại nên `NOT NULL`?
3. Chọn hành vi `ON DELETE` cho: bài viết và bình luận, khách hàng và đơn hàng, danh mục và sản phẩm.
4. Vì sao cột `manager_id` trong quan hệ tự tham chiếu phải cho phép `NULL`?
5. So sánh hai cách thể hiện quan hệ 1-1. Điều gì xảy ra nếu quên `UNIQUE`?
6. Nêu ba lý do để tách một bảng thành hai bảng 1-1.
