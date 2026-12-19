# 1. Khóa chính

## Mục lục

1. [Ràng buộc là gì](#11-ràng-buộc-là-gì)
2. [Bảng không có khóa chính](#12-bảng-không-có-khóa-chính)
3. [Khóa chính: duy nhất và không rỗng](#13-khóa-chính-duy-nhất-và-không-rỗng)
4. [Khóa chính nhiều cột](#14-khóa-chính-nhiều-cột)
5. [Đặt tên ràng buộc](#15-đặt-tên-ràng-buộc)
6. [Chọn cột làm khóa chính](#16-chọn-cột-làm-khóa-chính)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Ràng buộc là gì

**Ràng buộc**, constraint, là quy tắc hệ quản trị tự kiểm tra mỗi khi dữ liệu thay đổi. Dữ liệu vi phạm bị từ chối, câu lệnh báo lỗi nhóm `23`.

| Ràng buộc | Đảm bảo |
|---|---|
| `PRIMARY KEY` | Mỗi dòng có định danh duy nhất, không rỗng |
| `NOT NULL` | Cột luôn có giá trị |
| `UNIQUE` | Không có hai dòng trùng giá trị |
| `CHECK` | Giá trị thỏa một điều kiện |
| `FOREIGN KEY` | Giá trị trỏ tới một dòng có thật ở bảng khác |
| `DEFAULT` | Không phải ràng buộc, nhưng khai báo cùng chỗ: giá trị khi không truyền |

Vì sao không kiểm tra trong code Java là đủ? Vì dữ liệu đi vào cơ sở dữ liệu từ nhiều đường: nhiều dịch vụ, script sửa dữ liệu, công cụ quản trị, hai request chạy đồng thời. Ràng buộc là **tuyến phòng thủ cuối cùng**, luôn chạy, không ai vượt qua được.

---

## 1.2 Bảng không có khóa chính

Kết quả thật với bảng không khai báo khóa:

```text
> INSERT INTO p2 VALUES (1, 'a'), (1, 'a')
rows affected: 2
> SELECT * FROM p2
ID | NAME
---+-----
1  | a
1  | a
(2 rows)
> DELETE FROM p2 WHERE id = 1
rows affected: 2
```

Hai dòng giống hệt nhau. Không có cách nào sửa hay xóa **chỉ một** trong hai bằng SQL thông thường. Muốn xóa bản trùng, `DELETE` xóa cả hai.

Bảng không có khóa chính còn gây khó cho framework: Hibernate và Spring Data JPA yêu cầu mỗi entity có định danh. Quy tắc: **mọi bảng đều có khóa chính**.

---

## 1.3 Khóa chính: duy nhất và không rỗng

`PRIMARY KEY` bao gồm `UNIQUE` và `NOT NULL`. Kết quả thật:

```text
> INSERT INTO p1 VALUES (NULL, 'x')
ERROR 23502: NULL not allowed for column "ID"
```

Mỗi bảng có **tối đa một** khóa chính:

```text
> CREATE TABLE p3 (a INT PRIMARY KEY, b INT PRIMARY KEY)
ERROR 90017: Attempt to define a second primary key
```

Muốn thêm cột duy nhất khác, ví dụ email, dùng `UNIQUE`. Cột đó gọi là **khóa ứng viên**, candidate key: cũng xác định duy nhất một dòng nhưng không được chọn làm khóa chính.

Hệ quản trị tự tạo **chỉ mục** cho khóa chính, nên tìm theo khóa chính rất nhanh. Phần 09 học về chỉ mục.

---

## 1.4 Khóa chính nhiều cột

Một sinh viên đăng ký nhiều môn, một môn có nhiều sinh viên. Cặp `student_id, course_id` xác định một lần đăng ký:

```sql
CREATE TABLE enrollment (
  student_id  INT,
  course_id   INT,
  enrolled_on DATE NOT NULL,
  CONSTRAINT pk_enrollment PRIMARY KEY (student_id, course_id)
);
```

Kết quả thật:

```text
> INSERT INTO enrollment VALUES (1, 10, DATE '2024-09-01'), (1, 11, DATE '2024-09-01'), (2, 10, DATE '2024-09-02')
rows affected: 3
> INSERT INTO enrollment VALUES (1, 10, DATE '2024-09-05')
ERROR 23505: Unique index or primary key violation: "PUBLIC.PK_ENROLLMENT INDEX PUBLIC.PRIMARY_KEY_2 ON PUBLIC.ENROLLMENT(STUDENT_ID, COURSE_ID) VALUES ( /* key:1 */ 1, 10)"
```

Từng cột riêng lẻ được trùng: sinh viên 1 xuất hiện hai lần, môn 10 xuất hiện hai lần. Chỉ **cặp** giá trị phải duy nhất.

Khóa chính nhiều cột phải khai báo ở **mức bảng**, sau danh sách cột, vì nó liên quan nhiều cột. Bảng `order_item` của bộ dữ liệu mẫu dùng khóa chính `order_id, product_id`.

---

## 1.5 Đặt tên ràng buộc

Không đặt tên thì H2 tự sinh tên như `CONSTRAINT_8`. Đặt tên bằng từ khóa `CONSTRAINT`:

```sql
CONSTRAINT pk_enrollment PRIMARY KEY (student_id, course_id)
```

Kết quả thật khi xem danh sách ràng buộc:

```text
CONSTRAINT_NAME | CONSTRAINT_TYPE
----------------+----------------
PK_ENROLLMENT   | PRIMARY KEY
(1 row)
```

Lợi ích của tên tự đặt:

1. Thông báo lỗi nói rõ ràng buộc nào bị vi phạm.
2. Code Java có thể nhận ra lỗi theo tên ràng buộc để báo lỗi thân thiện: `uq_customer_email` thì báo "email đã được dùng".
3. Xóa hay sửa ràng buộc về sau bằng `ALTER TABLE ... DROP CONSTRAINT tên` mà không phải tra tên tự sinh, vốn có thể khác nhau giữa các môi trường.

| Loại | Quy ước tên gợi ý |
|---|---|
| Khóa chính | `pk_<bảng>` |
| Khóa ngoại | `fk_<bảng>_<bảng được trỏ>` |
| Duy nhất | `uq_<bảng>_<cột>` |
| Kiểm tra | `ck_<bảng>_<ý nghĩa>` |

---

## 1.6 Chọn cột làm khóa chính

| Loại khóa | Ví dụ | Ưu | Nhược |
|---|---|---|---|
| Khóa tự nhiên | Email, số căn cước, mã sản phẩm của nhà sản xuất | Có nghĩa nghiệp vụ | Có thể đổi, có thể trùng ngoài dự kiến, thường dài |
| Khóa thay thế | `id` tự tăng, UUID | Không bao giờ đổi, ngắn, đơn giản | Không có nghĩa nghiệp vụ |

Lựa chọn phổ biến trong backend: khóa chính là khóa thay thế, còn khóa tự nhiên khai báo `UNIQUE`. Ví dụ bảng `customer` có `id` làm khóa chính và `email` là `UNIQUE`: khách đổi email thì không phải sửa mọi đơn hàng đang trỏ tới khách đó. Phần 11 bàn sâu hơn.

---

## 1.7 Câu hỏi ôn tập

1. Vì sao cần ràng buộc trong cơ sở dữ liệu khi code Java đã kiểm tra?
2. Bảng không có khóa chính gặp vấn đề gì khi có hai dòng giống hệt?
3. `PRIMARY KEY` bao gồm những ràng buộc nào? Mỗi bảng có mấy khóa chính?
4. Khóa chính `(student_id, course_id)` cho phép và cấm điều gì?
5. Kể ba lợi ích của việc tự đặt tên ràng buộc.
6. So sánh khóa tự nhiên và khóa thay thế. Cách kết hợp phổ biến là gì?
