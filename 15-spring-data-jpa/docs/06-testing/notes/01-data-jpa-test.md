# 1. @DataJpaTest

## Mục lục

1. [Test lát cắt JPA](#11-test-lát-cắt-jpa)
2. [Những gì được nạp](#12-những-gì-được-nạp)
3. [CSDL nhúng thay thế](#13-csdl-nhúng-thay-thế)
4. [Mỗi test một giao dịch, rollback cuối test](#14-mỗi-test-một-giao-dịch-rollback-cuối-test)
5. [In câu SQL](#15-in-câu-sql)
6. [Câu hỏi ôn tập](#16-câu-hỏi-ôn-tập)

---

## 1.1 Test lát cắt JPA

`@SpringBootTest` nạp toàn bộ ứng dụng. Để test repository, chỉ cần phần JPA: entity, repository, `DataSource`, Hibernate. `@DataJpaTest` là một **test lát cắt**, giống `@JdbcTest` ở module 14 phần 06.

```java
@DataJpaTest
class ProductRepositoryTest {
    @Autowired ProductRepository products;
    @Autowired TestEntityManager tem;

    @Test
    void findsByName() {
        assertThat(products.findByNameContaining("phím")).hasSize(1);
    }
}
```

---

## 1.2 Những gì được nạp

Trong test, một lớp `@Service` nằm cùng package với ứng dụng. Kết quả thật:

```text
service bean present   : 0
bean count             : 105
products from data.sql : 3
```

| Được nạp | Không được nạp |
|---|---|
| Entity, repository Spring Data | `@Service`, kết quả thật 0 bean; `@Controller`, `@Component` theo tài liệu |
| `DataSource`, `EntityManager`, `TestEntityManager` | Cấu hình web, bảo mật |
| `JdbcTemplate`, `JdbcClient`, theo tài liệu Spring Boot | |
| `data.sql`, `schema.sql`, kết quả thật 3 sản phẩm | |

Cần test một service dùng repository: thêm `@Import(ProductService.class)` vào test.

---

## 1.3 CSDL nhúng thay thế

Kết quả thật, log và thông tin kết nối:

```text
Replacing 'dataSource' DataSource bean with embedded version
url      : jdbc:h2:mem:ff918411-ccbb-4c60-82a1-633a1b2b4216
ds class : org.springframework.jdbc.datasource.embedded.EmbeddedDatabaseFactory$EmbeddedDataSourceProxy
```

`@DataJpaTest` bỏ qua `spring.datasource.url` của bạn và dựng một CSDL nhúng trong bộ nhớ với tên ngẫu nhiên. Muốn dùng CSDL đã cấu hình, ghi chú 4:

```java
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
```

---

## 1.4 Mỗi test một giao dịch, rollback cuối test

Ba test chạy theo thứ tự tên. Kết quả thật:

```text
tx active              : true
b, sau khi thêm loa    : count = 4
c, test kế tiếp        : count = 3
```

Mỗi method test chạy trong một giao dịch, giao dịch bị **rollback** khi test kết thúc. Test sau thấy lại dữ liệu ban đầu, không cần dọn dẹp. Theo tài liệu Spring, đặt `@Commit` hoặc `@Rollback(false)` để giữ thay đổi khi cần xem.

Hệ quả của việc chạy trong giao dịch là gốc của ghi chú 3.

---

## 1.5 In câu SQL

Kết quả thật: log của test có 30 dòng bắt đầu bằng `Hibernate: `, ví dụ:

```text
Hibernate: drop table if exists categories cascade
```

Theo tài liệu Spring Boot, `@DataJpaTest` bật `spring.jpa.show-sql` mặc định, in thẳng ra màn hình. Tắt bằng `@DataJpaTest(showSql = false)`. Để đếm và khẳng định số câu, dùng `StatementInspector` như phần 05.

---

## 1.6 Câu hỏi ôn tập

1. `@DataJpaTest` nạp những gì, không nạp những gì?
2. Test một service dùng repository trong `@DataJpaTest` thế nào?
3. `@DataJpaTest` dùng CSDL nào? Làm sao dùng CSDL đã cấu hình?
4. Vì sao test sau không thấy dữ liệu test trước thêm vào?
5. Dòng `Hibernate: ...` trong log từ đâu ra?
