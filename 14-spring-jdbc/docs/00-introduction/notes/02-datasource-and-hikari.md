# 2. DataSource và HikariCP

## Mục lục

1. [Một phụ thuộc là đủ](#21-một-phụ-thuộc-là-đủ)
2. [Khi không cấu hình gì](#22-khi-không-cấu-hình-gì)
3. [Các bean có sẵn](#23-các-bean-có-sẵn)
4. [Cấu hình kết nối](#24-cấu-hình-kết-nối)
5. [Cấu hình pool](#25-cấu-hình-pool)
6. [Khi pool cạn](#26-khi-pool-cạn)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 Một phụ thuộc là đủ

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-jdbc</artifactId>
</dependency>
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <scope>runtime</scope>
</dependency>
```

`spring-boot-starter-jdbc` kéo theo `spring-jdbc`, `spring-tx` và HikariCP. Driver CSDL thì bạn tự chọn. Driver để `runtime` vì code không gọi trực tiếp lớp nào của driver.

Đổi sang PostgreSQL chỉ cần đổi driver và URL, code `JdbcTemplate` giữ nguyên.

---

## 2.2 Khi không cấu hình gì

Không có dòng `spring.datasource.*` nào, chỉ có H2 trên classpath. Kết quả thật:

```text
datasource : com.zaxxer.hikari.HikariDataSource
url        : jdbc:h2:mem:f203f820-4fc4-4813-a1da-9680c282cdb8;DB_CLOSE_DELAY=-1;DB_CLOSE_ON_EXIT=FALSE
connection : com.zaxxer.hikari.pool.HikariProxyConnection autocommit=true product=H2
```

Log khi khởi động:

```text
HikariPool-1 - Starting...
HikariPool-1 - Added connection conn0: url=jdbc:h2:mem:f203f820-... user=SA
HikariPool-1 - Start completed.
```

Ba điều đáng chú ý:

- Spring Boot thấy driver của một CSDL nhúng nên **tự tạo CSDL trong bộ nhớ** với tên ngẫu nhiên. Mỗi lần chạy là một CSDL mới, rỗng.
- `DB_CLOSE_DELAY=-1` giữ CSDL sống khi kết nối cuối cùng đóng. Thiếu nó, H2 xóa CSDL ngay khi pool tạm thời không giữ kết nối nào.
- Kết nối bạn nhận là `HikariProxyConnection`. Gọi `close()` trên nó là **trả về pool**, không đóng kết nối thật.

---

## 2.3 Các bean có sẵn

Kết quả thật, tên bean và lớp thực thi:

| Kiểu | Tên bean | Lớp |
|---|---|---|
| `DataSource` | `dataSource` | `HikariDataSource` |
| `JdbcTemplate` | `jdbcTemplate` | `JdbcTemplate` |
| `NamedParameterJdbcTemplate` | `namedParameterJdbcTemplate` | `NamedParameterJdbcTemplate` |
| `JdbcClient` | `jdbcClient` | `DefaultJdbcClient` |
| `PlatformTransactionManager` | `transactionManager` | `JdbcTransactionManager` |
| `TransactionTemplate` | `transactionTemplate` | `TransactionTemplate` |

Bạn chỉ cần tiêm vào:

```java
@Repository
public class ProductRepository {
    private final JdbcTemplate jdbc;

    public ProductRepository(JdbcTemplate jdbc) {
        this.jdbc = jdbc;
    }
}
```

`JdbcTemplate` an toàn khi dùng chung giữa nhiều luồng sau khi đã cấu hình xong, nên một bean dùng cho cả ứng dụng là đúng. Không tạo `new JdbcTemplate(dataSource)` trong từng method.

Nếu bạn tự khai báo một bean `DataSource`, Spring Boot lùi lại và không tạo Hikari nữa. Các bean còn lại vẫn được tạo dựa trên `DataSource` của bạn.

---

## 2.4 Cấu hình kết nối

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/shop
spring.datasource.username=shop_app
spring.datasource.password=${DB_PASSWORD}
```

- `driver-class-name` thường không cần, Spring Boot đoán từ URL.
- Mật khẩu đọc từ biến môi trường, không ghi thẳng vào file nằm trong git.
- Khi có `spring.datasource.url`, Spring Boot không tự sinh CSDL nhúng nữa.

Với H2 có thể đặt tên cho CSDL trong bộ nhớ, ví dụ `jdbc:h2:mem:shop`. Kết quả thật: ứng dụng vẫn khởi động, vẫn chạy `schema.sql` và `data.sql`, vì đây vẫn là CSDL nhúng. Ghi chú 3 nói rõ điều này.

---

## 2.5 Cấu hình pool

Giá trị mặc định đọc được từ `HikariDataSource`, kết quả thật:

| Thuộc tính | Mặc định | Ý nghĩa |
|---|---|---|
| `maximum-pool-size` | 10 | Số kết nối tối đa |
| `minimum-idle` | 10 | Số kết nối rảnh giữ sẵn, bằng max nghĩa là pool cố định |
| `connection-timeout` | 30000 ms | Chờ tối đa bao lâu để mượn được kết nối |
| `idle-timeout` | 600000 ms | Kết nối rảnh quá lâu thì đóng, chỉ có tác dụng khi `minimum-idle` nhỏ hơn max |
| `max-lifetime` | 1800000 ms | Tuổi thọ tối đa của một kết nối |
| `auto-commit` | true | Mỗi câu lệnh tự commit nếu không có giao dịch |

Đặt trong `application.properties` với tiền tố `spring.datasource.hikari.`:

```properties
spring.datasource.hikari.maximum-pool-size=20
spring.datasource.hikari.connection-timeout=5000
spring.datasource.hikari.max-lifetime=1500000
```

Theo tài liệu của HikariCP:

- Pool lớn không làm ứng dụng nhanh hơn. CSDL chỉ chạy song song được ở mức số lõi CPU và đĩa của nó. Bắt đầu nhỏ rồi đo.
- `max-lifetime` nên ngắn hơn thời gian CSDL hoặc tường lửa tự cắt kết nối rảnh vài chục giây.

Module JDBC phần 05 đã giải thích pool hoạt động thế nào. Ở đây chỉ cần biết tên thuộc tính.

---

## 2.6 Khi pool cạn

Thí nghiệm: pool chỉ có 1 kết nối, chờ tối đa 250 ms. Giữ kết nối đó, rồi gọi `jdbc.queryForObject`. Kết quả thật:

```text
sau 273 ms:
org.springframework.jdbc.CannotGetJdbcConnectionException: Failed to obtain JDBC Connection
   cause java.sql.SQLTransientConnectionException: HikariPool-11 - Connection is not available,
         request timed out after 260ms (total=1, active=1, idle=0, waiting=0)
```

Đọc dòng cuối như một bảng chẩn đoán:

| Trường | Giá trị | Nghĩa |
|---|---|---|
| `total` | 1 | Pool đang có 1 kết nối |
| `active` | 1 | Cả 1 đang bị mượn |
| `idle` | 0 | Không còn kết nối rảnh |
| `waiting` | 0 | Không còn luồng nào khác đang xếp hàng |

Nguyên nhân thường gặp trong thực tế, theo thứ tự hay gặp:

1. Code mượn kết nối mà không trả. Với `JdbcTemplate` điều này hiếm, trừ `queryForStream` không đóng, ghi chú 4 phần 01.
2. Giao dịch quá dài giữ kết nối trong lúc gọi dịch vụ bên ngoài.
3. Truy vấn chậm làm mọi kết nối bận.
4. Pool thật sự quá nhỏ so với tải.

Mặc định chờ 30 giây. Người dùng sẽ thấy API treo 30 giây rồi mới lỗi, nên nhiều hệ thống hạ xuống vài giây.

---

## 2.7 Câu hỏi ôn tập

1. Không cấu hình `spring.datasource.url`, Spring Boot dùng CSDL nào và nó sống bao lâu?
2. Gọi `close()` trên kết nối lấy từ Hikari thì chuyện gì xảy ra?
3. Kể tên sáu bean Spring Boot tạo sẵn khi có `spring-boot-starter-jdbc`.
4. Vì sao không nên tạo `new JdbcTemplate(dataSource)` trong mỗi method?
5. Đọc thông báo `total=10, active=10, idle=0, waiting=7` và nêu ba nguyên nhân có thể.
6. Vì sao tăng `maximum-pool-size` lên 200 thường không làm hệ thống nhanh hơn?
