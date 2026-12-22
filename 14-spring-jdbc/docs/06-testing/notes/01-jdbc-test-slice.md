# 1. @JdbcTest

## Mục lục

1. [Lát cắt cho tầng JDBC](#11-lát-cắt-cho-tầng-jdbc)
2. [So với @SpringBootTest](#12-so-với-springboottest)
3. [CSDL bị thay bằng CSDL nhúng](#13-csdl-bị-thay-bằng-csdl-nhúng)
4. [Đưa repository vào bằng @Import](#14-đưa-repository-vào-bằng-import)
5. [Bộ nhớ đệm context](#15-bộ-nhớ-đệm-context)
6. [Câu hỏi ôn tập](#16-câu-hỏi-ôn-tập)

---

## 1.1 Lát cắt cho tầng JDBC

`@JdbcTest` khởi động một phần nhỏ của ứng dụng, chỉ đủ để chạy truy vấn:

```java
@JdbcTest
@Import(ProductRepository.class)
class ProductRepositoryTest {
    @Autowired ProductRepository repo;

    @Test
    void findById_returnsProduct() {
        assertThat(repo.findById(2)).map(Product::name).hasValue("Chuột");
    }
}
```

Theo tài liệu Spring Boot, lát cắt này gồm:

- `DataSource`, `JdbcTemplate`, `NamedParameterJdbcTemplate`, `JdbcClient`.
- Chạy `schema.sql` và `data.sql`.
- Transaction manager, và mỗi test chạy trong một giao dịch rồi rollback, ghi chú 3.
- **Không** có `@Service`, `@Repository`, `@Controller` của bạn.

---

## 1.2 So với @SpringBootTest

Kết quả thật trong lab của module này:

| | `@JdbcTest` | `@SpringBootTest` |
|---|---|---|
| Số bean | 60 | 98 |
| Có `@Service` của ứng dụng | Không | Có |
| Có `JdbcClient` | Có | Có |
| Test chạy trong giao dịch | Có | Không |
| Thời gian khởi động context | 3,3 giây, lần đầu trong JVM | 1,2 giây, sau khi JVM đã nóng |

Hai con số thời gian không so được với nhau vì lần khởi động đầu tiên trong JVM luôn chậm hơn. Ứng dụng thật có web, bảo mật, gửi mail thì khoảng cách số bean lớn hơn nhiều.

Khác biệt quan trọng nhất là dòng thứ tư: `@JdbcTest` mở giao dịch cho mỗi test, `@SpringBootTest` thì không. Ghi chú 3 cho thấy điều này đổi kết quả test thế nào.

---

## 1.3 CSDL bị thay bằng CSDL nhúng

Kết quả thật:

```text
@JdbcTest mặc định                                -> EmbeddedDatabaseFactory$EmbeddedDataSourceProxy
@AutoConfigureTestDatabase(replace = Replace.NONE) -> com.zaxxer.hikari.HikariDataSource
```

Mặc định, `@JdbcTest` **bỏ** `DataSource` cấu hình trong `application.properties` và tạo một CSDL nhúng trong bộ nhớ. Cần H2, HSQLDB hoặc Derby trên classpath.

Điều này tiện khi ứng dụng dùng PostgreSQL mà test muốn chạy nhanh, nhưng cũng có nghĩa test **không chạy trên CSDL thật**, ghi chú 4. Muốn dùng `DataSource` đã cấu hình, ví dụ PostgreSQL trong Testcontainers:

```java
@JdbcTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
class ProductRepositoryPostgresTest { ... }
```

---

## 1.4 Đưa repository vào bằng @Import

Vì lát cắt không quét `@Repository`, phải đưa lớp cần test vào:

```java
@JdbcTest
@Import({ProductRepository.class, OrderRepository.class})
```

Kết quả thật: `MoreTx`, một `@Service` trong lab, không có trong context của `@JdbcTest`, nhưng có trong `@SpringBootTest`.

Có thể `@Import` cả service để test giao dịch thật, như thí nghiệm ở ghi chú 3, miễn là mọi bean nó cần cũng được đưa vào.

---

## 1.5 Bộ nhớ đệm context

Spring giữ context đã tạo và dùng lại cho lớp test khác **có cùng cấu hình**. Kết quả thật khi chạy ba lớp test:

```text
Exp06aTest: @JdbcTest @Import(Writer)                         -> Started Exp06aTest in 3.336 seconds
Exp06bTest: @JdbcTest @Import(Writer), giao dịch test tắt     -> không khởi động lại
Exp06cTest: @SpringBootTest                                   -> Started Exp06cTest in 1.221 seconds
```

Ba lớp, hai lần khởi động. `@Transactional` trên lớp test không phải là một phần của cấu hình context, nên `Exp06bTest` dùng lại context của `Exp06aTest`.

Thứ tạo context mới: danh sách `@Import` khác, `properties` khác, `@MockitoBean` khác, `@DirtiesContext`. Giữ cấu hình test giống nhau giúp cả bộ test nhanh hơn nhiều. Module Spring Boot REST API phần 06 có bàn kỹ hơn.

---

## 1.6 Câu hỏi ôn tập

1. `@JdbcTest` gồm những bean nào, không gồm những bean nào?
2. Kể bốn khác biệt giữa `@JdbcTest` và `@SpringBootTest` từ thí nghiệm.
3. Vì sao `@JdbcTest` mặc định dùng `EmbeddedDataSourceProxy` dù `application.properties` có cấu hình CSDL? Làm sao tắt?
4. Repository của bạn không được tiêm vào test `@JdbcTest`. Sửa thế nào?
5. Ba lớp test chỉ khởi động hai context. Vì sao?
