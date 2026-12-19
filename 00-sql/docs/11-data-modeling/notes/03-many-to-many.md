# 3. Quan hệ nhiều nhiều

## Mục lục

1. [Bảng trung gian](#31-bảng-trung-gian)
2. [Khóa chính ghép chặn trùng](#32-khóa-chính-ghép-chặn-trùng)
3. [Thuộc tính của quan hệ](#33-thuộc-tính-của-quan-hệ)
4. [Truy vấn qua bảng trung gian](#34-truy-vấn-qua-bảng-trung-gian)
5. [Chỉ mục cho chiều ngược lại](#35-chỉ-mục-cho-chiều-ngược-lại)
6. [Phản mẫu: danh sách trong một cột](#36-phản-mẫu-danh-sách-trong-một-cột)
7. [Khóa ghép hay khóa riêng](#37-khóa-ghép-hay-khóa-riêng)
8. [Câu hỏi ôn tập](#38-câu-hỏi-ôn-tập)

---

## 3.1 Bảng trung gian

Sinh viên đăng ký nhiều khóa học, mỗi khóa học có nhiều sinh viên. Không thể đặt khóa ngoại ở bên nào vì cả hai bên đều "nhiều". Giải pháp: thêm **bảng trung gian**, junction table, tách N-N thành hai quan hệ 1-N.

```text
┌─────────┐        ┌────────────┐        ┌─────────┐
│ student │┼┼────o<│ enrollment │>o────┼┼│ course  │
│ id      │        │ student_id │        │ id      │
│ name    │        │ course_id  │        │ title   │
└─────────┘        │ enrolled_at│        └─────────┘
                   │ grade      │
                   └────────────┘
```

```sql
CREATE TABLE enrollment (
    student_id  INT NOT NULL REFERENCES student (id),
    course_id   INT NOT NULL REFERENCES course (id),
    enrolled_at DATE NOT NULL,
    grade       DECIMAL(3,1),
    PRIMARY KEY (student_id, course_id)
);
```

Bảng `order_item` của cửa hàng chính là bảng trung gian giữa `orders` và `product`.

Tên bảng trung gian: nếu quan hệ có tên tự nhiên thì dùng tên đó, như `enrollment`, `order_item`, `membership`. Nếu không, ghép tên hai bảng như `student_course`.

---

## 3.2 Khóa chính ghép chặn trùng

Khóa chính `(student_id, course_id)` đảm bảo một sinh viên không đăng ký một khóa hai lần. Kết quả thật:

```text
> INSERT INTO enrollment VALUES (1, 10, DATE '2024-09-01', 8.5), (1, 20, DATE '2024-09-01', 7.0), (2, 10, DATE '2024-09-02', NULL), (3, 30, DATE '2024-09-03', 9.0)
rows affected: 4
> INSERT INTO enrollment VALUES (1, 10, DATE '2024-10-01', NULL)
ERROR 23505: Unique index or primary key violation: "PUBLIC.CONSTRAINT_23D INDEX PUBLIC.PRIMARY_KEY_2 ON PUBLIC.ENROLLMENT(STUDENT_ID, COURSE_ID) VALUES ( /* key:1 */ 1, 10)"
```

Nếu nghiệp vụ **cho phép** lặp lại, ví dụ học lại một khóa, thì cặp hai cột không còn là khóa. Khi đó thêm cột vào khóa, như `(student_id, course_id, semester)`, hoặc dùng khóa riêng ở mục 3.7.

---

## 3.3 Thuộc tính của quan hệ

Một số thông tin không thuộc về sinh viên, cũng không thuộc về khóa học, mà thuộc về **việc sinh viên đó học khóa đó**: ngày đăng ký, điểm. Chúng nằm ở bảng trung gian.

Tương tự, `order_item.unit_price` là giá **lúc mua**, thuộc về quan hệ giữa đơn và sản phẩm. Nó khác `product.price` là giá hiện tại. Nếu chỉ lưu `product.price`, khi tăng giá, mọi đơn cũ sẽ bị tính lại sai. Đây là ví dụ quan trọng: lưu giá trị lúc xảy ra sự kiện, không tham chiếu giá trị có thể thay đổi.

Khi bảng trung gian có nhiều thuộc tính, nó trở thành một thực thể thật sự. Trong JPA, khi đó nên dùng một entity riêng thay vì `@ManyToMany`.

---

## 3.4 Truy vấn qua bảng trung gian

Nối ba bảng để lấy tên. Kết quả thật:

```text
> SELECT s.name, c.title, e.grade FROM enrollment e JOIN student s ON s.id = e.student_id JOIN course c ON c.id = e.course_id ORDER BY s.name, c.title
NAME | TITLE  | GRADE
-----+--------+------
An   | Java   | 7.0
An   | SQL    | 8.5
Bình | SQL    | NULL
Chi  | Spring | 9.0
(4 rows)
```

Đếm sinh viên mỗi khóa, dùng `LEFT JOIN` để khóa chưa ai học vẫn hiện. Kết quả thật:

```text
> SELECT c.title, COUNT(e.student_id) AS students FROM course c LEFT JOIN enrollment e ON e.course_id = c.id GROUP BY c.title ORDER BY c.title
TITLE  | STUDENTS
-------+---------
Java   | 1
SQL    | 2
Spring | 1
(3 rows)
```

---

## 3.5 Chỉ mục cho chiều ngược lại

Khóa chính `(student_id, course_id)` có chỉ mục ghép. Theo quy tắc cột bên trái ở phần 09, nó phục vụ "các khóa của sinh viên X" nhưng **không** phục vụ "các sinh viên của khóa Y". Chiều ngược lại cần chỉ mục riêng trên `course_id`.

H2 tự tạo chỉ mục cho mỗi khóa ngoại nên đã có sẵn. Kết quả thật:

```text
> SELECT INDEX_NAME, COLUMN_NAME, ORDINAL_POSITION FROM INFORMATION_SCHEMA.INDEX_COLUMNS WHERE TABLE_NAME = 'ENROLLMENT' ORDER BY INDEX_NAME, ORDINAL_POSITION
INDEX_NAME          | COLUMN_NAME | ORDINAL_POSITION
--------------------+-------------+-----------------
CONSTRAINT_INDEX_2  | STUDENT_ID  | 1
CONSTRAINT_INDEX_23 | COURSE_ID   | 1
PRIMARY_KEY_2       | STUDENT_ID  | 1
PRIMARY_KEY_2       | COURSE_ID   | 2
(4 rows)
> EXPLAIN SELECT * FROM enrollment WHERE course_id = 10
    /* PUBLIC.CONSTRAINT_INDEX_23: COURSE_ID = 10 */
```

H2 tạo cả chỉ mục `CONSTRAINT_INDEX_2` trên `student_id`, thừa vì khóa chính đã có `student_id` ở cột đầu. Trên PostgreSQL, bạn phải tự tạo chỉ mục cho `course_id`. Một số người tạo thêm chỉ mục ghép `(course_id, student_id)` để truy vấn chiều ngược lại chỉ cần đọc chỉ mục.

---

## 3.6 Phản mẫu: danh sách trong một cột

Cách "tiết kiệm" thay bảng trung gian: lưu danh sách mã khóa học vào một cột chuỗi. Kết quả thật:

```text
> INSERT INTO student_bad VALUES (1, 'An', '10,20'), (2, 'Bình', '10'), (3, 'Chi', '30,100')
rows affected: 3
> SELECT name FROM student_bad WHERE course_ids LIKE '%10%'
NAME
----
An
Bình
Chi
(3 rows)
```

Tìm sinh viên học khóa 10, kết quả có cả Chi, người học khóa 30 và 100, vì chuỗi `'30,100'` chứa `10`. Ngoài ra:

- Không có khóa ngoại: lưu được mã khóa học không tồn tại.
- Không có chỉ mục: `LIKE '%...%'` quét cả bảng như phần 09.
- Thêm, bớt một khóa phải cắt nối chuỗi.
- Không lưu được điểm, ngày đăng ký cho từng khóa.

Đây là vi phạm dạng chuẩn 1, phần 12. Cột kiểu mảng hay JSON của PostgreSQL có ích trong vài trường hợp, nhưng với quan hệ giữa các thực thể, bảng trung gian gần như luôn đúng.

---

## 3.7 Khóa ghép hay khóa riêng

Bảng trung gian có thể dùng khóa chính ghép như trên, hoặc khóa riêng `id` kèm ràng buộc `UNIQUE` trên cặp cột:

```sql
CREATE TABLE enrollment (
    id         BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    student_id INT NOT NULL REFERENCES student (id),
    course_id  INT NOT NULL REFERENCES course (id),
    ...
    UNIQUE (student_id, course_id)
);
```

| | Khóa ghép | Khóa riêng kèm `UNIQUE` |
|---|---|---|
| Số chỉ mục | Một | Hai |
| Bảng khác tham chiếu tới | Cần hai cột khóa ngoại | Một cột `enrollment_id` |
| JPA | Cần `@EmbeddedId` hoặc `@IdClass` | Entity bình thường |
| Hợp với | Bảng trung gian thuần, ít thuộc tính | Bảng trung gian là thực thể, có bảng khác trỏ tới |

**Đừng** dùng khóa riêng mà quên `UNIQUE`: khi đó trùng lặp lọt vào mà không ai biết.

---

## 3.8 Câu hỏi ôn tập

1. Vì sao quan hệ N-N cần bảng trung gian?
2. Khóa chính ghép của bảng trung gian chặn điều gì? Khi nào cặp hai cột không đủ làm khóa?
3. Vì sao `order_item` lưu `unit_price` thay vì dùng `product.price`?
4. Chỉ mục của khóa chính `(student_id, course_id)` có phục vụ truy vấn theo `course_id` không?
5. Nêu bốn vấn đề khi lưu danh sách mã trong một cột chuỗi.
6. So sánh khóa ghép và khóa riêng cho bảng trung gian.
