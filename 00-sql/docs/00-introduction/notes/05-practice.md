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

Module SQL không có code Java. Đặt các file script của phần này trong thư mục `introduction`:

```text
src/main/resources/sql/
├── shop.sql
└── introduction/
    ├── theory/
    │   ├── first-queries.sql
    │   ├── identifiers.sql
    │   └── errors.sql
    └── exercises/
        ├── ex01-library.sql
        ├── ex02-crud.sql
        ├── ex03-identifiers.sql
        ├── ex04-reserved-words.sql
        ├── ex05-error-codes.sql
        ├── ex06-file-database.sql
        ├── ex07-explore-shop.sql
        ├── ex08-grant.sql
        ├── ex09-compat-mode.sql
        └── ex10-find-bug.sql
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `shop.sql` | Ghi chú 4 | Bộ dữ liệu mẫu dùng chung cho cả module |
| `first-queries.sql` | Ghi chú 4 | Vòng đời bảng `book`: tạo, thêm, đọc, sửa, xóa, xóa bảng |
| `identifiers.sql` | Ghi chú 2 | Tên không nháy bị đổi chữ hoa, tên trong nháy kép, chuỗi có dấu nháy đơn |
| `errors.sql` | Ghi chú 2, 4 | Mỗi câu gây một lỗi: cú pháp, thiếu bảng, thiếu cột, trùng khóa, thiếu giá trị |

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `Syntax error ... expected "identifier"` khi tạo bảng | Dùng từ khóa dành riêng làm tên: `order`, `user`, `year` | Đổi tên: `orders`, `app_user`, `pub_year` |
| `Table "X" not found` dù vừa tạo | Cơ sở dữ liệu trong bộ nhớ đã mất, hoặc tạo bảng với tên trong nháy kép | Dùng `DB_CLOSE_DELAY=-1` hoặc file, đặt tên không nháy |
| `WHERE city = 'hà nội'` không ra dòng nào | So sánh chuỗi phân biệt hoa thường | So sánh đúng giá trị, hoặc `LOWER` cả hai vế |
| Chữ tiếng Việt hiển thị sai | Bảng mã của cửa sổ dòng lệnh, hoặc file không lưu UTF-8 | Lưu file UTF-8, nạp bằng `RUNSCRIPT` |
| Dữ liệu sai cột sau khi thêm cột mới | `INSERT` không ghi danh sách cột | Luôn ghi danh sách cột |
| Cả bảng bị sửa | `UPDATE` thiếu `WHERE` | Viết `WHERE` trước, chạy `SELECT` với cùng `WHERE` để kiểm tra |
| Chuỗi bị cắt ở dấu nháy | Viết `'It's'` | Nhân đôi: `'It''s'` |

---

## 5.4 Thử nhanh với dòng lệnh

```text
java -cp h2-2.4.240.jar org.h2.tools.Shell -url jdbc:h2:mem:x -user sa -sql "SELECT H2VERSION()"
java -cp h2-2.4.240.jar org.h2.tools.Shell -url jdbc:h2:./data/shop -user sa -sql "RUNSCRIPT FROM 'shop.sql'"
java -cp h2-2.4.240.jar org.h2.tools.Shell -url jdbc:h2:./data/shop -user sa
java -cp h2-2.4.240.jar org.h2.tools.Server -web -webPort 8082
```

---

## 5.5 Bài tập

1. **Thư viện**: tạo bảng `member` gồm mã, họ tên bắt buộc, email, ngày tham gia. Thêm năm thành viên bằng một câu `INSERT` nhiều dòng.

2. **CRUD đầy đủ**: trên bảng `member`, đổi email của một người, xóa một người, đếm số còn lại. Trước mỗi `UPDATE` và `DELETE`, chạy `SELECT` với cùng `WHERE` để xem dòng nào sẽ bị tác động.

3. **Tên định danh**: tạo bảng `"Member"` và `member`. Chứng minh đó là hai bảng khác nhau bằng cách truy vấn `INFORMATION_SCHEMA.TABLES`.

4. **Từ khóa dành riêng**: thử tạo bảng hoặc cột tên `order`, `user`, `year`, `value`, `key`, `date`. Ghi lại từ nào bị từ chối trên H2.

5. **Mã lỗi**: viết năm câu gây ra năm SQLState khác nhau. Ghi lại mã và giải thích nhóm lỗi.

6. **Cơ sở dữ liệu file**: nạp `shop.sql` vào `jdbc:h2:./data/shop`, đóng Shell, mở lại và đếm số đơn hàng. Làm lại với URL `mem` và so sánh.

7. **Khám phá dữ liệu mẫu**: liệt kê toàn bộ sản phẩm, toàn bộ khách hàng ở Hà Nội, các đơn hàng có trạng thái `PAID`. Liệt kê các cột của bảng `order_item` qua `INFORMATION_SCHEMA.COLUMNS`.

8. **Phân quyền**: tạo tài khoản `report`, cấp quyền `SELECT` trên `orders`, kiểm tra qua `INFORMATION_SCHEMA.TABLE_PRIVILEGES`, rồi thu hồi.

9. **Chế độ tương thích**: chạy `SELECT TOP 1 name FROM product` ở chế độ mặc định, `MODE=MySQL`, `MODE=PostgreSQL`. Viết lại câu cho chạy được ở cả ba bằng cú pháp chuẩn.

10. **Tìm bug**: script sau có năm vấn đề. Tìm và sửa:

```sql
CREATE TABLE user (
  id    INT,
  name  VARCHAR(50),
  email VARCHAR(100)
);
INSERT INTO user VALUES ('An', 'an@example.com', 1);
INSERT INTO user (id, name, email) VALUES (2, "Bình", 'binh@example.com');
UPDATE user SET email = 'new@example.com';
SELECT * FROM user WHERE name = 'An';
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Cơ sở dữ liệu, hệ quản trị, bảng, dòng, cột, khóa chính, khóa ngoại, vì sao dòng không có thứ tự.
- SQL khai báo, năm nhóm lệnh, chuẩn SQL và phương ngữ, tên định danh và từ khóa dành riêng.
- Chạy H2 bằng Shell, Console, `RUNSCRIPT`; khác nhau giữa URL `mem` và file.
- Vòng đời `CREATE`, `INSERT`, `SELECT`, `UPDATE`, `DELETE`, `DROP`; đọc SQLState nhóm `42` và `23`.
