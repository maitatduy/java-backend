# 4. Thay đổi lược đồ an toàn

## Mục lục

1. [Lược đồ cũng là mã nguồn](#41-lược-đồ-cũng-là-mã-nguồn)
2. [Công cụ migration](#42-công-cụ-migration)
3. [Thêm cột NOT NULL](#43-thêm-cột-not-null)
4. [Thay đổi trên bảng lớn](#44-thay-đổi-trên-bảng-lớn)
5. [Đổi tên làm hỏng phần phụ thuộc](#45-đổi-tên-làm-hỏng-phần-phụ-thuộc)
6. [Mở rộng rồi thu hẹp](#46-mở-rộng-rồi-thu-hẹp)
7. [Danh sách kiểm tra](#47-danh-sách-kiểm-tra)
8. [Câu hỏi ôn tập](#48-câu-hỏi-ôn-tập)

---

## 4.1 Lược đồ cũng là mã nguồn

Ứng dụng thật thay đổi lược đồ liên tục: thêm cột, thêm bảng, đổi kiểu. Sửa tay bằng công cụ quản trị trên từng môi trường dẫn tới máy phát triển, máy kiểm thử, máy thật mỗi nơi một kiểu.

Cách làm đúng: mỗi thay đổi là một file SQL, đánh số theo thứ tự, lưu trong git cùng mã nguồn, chạy tự động khi ứng dụng khởi động hoặc khi triển khai. Mỗi file như vậy gọi là một **migration**.

---

## 4.2 Công cụ migration

Hai công cụ phổ biến trong hệ Java là **Flyway** và **Liquibase**. Spring Boot tự chạy chúng khi có thư viện trong classpath. Với Flyway:

```text
src/main/resources/db/migration/
├── V1__create_customer.sql
├── V2__create_orders.sql
├── V3__add_customer_phone.sql
└── V4__create_index_orders_customer.sql
```

| Quy tắc | Lý do |
|---|---|
| Tên `V<số>__<mô tả>.sql`, hai dấu gạch dưới | Flyway chạy theo thứ tự số |
| Đã chạy ở môi trường thật thì **không sửa** file | Flyway lưu mã kiểm tra của file, sửa file thì báo lỗi không khớp |
| Sai thì thêm migration mới để sửa | Lịch sử thay đổi luôn đúng |
| Mỗi migration nhỏ, một mục đích | Dễ xem lại, dễ xác định lỗi |

Flyway ghi lại migration đã chạy trong bảng `flyway_schema_history`. Khi khởi động, nó chạy các file chưa có trong bảng đó.

Một số hệ như PostgreSQL cho phép `ALTER TABLE` nằm trong giao dịch và hủy được. MySQL thì tự `COMMIT` trước mỗi lệnh thay đổi cấu trúc, nên migration lỗi giữa chừng để lại lược đồ dở dang. Đây là thêm lý do để giữ mỗi migration nhỏ.

---

## 4.3 Thêm cột NOT NULL

Thêm cột bắt buộc vào bảng đã có dữ liệu. Kết quả thật trên bảng `customer` có năm dòng:

```text
> ALTER TABLE customer ADD COLUMN phone VARCHAR(15) NOT NULL
ERROR 23502: NULL not allowed for column "PHONE"
```

Các dòng cũ không có giá trị cho cột mới. Hai cách.

**Có giá trị mặc định hợp lý**: thêm cột với `DEFAULT`. Kết quả thật:

```text
> ALTER TABLE customer ADD COLUMN tier VARCHAR(10) DEFAULT 'BASIC' NOT NULL
ok
> SELECT id, name, tier FROM customer ORDER BY id FETCH FIRST 2 ROWS ONLY
ID | NAME | TIER
---+------+------
1  | An   | BASIC
2  | Bình | BASIC
(2 rows)
```

**Không có giá trị mặc định**: ba bước, thêm cột cho phép `NULL`, điền dữ liệu, rồi mới đặt `NOT NULL`. Kết quả thật:

```text
> ALTER TABLE customer ADD COLUMN phone VARCHAR(15)
ok
> UPDATE customer SET phone = '0900000000' WHERE phone IS NULL
rows affected: 5
> ALTER TABLE customer ALTER COLUMN phone SET NOT NULL
ok
```

Ở đây điền một giá trị giả để minh họa. Thực tế, điền từ nguồn thật hoặc giữ cột cho phép `NULL` cho tới khi có dữ liệu.

---

## 4.4 Thay đổi trên bảng lớn

Trên bảng nhỏ, mọi thứ mất vài mili giây. Trên bảng một triệu dòng, thời gian thật:

| Thao tác | Thời gian |
|---|---|
| `ALTER TABLE big ADD COLUMN flag BOOLEAN DEFAULT FALSE NOT NULL` | 8234 ms |
| `ALTER TABLE big ADD COLUMN v2 INT` | 6495 ms |
| `UPDATE big SET v2 = v * 2`, một triệu dòng một lần | 13716 ms |
| `UPDATE` một lô 100 nghìn dòng | 2215 ms |

Trên H2, thêm cột mất vài giây vì bảng được chép lại. Trong thời gian đó bảng bị khóa. Hành vi khác nhau giữa các hệ: theo tài liệu, PostgreSQL từ bản 11 thêm cột có giá trị mặc định là hằng số mà không ghi lại bảng, MySQL 8 có `ALGORITHM=INSTANT` cho một số thay đổi. Phải kiểm tra trên đúng hệ và đúng phiên bản đang dùng.

Với `UPDATE` điền dữ liệu, chạy **theo lô** như phần 03: mỗi lô một giao dịch ngắn, giữ khóa ngắn, có thể dừng và chạy tiếp. Một câu `UPDATE` một triệu dòng giữ khóa mọi dòng gần 14 giây, mọi phiên khác muốn sửa các dòng đó phải chờ như phần 10.

Tạo chỉ mục trên bảng lớn cũng vậy: phần 09 đo được 7 tới 22 giây trên một triệu dòng. PostgreSQL có `CREATE INDEX CONCURRENTLY` để không khóa ghi.

---

## 4.5 Đổi tên làm hỏng phần phụ thuộc

Đổi tên cột có view phụ thuộc. Kết quả thật:

```text
> CREATE VIEW v_cust AS SELECT id, name, city FROM customer
ok
> ALTER TABLE customer ALTER COLUMN name RENAME TO full_name
ok
> SELECT * FROM v_cust FETCH FIRST 1 ROW ONLY
ERROR 42S22: Column "NAME" not found
```

Lệnh đổi tên thành công, view hỏng mà không có cảnh báo, lỗi chỉ hiện khi có người dùng view. Mã Java, câu truy vấn trong báo cáo, ứng dụng khác dùng chung cơ sở dữ liệu cũng hỏng theo cách tương tự.

Còn một vấn đề lớn hơn: khi triển khai, thường có lúc **phiên bản cũ và mới của ứng dụng chạy cùng lúc**, ví dụ khi triển khai cuốn chiếu nhiều máy chủ. Đổi tên cột thì phiên bản cũ đang chạy hỏng ngay.

---

## 4.6 Mở rộng rồi thu hẹp

Mẫu **mở rộng rồi thu hẹp**, expand and contract, đổi lược đồ mà không lúc nào phiên bản đang chạy bị hỏng. Ví dụ đổi `name` thành `full_name`:

| Bước | Lược đồ | Ứng dụng |
|---|---|---|
| 1. Mở rộng | Thêm cột `full_name` cho phép `NULL` | Phiên bản cũ vẫn dùng `name` |
| 2. Ghi cả hai | | Phiên bản mới ghi cả `name` và `full_name`, đọc `name` |
| 3. Điền dữ liệu | `UPDATE ... SET full_name = name` theo lô | |
| 4. Đọc cột mới | | Phiên bản mới hơn đọc `full_name`, vẫn ghi cả hai |
| 5. Thôi ghi cột cũ | | Chỉ ghi `full_name` |
| 6. Thu hẹp | Xóa cột `name`, đặt `NOT NULL` cho `full_name` | |

Mỗi bước là một lần triển khai riêng. Chậm hơn một lệnh `RENAME`, nhưng không lúc nào hệ thống ngừng hoạt động. Cùng mẫu này áp dụng cho đổi kiểu cột, tách bảng, gộp bảng.

Thao tác **an toàn** để làm ngay: thêm bảng, thêm cột cho phép `NULL`, thêm chỉ mục không khóa. Thao tác **cần mở rộng và thu hẹp**: đổi tên, xóa cột, xóa bảng, đổi kiểu, thêm `NOT NULL`.

---

## 4.7 Danh sách kiểm tra

Trước khi chạy một migration trên môi trường thật:

1. Migration đã chạy thành công trên bản sao dữ liệu thật, với **kích thước** gần giống thật.
2. Biết thời gian chạy và bảng nào bị khóa bao lâu.
3. Phiên bản ứng dụng đang chạy vẫn hoạt động sau migration.
4. Có kế hoạch quay lui: migration ngược, hoặc sao lưu.
5. Đặt thời gian chờ khóa ngắn để lệnh thất bại thay vì làm treo hệ thống, như phần 10.
6. Thay đổi dữ liệu lớn chạy theo lô, tách khỏi thay đổi cấu trúc.
7. Kiểm tra lại view, thủ tục, báo cáo phụ thuộc vào cột bị đổi.

---

## 4.8 Câu hỏi ôn tập

1. Migration là gì? Vì sao không sửa lược đồ bằng tay?
2. Vì sao không được sửa một file Flyway đã chạy trên môi trường thật?
3. Thêm cột `NOT NULL` vào bảng có dữ liệu thế nào khi không có giá trị mặc định?
4. Vì sao điền dữ liệu cho bảng lớn nên chạy theo lô?
5. Đổi tên cột có thể làm hỏng những gì?
6. Trình bày các bước mở rộng rồi thu hẹp để đổi tên một cột.
