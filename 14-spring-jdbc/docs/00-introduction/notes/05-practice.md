# 5. Thực hành

## Mục lục

1. [Cấu trúc code gợi ý](#51-cấu-trúc-code-gợi-ý)
2. [Nội dung từng file](#52-nội-dung-từng-file)
3. [Lỗi thường gặp khi chạy](#53-lỗi-thường-gặp-khi-chạy)
4. [Cách chạy](#54-cách-chạy)
5. [Bài tập](#55-bài-tập)
6. [Tự kiểm tra](#56-tự-kiểm-tra)

---

## 5.1 Cấu trúc code gợi ý

Module dùng một dự án Spring Boot duy nhất, package gốc `com.backend.springjdbc`. Phần này đặt code trong package `intro`.

```text
14-spring-jdbc/
├── pom.xml
└── src/
    ├── main/
    │   ├── java/com/backend/springjdbc/
    │   │   ├── SpringJdbcApplication.java
    │   │   └── intro/
    │   │       ├── theory/
    │   │       │   ├── PlainJdbcProductDao.java
    │   │       │   ├── ProductRepository.java
    │   │       │   └── StartupReport.java
    │   │       └── exercises/
    │   │           ├── Ex01...java
    │   │           └── Ex10BrokenRepository.java
    │   └── resources/
    │       ├── application.properties
    │       ├── schema.sql
    │       └── data.sql
    └── test/java/com/backend/springjdbc/intro/
        └── ProductRepositoryTest.java
```

Quy tắc đặt tên và tổ chức:

- Lớp truy cập dữ liệu kết thúc bằng `Repository`, mỗi lớp phụ trách một bảng hoặc một nhóm bảng gắn chặt với nhau.
- Câu SQL viết chữ thường cho từ khóa hoặc chữ hoa, chọn một kiểu và giữ nguyên trong cả dự án.
- Dữ liệu mẫu trong `data.sql` dùng chung cho mọi phần của module. Thí nghiệm làm thay đổi dữ liệu thì chạy trong test, phần 06.

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `schema.sql`, `data.sql` | Ghi chú 3 | Bốn bảng `customers`, `products`, `orders`, `order_items`, có `UNIQUE`, `CHECK`, khóa ngoại |
| `PlainJdbcProductDao.java` | Ghi chú 1 | `findName` viết bằng JDBC thuần, đúng cách đóng tài nguyên |
| `ProductRepository.java` | Ghi chú 1, 4 | Cùng `findName` bằng `JdbcTemplate`, `count`, `names`, `decreaseStock` |
| `StartupReport.java` | Ghi chú 2 | `CommandLineRunner` in lớp `DataSource`, URL, cấu hình pool, số khách hàng |
| `application.properties` | Ghi chú 2, 3, 4 | `spring.sql.init.encoding=UTF-8`, log `JdbcTemplate` mức `DEBUG`, cấu hình Hikari bạn muốn thử |
| `ProductRepositoryTest.java` | Ghi chú 4 | Test cho cả trường hợp có dòng và không có dòng |

Gợi ý khi viết:

- Đặt `PlainJdbcProductDao` và `ProductRepository` cạnh nhau, đếm số dòng của từng `findName`.
- `StartupReport` chỉ đọc, không ghi, để chạy lại bao nhiêu lần cũng được.

---

## 5.3 Lỗi thường gặp khi chạy

| Thông báo hoặc hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `Table "CUSTOMERS" not found (this database is empty)` | Dùng CSDL dạng file hoặc CSDL thật, script không chạy | `spring.sql.init.mode=always` hoặc dùng migration, ghi chú 3 |
| `Failed to execute SQL script statement #1 of ... data.sql` kèm `Unique index or primary key violation` | Script chạy lần hai trên CSDL còn dữ liệu cũ | Viết script idempotent, ghi chú 3 |
| `Failed to execute SQL script statement #N` kèm `Syntax error` | Câu thứ N trong script sai | Đọc số thứ tự câu trong thông báo |
| Chữ tiếng Việt hiện đúng trên console nhưng tìm kiếm không ra | Script đọc bằng Cp1252 trên Java 17, Windows | `spring.sql.init.encoding=UTF-8`, ghi chú 3 mục 3.6 |
| `No data scripts found at location` | Sai đường dẫn script | Sửa đường dẫn hoặc dùng `optional:` |
| `EmptyResultDataAccessException: Incorrect result size: expected 1, actual 0` | `queryForObject` không tìm thấy dòng | Ghi chú 4 và phần 01 |
| `NullPointerException` khi gán kết quả cho `int` | `queryForObject` trả `null` vì cột là `NULL`, ví dụ `max` trên tập rỗng | Nhận về `Integer` và kiểm tra |
| `Connection is not available, request timed out after ...ms` | Pool cạn | Ghi chú 2 mục 2.6 |
| Cập nhật không có tác dụng, không có lỗi | `update` trả `0` vì không có dòng khớp | Kiểm tra giá trị trả về |

---

## 5.4 Cách chạy

Chạy ứng dụng và xem báo cáo khởi động:

```powershell
mvn spring-boot:run
```

Thử một cấu hình khác mà không sửa file:

```powershell
mvn spring-boot:run "-Dspring-boot.run.arguments=--spring.datasource.hikari.maximum-pool-size=2"
```

Dùng CSDL dạng file để quan sát hành vi của `spring.sql.init.mode`:

```powershell
mvn spring-boot:run "-Dspring-boot.run.arguments=--spring.datasource.url=jdbc:h2:file:./target/h2/shop --spring.sql.init.mode=always"
```

Chạy test:

```powershell
mvn test
```

---

## 5.5 Bài tập

1. **Đếm dòng:** viết `findName` bằng JDBC thuần và bằng `JdbcTemplate`. Đếm số dòng code của mỗi bản, liệt kê những việc bản thứ hai không còn phải viết.
2. **Báo cáo khởi động:** viết `StartupReport` in lớp `DataSource`, URL, sáu giá trị cấu hình pool và tên lớp của các bean ở mục 2.3 của ghi chú 2.
3. **Làm cạn pool:** đặt pool 2 kết nối, `connection-timeout` 500 ms. Viết code giữ 2 kết nối rồi gọi một truy vấn. Ghi lại thông báo lỗi và giải thích từng trường `total`, `active`, `idle`, `waiting`.
4. **Chế độ khởi tạo:** thử năm cấu hình trong bảng ở mục 3.2 của ghi chú 3, ghi lại kết quả của từng cấu hình.
5. **Script chạy lại được:** sửa `data.sql` để khởi động nhiều lần trên CSDL dạng file không bị lỗi. Gợi ý: `MERGE INTO ... KEY` của H2.
6. **queryForObject:** viết test cho ba trường hợp 0 dòng, 1 dòng, 2 dòng và kiểm tra đúng loại ngoại lệ.
7. **Số dòng bị ảnh hưởng:** viết `rename(long id, String name)` ném `ProductNotFoundException` khi id không tồn tại. Viết test cho cả hai nhánh.
8. **Lập bảng ngoại lệ:** gây ra năm vi phạm ràng buộc ở mục 4.4 của ghi chú 4. Ghi lại lớp ngoại lệ Spring và lớp ngoại lệ gốc của H2.
9. **Log SQL:** bật log mức `DEBUG` và `TRACE`. Gọi `decreaseStock` và chép lại ba dòng log. Chỉ ra dòng nào không nên bật trên môi trường thật.
10. **Tìm lỗi:** repository dưới đây có đúng năm lỗi. Tìm và sửa cả năm.

```java
@Repository
public class Ex10BrokenRepository {
    private final DataSource dataSource;

    public Ex10BrokenRepository(DataSource dataSource) {
        this.dataSource = dataSource;
    }

    public String findEmail(long id) {
        JdbcTemplate jdbc = new JdbcTemplate(dataSource);
        return jdbc.queryForObject("select email from customers where id = " + id, String.class);
    }

    public int maxStock(BigDecimal minPrice) {
        JdbcTemplate jdbc = new JdbcTemplate(dataSource);
        return jdbc.queryForObject("select max(stock) from products where price > ?", Integer.class, minPrice);
    }

    public void rename(long id, String name) {
        JdbcTemplate jdbc = new JdbcTemplate(dataSource);
        jdbc.update("update customers set full_name = ? where id = ?", id, name);
    }

    public List<Long> ordersWithoutNote() {
        JdbcTemplate jdbc = new JdbcTemplate(dataSource);
        return jdbc.queryForList("select id from orders where note = ?", Long.class, (Object) null);
    }
}
```

Gợi ý: cách lấy `JdbcTemplate`, cách đưa id vào câu SQL, kết quả của `max` khi không có dòng nào, thứ tự tham số, so sánh với `NULL`.

---

## 5.6 Tự kiểm tra

Sau khi hoàn thành, bạn nên tự trả lời được mà không cần xem tài liệu:

- Những việc `JdbcTemplate` làm thay bạn so với JDBC thuần, và mẫu template với callback.
- Spring Boot tạo `DataSource` nào, với URL nào, và những bean nào có sẵn.
- Cách đọc thông báo lỗi khi pool cạn và các nguyên nhân thường gặp.
- Khi nào `schema.sql` và `data.sql` được chạy, và cách viết script chạy lại được nhiều lần.
- Cách đọc một giá trị, một danh sách, cách ghi dữ liệu, và kiểm tra số dòng bị ảnh hưởng.
- Cách bật log để thấy câu SQL và giá trị tham số.
