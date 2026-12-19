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

Đặt các file script của phần này trong thư mục `normalization`:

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
├── modeling/
└── normalization/
    ├── theory/
    │   ├── anomalies.sql
    │   ├── first-second-nf.sql
    │   ├── third-nf-bcnf.sql
    │   └── denormalization.sql
    └── exercises/
        ├── ex01-find-fd.sql
        ├── ex02-candidate-keys.sql
        ├── ex03-split-address.sql
        ├── ex04-invoice-2nf.sql
        ├── ex05-library-3nf.sql
        ├── ex06-lossless.sql
        ├── ex07-bcnf.sql
        ├── ex08-legacy-import.sql
        ├── ex09-comment-count.sql
        └── ex10-find-bug.sql
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `anomalies.sql` | Ghi chú 1 | `order_flat`, ba bất thường, kiểm tra phụ thuộc hàm bằng `GROUP BY ... HAVING COUNT(DISTINCT ...) > 1` |
| `first-second-nf.sql` | Ghi chú 2 | Danh sách trong ô, nhóm cột lặp lại, bảng con, phụ thuộc một phần |
| `third-nf-bcnf.sql` | Ghi chú 3 | `employee_bad`, tách `order_flat` thành bốn bảng, `EXCEPT` hai chiều, tách sai, dạy kèm |
| `denormalization.sql` | Ghi chú 4 | Cột `total`, đo thời gian, gây lệch, câu kiểm tra độ lệch |

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| Một khách ở hai thành phố | Thông tin khách lặp ở nhiều dòng | Tách bảng `customer`, 3NF |
| Không thêm được sản phẩm chưa bán | Sản phẩm chỉ tồn tại trong dòng đơn | Tách bảng `product` |
| Tìm số điện thoại không ra | Nhiều giá trị trong một ô | Bảng con, 1NF |
| Nối lại sau khi tách ra nhiều dòng hơn | Tách theo cột không phải khóa | Cột nối phải là khóa của một phần |
| `SELECT DISTINCT` khi tách ra nhiều dòng hơn mong đợi | Dữ liệu cũ đã có bất thường | Làm sạch trước khi tách |
| Tổng tiền hiển thị sai | Cột tính sẵn không được cập nhật | Cập nhật cùng giao dịch, kiểm tra độ lệch định kỳ |
| Đổi giá làm sai đơn cũ | Không lưu giá lúc mua | `unit_price` trong dòng đơn |

---

## 5.4 Thử nhanh với dòng lệnh

```text
java -cp h2-2.4.240.jar org.h2.tools.Shell -url jdbc:h2:mem:x -user sa -sql "CREATE TABLE f (k INT, a INT, b INT); INSERT INTO f VALUES (1, 10, 100), (2, 10, 200); SELECT a, COUNT(DISTINCT b) FROM f GROUP BY a HAVING COUNT(DISTINCT b) > 1"
```

Câu trên kiểm tra `a → b` và cho thấy nó bị vi phạm.

---

## 5.5 Bài tập

1. **Tìm phụ thuộc hàm**: cho bảng `enrollment_flat (student_id, student_name, course_id, course_title, teacher, room, grade)`. Viết các phụ thuộc hàm hợp lý và câu SQL kiểm tra từng phụ thuộc trên dữ liệu mẫu tự tạo.

2. **Khóa ứng viên**: bảng `flight (flight_no, date, plane_id, pilot_id, gate)`. Mỗi chuyến bay mỗi ngày có một máy bay, một phi công, một cổng. Một máy bay một thời điểm chỉ bay một chuyến. Tìm các khóa ứng viên.

3. **Địa chỉ**: cột `address` chứa `'12 Lê Lợi, Phường 1, Huế'`. Ứng dụng cần lọc khách theo thành phố. Thiết kế lại và viết câu chuyển dữ liệu cũ.

4. **Hóa đơn 2NF**: bảng `invoice_line (invoice_no, line_no, invoice_date, customer_tax_code, item_code, item_name, qty, price)` khóa `(invoice_no, line_no)`. Chỉ ra phụ thuộc một phần và tách về 2NF.

5. **Thư viện 3NF**: bảng `loan (loan_id, book_isbn, book_title, author_name, author_country, reader_id, reader_name, loan_date)`. Tách về 3NF, vẽ sơ đồ ER.

6. **Không mất thông tin**: với bài 5, chuyển dữ liệu bằng `INSERT ... SELECT DISTINCT`, tạo view nối lại, kiểm tra bằng `EXCEPT` hai chiều.

7. **BCNF**: bảng `booking (room, start_time, end_time, customer)`, mỗi khách chỉ đặt một phòng cố định. Xác định các phụ thuộc, bảng có đạt BCNF không? Tách và nêu quy tắc nào bị mất bảo vệ.

8. **Bảng cũ**: nhận một file CSV xuất từ Excel gồm đơn hàng và khách hàng trộn lẫn, có khách cùng email nhưng tên viết khác nhau. Viết các câu SQL phát hiện mâu thuẫn trước khi tách.

9. **Đếm bình luận**: thêm `post.comment_count`. Viết câu thêm và xóa bình luận giữ cột này đúng, an toàn khi nhiều người cùng bình luận. Viết câu kiểm tra độ lệch.

10. **Tìm bug**: một bạn tách bảng `order_flat` như sau và tuyên bố "đã đạt 3NF". Có năm vấn đề. Tìm và sửa:

```sql
CREATE TABLE customer (
    email VARCHAR(100),
    name  VARCHAR(50),
    city  VARCHAR(50),
    phones VARCHAR(100)
);
CREATE TABLE orders (
    id INT PRIMARY KEY,
    customer_email VARCHAR(100),
    customer_city  VARCHAR(50),
    order_date DATE
);
CREATE TABLE order_item (
    order_id INT,
    product_name VARCHAR(50),
    product_price DECIMAL(12,2),
    quantity INT,
    PRIMARY KEY (order_id, product_name)
);
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Ba loại bất thường, phụ thuộc hàm, kiểm tra phụ thuộc bằng SQL, siêu khóa và khóa ứng viên.
- 1NF, nhóm cột lặp lại, 2NF và phụ thuộc một phần.
- 3NF và phụ thuộc bắc cầu, tách không mất thông tin, BCNF và cái giá của nó.
- Phi chuẩn hóa, ảnh chụp và dư thừa, cách đồng bộ, khi nào nên dùng.
