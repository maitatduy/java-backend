# 5. Thực hành

## Mục lục

1. [Cấu trúc thư mục gợi ý](#51-cấu-trúc-thư-mục-gợi-ý)
2. [Nội dung từng file](#52-nội-dung-từng-file)
3. [Lỗi thường gặp](#53-lỗi-thường-gặp)
4. [Thử nhanh với dòng lệnh](#54-thử-nhanh-với-dòng-lệnh)
5. [Bài tập](#55-bài-tập)
6. [Tự kiểm tra](#56-tự-kiểm-tra)

---

## 5.1 Cấu trúc thư mục gợi ý

Đặt các file script của phần này trong thư mục `modeling`. Mỗi bài thiết kế nên kèm một file sơ đồ dạng văn bản hoặc ảnh:

```text
src/main/resources/sql/
├── shop.sql
├── introduction/
├── datatypes/
├── constraints/
├── dml/
├── querying/
├── aggregation/
├── joins/
├── subqueries/
├── window/
├── indexes/
├── transactions/
└── modeling/
    ├── theory/
    │   ├── shop-er.txt
    │   ├── one-to-many.sql
    │   ├── one-to-one.sql
    │   ├── many-to-many.sql
    │   └── keys.sql
    └── exercises/
        ├── ex01-library.sql
        ├── ex02-blog.sql
        ├── ex03-optional-fk.sql
        ├── ex04-org-chart.sql
        ├── ex05-user-settings.sql
        ├── ex06-tags.sql
        ├── ex07-repeat-course.sql
        ├── ex08-uuid-api.sql
        ├── ex09-naming.sql
        └── ex10-find-bug.sql
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `shop-er.txt` | Ghi chú 1 | Sơ đồ ER của bộ dữ liệu mẫu bằng ký hiệu chân chim |
| `one-to-many.sql` | Ghi chú 2 | Khóa ngoại ở bên nhiều, `NOT NULL` hay không, `ON DELETE`, tự tham chiếu |
| `one-to-one.sql` | Ghi chú 2 | Dùng chung khóa chính, khóa ngoại `UNIQUE`, lỗi khi thiếu `UNIQUE` |
| `many-to-many.sql` | Ghi chú 3 | `enrollment`, khóa ghép, truy vấn ba bảng, phản mẫu danh sách trong cột |
| `keys.sql` | Ghi chú 4 | Đổi khóa tự nhiên, `ON UPDATE CASCADE`, UUID, đo tốc độ chèn, từ khóa |

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| Quan hệ 1-1 có hai dòng con | Thiếu `UNIQUE` trên khóa ngoại | Thêm `UNIQUE` hoặc dùng chung khóa chính |
| Một sinh viên đăng ký một khóa hai lần | Bảng trung gian có khóa riêng mà không có `UNIQUE` | Thêm `UNIQUE (student_id, course_id)` |
| Tìm theo mã trong cột chuỗi ra kết quả thừa | Lưu danh sách trong một cột | Tách bảng trung gian |
| Đơn cũ đổi tổng tiền khi tăng giá | Không lưu giá lúc mua | Thêm `unit_price` vào dòng đơn |
| Không đổi được email | Email là khóa chính, đang được tham chiếu | Dùng khóa thay thế, email `UNIQUE` |
| `CREATE TABLE order` lỗi `42001` | Tên là từ khóa | Đổi tên, như `orders` |
| Lỗi khó đọc `CONSTRAINT_25` | Ràng buộc không đặt tên | `CONSTRAINT fk_post_member ...` |

---

## 5.4 Thử nhanh với dòng lệnh

```text
java -cp h2-2.4.240.jar org.h2.tools.Shell -url jdbc:h2:mem:x -user sa -sql "CREATE TABLE u (id INT PRIMARY KEY); CREATE TABLE p (u_id INT PRIMARY KEY REFERENCES u (id)); INSERT INTO u VALUES (1); INSERT INTO p VALUES (1); INSERT INTO p VALUES (1)"
```

---

## 5.5 Bài tập

1. **Thư viện**: thư viện có sách, tác giả, bạn đọc. Một sách có nhiều tác giả, một tác giả viết nhiều sách. Mỗi sách có nhiều bản sao vật lý. Bạn đọc mượn bản sao, có ngày mượn và ngày trả. Vẽ sơ đồ ER và viết `CREATE TABLE`.

2. **Blog**: bài viết có một tác giả, nhiều thẻ, nhiều bình luận. Bình luận có thể trả lời bình luận khác. Thiết kế và viết truy vấn lấy mọi bài có thẻ `sql` kèm số bình luận.

3. **Bắt buộc hay không**: với bài 1 và 2, liệt kê từng cột khóa ngoại, quyết định `NOT NULL` hay không và hành vi `ON DELETE`. Giải thích từng lựa chọn.

4. **Sơ đồ tổ chức**: thiết kế bảng phòng ban có phòng ban cha và trưởng phòng là một nhân viên. Nhân viên thuộc một phòng ban. Chỉ ra vòng tham chiếu giữa hai bảng và cách chèn dữ liệu đầu tiên.

5. **Cài đặt người dùng**: mỗi người dùng có một bộ cài đặt gồm 20 cột. Chọn gộp vào bảng người dùng hay tách 1-1. Viết cả hai thiết kế và nêu lý do chọn.

6. **Thẻ**: so sánh hai thiết kế cho thẻ của sản phẩm: cột `tags VARCHAR` chứa `'sale,new'` và bảng trung gian. Viết truy vấn "sản phẩm có thẻ `new`" cho cả hai và chỉ ra trường hợp thiết kế thứ nhất trả sai.

7. **Học lại**: sửa bảng `enrollment` để một sinh viên được học lại một khóa ở học kỳ khác, nhưng không được đăng ký hai lần trong cùng học kỳ.

8. **UUID cho API**: thêm cột `public_id UUID` cho bảng `orders`, giữ khóa chính `INT`. Viết ràng buộc và chỉ mục cần thiết, viết truy vấn tìm đơn theo `public_id`.

9. **Đặt tên lại**: cho lược đồ sau, đổi tên theo quy ước ở ghi chú 4: `tblKhachHang (ID, TenKH, Email, active, NgayTao)`, `Order (OrderID, KH, date)`.

10. **Tìm bug**: thiết kế sau cho hệ thống đặt phòng khách sạn có năm vấn đề. Tìm và sửa:

```sql
CREATE TABLE room (
    room_number VARCHAR(10) PRIMARY KEY,
    type        VARCHAR(20),
    price       DECIMAL(12,2)
);
CREATE TABLE guest (
    email VARCHAR(100) PRIMARY KEY,
    name  VARCHAR(100)
);
CREATE TABLE booking (
    id          INT PRIMARY KEY,
    guest_email VARCHAR(100),
    room_numbers VARCHAR(100),
    check_in    DATE,
    check_out   DATE
);
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Ba mức thiết kế, thực thể, thuộc tính, quan hệ, bản số và tính bắt buộc, ký hiệu chân chim.
- Đặt khóa ngoại cho 1-N, chọn `NOT NULL` và `ON DELETE`, tự tham chiếu, hai cách làm 1-1.
- Bảng trung gian, khóa ghép, thuộc tính của quan hệ, chỉ mục chiều ngược, phản mẫu danh sách trong cột.
- Khóa tự nhiên và thay thế, `BIGINT` và UUID, từ khóa, snake_case, quy ước đặt tên.
