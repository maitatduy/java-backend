# 3. Khởi tạo schema và dữ liệu

## Mục lục

1. [schema.sql và data.sql](#31-schemasql-và-datasql)
2. [Khi nào script được chạy](#32-khi-nào-script-được-chạy)
3. [Chạy hai lần trên CSDL thật](#33-chạy-hai-lần-trên-csdl-thật)
4. [Khi script có lỗi](#34-khi-script-có-lỗi)
5. [Đổi vị trí script](#35-đổi-vị-trí-script)
6. [Bảng mã của script](#36-bảng-mã-của-script)
7. [Script hay công cụ migration](#37-script-hay-công-cụ-migration)
8. [Câu hỏi ôn tập](#38-câu-hỏi-ôn-tập)

---

## 3.1 schema.sql và data.sql

Đặt hai file trong `src/main/resources`:

```sql
-- schema.sql
CREATE TABLE IF NOT EXISTS customers (
    id         BIGINT AUTO_INCREMENT PRIMARY KEY,
    email      VARCHAR(100) NOT NULL UNIQUE,
    full_name  VARCHAR(100) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
CREATE TABLE IF NOT EXISTS products (
    id      BIGINT AUTO_INCREMENT PRIMARY KEY,
    name    VARCHAR(100) NOT NULL,
    price   DECIMAL(12, 2) NOT NULL CHECK (price >= 0),
    stock   INT NOT NULL DEFAULT 0,
    version INT NOT NULL DEFAULT 0
);
-- orders, order_items tương tự
```

```sql
-- data.sql
INSERT INTO customers (email, full_name) VALUES ('an@example.com', 'Nguyễn Văn An');
INSERT INTO products (name, price, stock) VALUES ('Bàn phím', 450000, 10);
```

Khi khởi động, Spring Boot chạy `schema.sql` trước rồi tới `data.sql`, mỗi câu lệnh cách nhau bằng dấu `;`. Toàn bộ việc này xong **trước** khi bất kỳ bean nào của bạn được dùng, nên một `CommandLineRunner` đọc được dữ liệu mẫu ngay.

Bộ dữ liệu này được dùng xuyên suốt module: 2 khách hàng, 3 sản phẩm, 2 đơn hàng, 3 dòng chi tiết.

---

## 3.2 Khi nào script được chạy

Thuộc tính `spring.sql.init.mode` có ba giá trị:

| Giá trị | Chạy script khi |
|---|---|
| `embedded`, mặc định | CSDL là CSDL nhúng trong bộ nhớ |
| `always` | Luôn chạy |
| `never` | Không bao giờ |

Kết quả thật với từng cấu hình:

| URL | `mode` | Kết quả |
|---|---|---|
| Không đặt, CSDL tự sinh | mặc định | Chạy, có 2 khách hàng |
| `jdbc:h2:mem:named` | mặc định | Chạy, có 2 khách hàng |
| `jdbc:h2:file:./target/h2/initdb` | mặc định | **Không chạy**: `Table "CUSTOMERS" not found (this database is empty)` |
| `jdbc:h2:file:./target/h2/initdb` | `always` | Chạy, có 2 khách hàng |
| Không đặt | `never` | Không chạy: `Table "CUSTOMERS" not found` |

H2 dạng file được coi như một CSDL thật, giống PostgreSQL. Mặc định Spring Boot không động vào CSDL thật, để tránh chạy nhầm script lên dữ liệu sản xuất.

---

## 3.3 Chạy hai lần trên CSDL thật

Cùng CSDL dạng file, `mode=always`, khởi động lần thứ hai. Kết quả thật: ứng dụng **không khởi động được**.

```text
BeanCreationException: Error creating bean with name 'dataSourceScriptDatabaseInitializer' ...
   cause ScriptStatementFailedException: Failed to execute SQL script statement #1 of file [...data.sql]:
         INSERT INTO customers (email, full_name) VALUES ('an@example.com', 'Nguyễn Văn An')
   cause JdbcSQLIntegrityConstraintViolationException: Unique index or primary key violation:
         "... ON PUBLIC.CUSTOMERS(EMAIL NULLS FIRST) VALUES ( /* 1 */ 'an@example.com' )"
```

`schema.sql` qua được nhờ `IF NOT EXISTS`. `data.sql` thì chèn lại cùng email và vướng ràng buộc `UNIQUE`.

Muốn script chạy lại được nhiều lần thì mỗi câu lệnh phải **idempotent**, chạy bao nhiêu lần kết quả cũng như một lần:

- `CREATE TABLE IF NOT EXISTS` cho bảng.
- `MERGE INTO ... KEY (email)` ở H2, `INSERT ... ON CONFLICT DO NOTHING` ở PostgreSQL, `INSERT IGNORE` ở MySQL cho dữ liệu. Cú pháp khác nhau theo từng CSDL, theo tài liệu của từng CSDL.

---

## 3.4 Khi script có lỗi

Một `schema.sql` thử nghiệm có câu thứ hai sai cú pháp:

```sql
CREATE TABLE ok_table (id INT);
CREATE TABLE broken (id INT,;
CREATE TABLE after_broken (id INT);
```

Kết quả thật: ứng dụng dừng ngay khi khởi động, thông báo chỉ rõ câu lệnh số mấy và nội dung câu đó.

```text
Failed to execute SQL script statement #2 of class path resource [bad-schema.sql]: CREATE TABLE broken (id INT,
   cause JdbcSQLSyntaxErrorException: Syntax error in SQL statement "CREATE TABLE broken (id INT,[*]"; expected "identifier"
```

Dừng sớm là hành vi tốt. Có thể đổi bằng `spring.sql.init.continue-on-error=true`: kết quả thật là ứng dụng khởi động, các câu lỗi bị bỏ qua và chỉ ghi log. Bạn chỉ phát hiện khi một truy vấn sau đó báo thiếu bảng. Chỉ dùng thuộc tính này khi biết chắc mình đang làm gì.

---

## 3.5 Đổi vị trí script

```properties
spring.sql.init.schema-locations=classpath:db/schema.sql
spring.sql.init.data-locations=classpath:db/data.sql,classpath:db/demo-data.sql
```

Kết quả thật khi file không tồn tại:

| Giá trị | Kết quả |
|---|---|
| `classpath:nope.sql` | Không khởi động được: `No data scripts found at location 'classpath:nope.sql'` |
| `optional:classpath:nope.sql` | Khởi động, bảng có nhưng không có dữ liệu |

Một số thuộc tính khác, theo tài liệu Spring Boot:

| Thuộc tính | Dùng để |
|---|---|
| `spring.sql.init.platform` | Chạy thêm `schema-<platform>.sql`, ví dụ `schema-postgresql.sql` |
| `spring.sql.init.separator` | Đổi dấu tách câu lệnh, cần khi viết stored procedure |
| `spring.sql.init.encoding` | Bảng mã của file script |

---

## 3.6 Bảng mã của script

File `data.sql` lưu bằng UTF-8, có chữ tiếng Việt. Chạy trên Java 17, Windows. Kết quả thật khi đọc lại tên sản phẩm `Màn hình` từ CSDL:

```text
Java 17.0.20.1, file.encoding=Cp1252

mặc định                      : mã ký tự [4d, c3, a0, 6e, 20, 68, c3, ac, 6e, 68]  độ dài 10
                                tìm "%màn%" -> 0 dòng
spring.sql.init.encoding=UTF-8 : mã ký tự [4d, e0, 6e, 20, 68, ec, 6e, 68]          độ dài 8
                                tìm "%màn%" -> 1 dòng
```

Không đặt `spring.sql.init.encoding`, Spring đọc script bằng bảng mã mặc định của JVM. Trên Java 17 chạy Windows đó là Cp1252, nên chữ `à` gồm 2 byte UTF-8 bị đọc thành 2 ký tự khác, và CSDL lưu một chuỗi 10 ký tự thay vì 8.

Điều nguy hiểm là lỗi này **trông như không có**. Khi in ra console cũng dùng Cp1252, hai lần đọc sai triệt tiêu nhau và bạn thấy `Màn hình` hoàn toàn bình thường. Lỗi chỉ lộ ra khi tìm kiếm, khi so sánh với chuỗi trong code Java, hoặc khi trả JSON cho trình duyệt.

Cách sửa, luôn đặt trong `application.properties`:

```properties
spring.sql.init.encoding=UTF-8
```

Theo tài liệu JEP 400, từ Java 18 bảng mã mặc định là UTF-8 trên mọi hệ điều hành, nên lỗi này chủ yếu gặp với Java 17 trở xuống trên Windows. Đặt thuộc tính tường minh vẫn tốt hơn là dựa vào phiên bản Java.

---

## 3.7 Script hay công cụ migration

`schema.sql` hợp với CSDL trong bộ nhớ khi học và khi test. Với CSDL thật, nó có hai vấn đề:

- Không biết CSDL đang ở phiên bản schema nào. Thêm một cột mới là phải tự viết `ALTER TABLE` và tự nhớ đã chạy hay chưa.
- Chạy lại cả file mỗi lần khởi động.

Công cụ migration như Flyway hay Liquibase giải quyết điều này: mỗi thay đổi là một file đánh số `V1__init.sql`, `V2__add_phone.sql`, công cụ ghi lại file nào đã chạy trong một bảng riêng và chỉ chạy file mới. Spring Boot có auto-configuration cho cả hai. Theo tài liệu Spring Boot, khi có Flyway thì nên tắt `spring.sql.init` để hai cơ chế không cùng chạy.

Module này dùng `schema.sql` cho gọn. Dự án thật nên dùng migration ngay từ đầu.

---

## 3.8 Câu hỏi ôn tập

1. Thứ tự chạy của `schema.sql` và `data.sql` là gì, và chúng chạy trước hay sau các bean của bạn?
2. Vì sao với `jdbc:h2:file:...` script mặc định không chạy, còn với `jdbc:h2:mem:...` thì có?
3. Ứng dụng khởi động lần thứ hai bị lỗi trùng khóa. Giải thích và nêu hai cách sửa.
4. `continue-on-error=true` nguy hiểm ở chỗ nào?
5. Tiền tố `optional:` khác gì khi file script không tồn tại?
6. Chữ tiếng Việt trong `data.sql` hiện đúng trên console nhưng tìm kiếm không ra. Giải thích và sửa.
7. Nêu hai lý do nên dùng Flyway thay vì `schema.sql` cho CSDL sản xuất.
