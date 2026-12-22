# 4. Chiến lược kiểm thử

## Mục lục

1. [Test gì ở tầng nào](#41-test-gì-ở-tầng-nào)
2. [Không giả lập JdbcTemplate](#42-không-giả-lập-jdbctemplate)
3. [H2 khác CSDL thật ở đâu](#43-h2-khác-csdl-thật-ở-đâu)
4. [Testcontainers](#44-testcontainers)
5. [Test nhanh và ổn định](#45-test-nhanh-và-ổn-định)
6. [Câu hỏi ôn tập](#46-câu-hỏi-ôn-tập)

---

## 4.1 Test gì ở tầng nào

| Tầng | Kiểu test | Kiểm tra |
|---|---|---|
| Repository | `@JdbcTest`, CSDL thật hoặc nhúng | SQL đúng, ánh xạ đúng, trả `Optional` rỗng, phân trang không trùng |
| Service, logic thuần | JUnit và Mockito, giả lập repository | Nhánh nghiệp vụ, ngoại lệ, tính toán |
| Service, giao dịch | `@JdbcTest` hoặc `@SpringBootTest`, tắt giao dịch test | Rollback, propagation, khóa lạc quan |
| Toàn ứng dụng | `@SpringBootTest` qua HTTP | Một vài luồng chính từ đầu tới cuối |

Phần lớn test nên ở hai dòng đầu: nhanh, nhỏ, nói rõ chỗ hỏng.

---

## 4.2 Không giả lập JdbcTemplate

```java
// đừng làm
when(jdbc.queryForObject(eq("select name from products where id = ?"), eq(String.class), eq(2L)))
        .thenReturn("Chuột");
```

Test này chỉ chứng minh code gọi đúng một chuỗi, không chứng minh chuỗi đó là SQL hợp lệ, tên cột đúng, ánh xạ đúng. Sửa một dấu cách trong SQL làm test hỏng dù code vẫn đúng, còn sai tên cột thì test vẫn qua.

Giá trị của repository nằm ở SQL. Chỉ CSDL mới kiểm tra được SQL. Giả lập ở tầng **trên** repository, không giả lập bên trong nó.

---

## 4.3 H2 khác CSDL thật ở đâu

Những khác biệt đã gặp trong module này:

| Điểm | H2 | PostgreSQL hoặc MySQL | Ở đâu |
|---|---|---|---|
| `readOnly = true` với câu `INSERT` | Vẫn ghi | Từ chối, theo tài liệu | Phần 04 ghi chú 3 |
| Câu lệnh lỗi giữa giao dịch | Câu tiếp theo vẫn chạy | PostgreSQL: `current transaction is aborted`, theo tài liệu | Phần 04 ghi chú 2 |
| `order by $1` với tham số | Lỗi chuyển kiểu | PostgreSQL: sắp theo hằng số, theo tài liệu | Phần 03 ghi chú 3 |
| Isolation mặc định | `READ COMMITTED` | MySQL InnoDB: `REPEATABLE READ` | Phần 04 ghi chú 4 |
| Khóa sinh tự động trả về | `ID` và `CREATED_AT` | Tùy driver | Phần 02 ghi chú 1 |

Thêm những khác biệt thường gặp theo tài liệu từng CSDL: kiểu `jsonb`, mảng, `on conflict`, hàm ngày giờ, phân biệt hoa thường khi so chuỗi, cú pháp phân trang cũ.

H2 có chế độ tương thích như `MODE=PostgreSQL`, giảm bớt nhưng không xóa được khác biệt. Test qua trên H2 chưa chắc chạy đúng trên CSDL thật.

---

## 4.4 Testcontainers

Testcontainers khởi động một CSDL thật trong Docker cho mỗi lần chạy test. Với Spring Boot 3.1 trở lên, theo tài liệu Spring Boot:

```java
@JdbcTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
@Testcontainers
class ProductRepositoryPostgresTest {
    @Container
    @ServiceConnection
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16");
    ...
}
```

- `@ServiceConnection` tự đặt URL, tài khoản cho `DataSource`, không cần `@DynamicPropertySource`.
- `replace = NONE` để `@JdbcTest` không thay bằng H2.
- Cần thêm `org.testcontainers:postgresql`, `org.testcontainers:junit-jupiter`, `spring-boot-testcontainers`.
- Cần Docker đang chạy. Máy thử của module này không chạy Docker, nên phần này chưa được chạy thật.

Container khởi động mất vài giây. Dùng một container cho cả bộ test, theo tài liệu là trường `static` hoặc một lớp cấu hình dùng chung, thay vì mỗi lớp một container.

Cách cân bằng hay gặp: test repository trên CSDL thật bằng Testcontainers, test logic trên H2 hoặc với giả lập, và CI luôn chạy cả hai.

---

## 4.5 Test nhanh và ổn định

| Nguyên tắc | Lý do |
|---|---|
| Giữ cấu hình test giống nhau | Dùng lại context, ghi chú 1 mục 1.5 |
| Tránh `@DirtiesContext` | Mỗi lần là một lần khởi động lại |
| Tránh `@Commit` | Làm bẩn test khác, ghi chú 2 mục 2.4 |
| Không phụ thuộc thứ tự test | Test chạy riêng và chạy cả bộ phải cùng kết quả |
| Không khẳng định id cụ thể khi id tự sinh | Id phụ thuộc test nào chạy trước |
| Đo thời gian thì in ra, không khẳng định con số | Tốc độ phụ thuộc máy |
| Dữ liệu tiếng Việt | Đặt `spring.sql.init.encoding` và `@SqlConfig(encoding)`, phần 00 ghi chú 3 |

---

## 4.6 Câu hỏi ôn tập

1. Test gì ở repository, gì ở service?
2. Vì sao giả lập `JdbcTemplate` là test vô ích?
3. Kể ba khác biệt giữa H2 và PostgreSQL đã gặp trong module này.
4. `@ServiceConnection` và `replace = NONE` làm gì trong test Testcontainers?
5. Kể năm nguyên tắc giúp bộ test nhanh và ổn định.
