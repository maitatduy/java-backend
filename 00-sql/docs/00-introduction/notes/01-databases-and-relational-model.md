# 1. Cơ sở dữ liệu và mô hình quan hệ

## Mục lục

1. [Vì sao cần cơ sở dữ liệu](#11-vì-sao-cần-cơ-sở-dữ-liệu)
2. [Cơ sở dữ liệu và hệ quản trị](#12-cơ-sở-dữ-liệu-và-hệ-quản-trị)
3. [Bảng, dòng, cột](#13-bảng-dòng-cột)
4. [Khóa chính và khóa ngoại](#14-khóa-chính-và-khóa-ngoại)
5. [Bộ dữ liệu mẫu của module](#15-bộ-dữ-liệu-mẫu-của-module)
6. [Quan hệ và phi quan hệ](#16-quan-hệ-và-phi-quan-hệ)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Vì sao cần cơ sở dữ liệu

Một cửa hàng nhỏ có thể ghi đơn hàng vào file Excel. Khi cửa hàng lớn dần, file bắt đầu gặp các vấn đề:

| Vấn đề với file | Cơ sở dữ liệu giải quyết bằng |
|---|---|
| Hai nhân viên cùng sửa, người lưu sau ghi đè người trước | Giao dịch và khóa |
| Ai cũng gõ được giá âm, email trùng | Ràng buộc: kiểu dữ liệu, `CHECK`, `UNIQUE` |
| Tên khách hàng lặp ở mọi dòng đơn hàng, sửa một chỗ quên chỗ khác | Tách bảng và liên kết bằng khóa |
| Tìm đơn của một khách trong một triệu dòng phải đọc cả file | Chỉ mục |
| Máy hỏng giữa chừng, file hỏng | Nhật ký ghi và khôi phục |
| Muốn hỏi "khách nào mua nhiều nhất tháng này" | Ngôn ngữ truy vấn SQL |

Toàn bộ module này xoay quanh hai câu hỏi: lưu dữ liệu thế nào cho đúng, và hỏi dữ liệu thế nào cho nhanh.

---

## 1.2 Cơ sở dữ liệu và hệ quản trị

- **Cơ sở dữ liệu**, database: tập dữ liệu có tổ chức, ví dụ toàn bộ dữ liệu của cửa hàng.
- **Hệ quản trị cơ sở dữ liệu**, DBMS: phần mềm lưu trữ, bảo vệ và trả lời truy vấn trên cơ sở dữ liệu. Ví dụ: PostgreSQL, MySQL, Oracle, SQL Server, H2.

Ứng dụng không đọc file dữ liệu trực tiếp. Ứng dụng gửi câu SQL tới hệ quản trị, hệ quản trị tự quyết định đọc file nào, dùng chỉ mục nào:

```text
┌──────────────┐   câu SQL    ┌──────────────────────┐
│  Ứng dụng    │ ───────────► │  Hệ quản trị CSDL     │
│  Java, CLI   │ ◄─────────── │  bộ phân tích, tối ưu │
└──────────────┘   kết quả    │  lưu trữ, khóa, log   │
                              └──────────┬───────────┘
                                         │
                                   file dữ liệu
```

Module này dùng **H2**, một hệ quản trị viết bằng Java, chạy được ngay trong bộ nhớ mà không cần cài đặt. Phần lớn câu SQL trong module là SQL chuẩn, chạy được trên PostgreSQL và MySQL với ít hoặc không cần sửa.

---

## 1.3 Bảng, dòng, cột

Mô hình quan hệ, relational model, tổ chức dữ liệu thành các **bảng**. Mỗi bảng mô tả một loại đối tượng:

```text
Bảng customer
┌────┬──────┬──────────────────┬─────────┬────────────┐
│ id │ name │ email            │ city    │ created_at │  ◄─ cột: thuộc tính
├────┼──────┼──────────────────┼─────────┼────────────┤
│ 1  │ An   │ an@example.com   │ Hà Nội  │ 2024-01-15 │  ◄─ dòng: một khách hàng
│ 2  │ Bình │ binh@example.com │ Đà Nẵng │ 2024-02-20 │
└────┴──────┴──────────────────┴─────────┴────────────┘
```

| Thuật ngữ thường dùng | Thuật ngữ lý thuyết | Nghĩa |
|---|---|---|
| Bảng, table | Quan hệ, relation | Tập các dòng cùng cấu trúc |
| Dòng, row, record | Bộ, tuple | Một đối tượng cụ thể |
| Cột, column, field | Thuộc tính, attribute | Một đặc điểm, có kiểu dữ liệu |
| Lược đồ, schema | Lược đồ quan hệ | Tên bảng, tên cột, kiểu, ràng buộc |

Ba tính chất quan trọng của bảng quan hệ:

1. Mỗi cột có **một kiểu dữ liệu** cố định: cột `created_at` chỉ chứa ngày.
2. Mỗi ô chứa **một giá trị** đơn, không chứa danh sách.
3. Các dòng **không có thứ tự** tự nhiên. Muốn có thứ tự phải viết `ORDER BY`, phần 04.

---

## 1.4 Khóa chính và khóa ngoại

**Khóa chính**, primary key, là cột hoặc nhóm cột xác định duy nhất một dòng. Trong bảng `customer`, cột `id` là khóa chính: không có hai khách hàng cùng `id`, và `id` không được rỗng.

**Khóa ngoại**, foreign key, là cột trỏ tới khóa chính của bảng khác. Bảng `orders` có cột `customer_id` trỏ tới `customer.id`:

```text
customer                    orders
┌────┬──────┐               ┌─────┬─────────────┬────────────┐
│ id │ name │               │ id  │ customer_id │ order_date │
├────┼──────┤               ├─────┼─────────────┼────────────┤
│ 1  │ An   │ ◄──────────── │ 101 │ 1           │ 2024-06-01 │
│    │      │ ◄──────────── │ 102 │ 1           │ 2024-06-15 │
│ 2  │ Bình │ ◄──────────── │ 103 │ 2           │ 2024-06-20 │
└────┴──────┘               └─────┴─────────────┴────────────┘
```

Tên của An chỉ lưu **một lần** trong `customer`. Đơn hàng chỉ lưu số `1`. Đổi tên An chỉ cần sửa một dòng. Ý tưởng "mỗi sự thật lưu đúng một chỗ" chính là chuẩn hóa, phần 12.

Hệ quản trị kiểm tra khóa ngoại: không cho tạo đơn hàng của khách không tồn tại. Phần 02 đo các lỗi này.

---

## 1.5 Bộ dữ liệu mẫu của module

Hầu hết ví dụ từ phần 04 trở đi dùng chung một cơ sở dữ liệu cửa hàng nhỏ:

```text
category ◄── product ◄── order_item ──► orders ──► customer
   ▲  │
   └──┘ parent_id: danh mục cha
```

| Bảng | Số dòng | Ý nghĩa | Điểm đặc biệt |
|---|---|---|---|
| `category` | 4 | Danh mục sản phẩm | Có danh mục cha, dùng cho truy vấn đệ quy |
| `customer` | 5 | Khách hàng | Dũng không có thành phố, Hà chưa mua gì |
| `product` | 6 | Sản phẩm | Tai nghe hết hàng, Cáp HDMI không có danh mục |
| `orders` | 6 | Đơn hàng | Bốn trạng thái: `NEW`, `PAID`, `SHIPPED`, `CANCELLED` |
| `order_item` | 10 | Dòng chi tiết đơn | Khóa chính hai cột, giá bán có thể khác giá niêm yết |

Các trường hợp đặc biệt được cài sẵn có chủ đích: khách hàng chưa mua gì để thấy khác biệt giữa `INNER JOIN` và `LEFT JOIN`, cột rỗng để thấy cách SQL xử lý `NULL`. Toàn bộ script tạo bộ dữ liệu nằm trong ghi chú 4.

---

## 1.6 Quan hệ và phi quan hệ

| | Cơ sở dữ liệu quan hệ | Cơ sở dữ liệu phi quan hệ, NoSQL |
|---|---|---|
| Ví dụ | PostgreSQL, MySQL, Oracle, H2 | MongoDB, Redis, Cassandra |
| Cấu trúc | Bảng, lược đồ cố định | Tài liệu JSON, cặp khóa giá trị, cột rộng |
| Ngôn ngữ | SQL | API riêng của từng hệ |
| Ràng buộc, giao dịch nhiều bảng | Mạnh, là điểm cốt lõi | Tùy hệ, thường hạn chế hơn |
| Hợp với | Nghiệp vụ có nhiều quan hệ: đơn hàng, tài chính | Dữ liệu linh hoạt, bộ nhớ đệm, lượng ghi rất lớn |

Với backend nghiệp vụ, cơ sở dữ liệu quan hệ là lựa chọn mặc định. Các module sau của lộ trình như JDBC, Hibernate, Spring Data JPA đều xây trên SQL.

---

## 1.7 Câu hỏi ôn tập

1. Kể ba vấn đề khi lưu dữ liệu nghiệp vụ bằng file Excel.
2. Phân biệt cơ sở dữ liệu và hệ quản trị cơ sở dữ liệu.
3. Bảng, dòng, cột tương ứng với thuật ngữ lý thuyết nào?
4. Vì sao không được giả định các dòng của bảng có thứ tự?
5. Khóa chính và khóa ngoại khác nhau thế nào?
6. Vì sao đơn hàng lưu `customer_id` mà không lưu tên khách hàng?
7. Khi nào nên cân nhắc cơ sở dữ liệu phi quan hệ?
