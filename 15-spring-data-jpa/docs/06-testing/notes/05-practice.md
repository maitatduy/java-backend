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

Test đặt trong `src/test/java`, cùng package với lớp được test.

```text
src/test/java/com/backend/springdatajpa/
├── repo/
│   ├── ProductRepositoryTest.java
│   ├── CustomerRepositoryTest.java
│   └── OrderRepositoryTest.java
├── mapping/
│   └── MappingTest.java
├── performance/
│   └── OrderListQueryCountTest.java
└── exercises/
    └── Ex10BrokenRepositoryTest.java
```

Quy tắc đặt tên và tổ chức:

- Mỗi repository một lớp test, tên kết thúc bằng `Test`.
- Test nào ghi thì `flush`, test nào đọc lại sau khi ghi thì `flush` và `clear`.
- Dữ liệu riêng của test tạo bằng `tem.persist` ngay trong test.

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `ProductRepositoryTest.java` | Ghi chú 1, 2 | Truy vấn tự viết, dữ liệu biên, `persistFlushFind` |
| `CustomerRepositoryTest.java` | Ghi chú 3 | Email trùng ném `DataIntegrityViolationException` qua `saveAndFlush` |
| `OrderRepositoryTest.java` | Ghi chú 3 | Nạp lười với và không có giao dịch của test |
| `MappingTest.java` | Ghi chú 4 | Converter, enum, embeddable đọc lại đúng từ CSDL |
| `OrderListQueryCountTest.java` | Ghi chú 4 | Số câu SQL không vượt ngưỡng |

Gợi ý khi viết:

- Đọc thẳng bảng bằng `JdbcClient` để kiểm tra giá trị cột thật, như kiểm tra enum lưu dạng chuỗi.
- Đặt tên test theo hành vi: `rejectsDuplicateEmail`, `returnsEmptyPageWhenNoMatch`.

---

## 5.3 Lỗi thường gặp khi chạy

| Thông báo hoặc hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `NoSuchBeanDefinitionException` cho một service | `@DataJpaTest` không nạp `@Service` | `@Import(ProductService.class)` |
| Test cập nhật vi phạm ràng buộc vẫn xanh | Không flush trước rollback | `tem.flush()`, `saveAndFlush` |
| Test đọc lại vẫn xanh dù quên ánh xạ cột | Đọc từ bộ đệm cấp một | `flush` và `clear`, `persistFlushFind` |
| Test xanh, production ném `LazyInitializationException` | Giao dịch của test che lỗi | `Propagation.NOT_SUPPORTED` cho test tầng trên |
| Mong `DataIntegrityViolationException`, nhận `ConstraintViolationException` | Gây lỗi qua `TestEntityManager` | Gây lỗi qua repository |
| Test dùng `spring.datasource.url` nhưng chạy trên H2 lạ | CSDL nhúng thay thế | `@AutoConfigureTestDatabase(replace = NONE)` |
| Native query chạy trên H2, lỗi trên PostgreSQL | Khác cú pháp | Test trên CSDL thật trong container |

---

## 5.4 Cách chạy

```powershell
mvn test -Dtest="*RepositoryTest"
```

Chạy một test:

```powershell
mvn test -Dtest="CustomerRepositoryTest#rejectsDuplicateEmail"
```

---

## 5.5 Bài tập

1. **Lát cắt:** in số bean và URL của `DataSource` trong `@DataJpaTest` và `@SpringBootTest`. So sánh.
2. **Rollback:** viết hai test, test đầu thêm dữ liệu, test sau đếm. Giải thích kết quả.
3. **Bộ đệm:** viết test lưu rồi `findById`, đếm câu SQL. Sửa bằng `flush` và `clear`.
4. **Quên ánh xạ:** đánh dấu một trường `@Transient` rồi chạy test ở bài 3 trước và sau khi sửa.
5. **Ràng buộc:** viết test email trùng xanh sai, rồi sửa cho đỏ đúng.
6. **Nạp lười:** viết hai test cho `getItems().size()`, có và không có giao dịch của test.
7. **Ngoại lệ:** khẳng định `DataIntegrityViolationException` bằng `saveAndFlush`, và chỉ ra vì sao `tem.flush()` cho ngoại lệ khác.
8. **Truy vấn tự viết:** test một `@Query` với dữ liệu rỗng, một phần tử, và chuỗi chứa `%`.
9. **Số câu SQL:** viết `OrderListQueryCountTest` khẳng định không quá 2 câu, xem nó đỏ khi bỏ `join fetch`.
10. **Tìm lỗi:** đoạn test dưới đây có đúng năm lỗi. Tìm và sửa cả năm.

```java
@DataJpaTest
class Ex10BrokenRepositoryTest {
    @Autowired CustomerRepository customers;
    @Autowired OrderRepository orders;
    @Autowired TestEntityManager tem;
    @Autowired CustomerService customerService;

    @Test
    void savesCustomer() {
        Customer c = customers.save(new Customer("x@example.com", "X"));
        assertThat(customers.findById(c.getId()).orElseThrow().getEmail()).isEqualTo("x@example.com");
    }

    @Test
    void rejectsDuplicateEmailOnUpdate() {
        Customer b = customers.findById(2L).orElseThrow();
        b.setEmail("an@example.com");
        assertThatThrownBy(() -> tem.flush()).isInstanceOf(DataIntegrityViolationException.class);
    }

    @Test
    void controllerCanReadItems() {
        Order o = orders.findById(1L).orElseThrow();
        assertThat(o.getItems()).hasSize(2);
    }

    @Test
    void countsAfterInsert() {
        customers.save(new Customer("y@example.com", "Y"));
        assertThat(customers.count()).isEqualTo(3);
    }
}
```

Gợi ý: service không được nạp, đọc lại từ bộ đệm cấp một, `TestEntityManager` không dịch ngoại lệ, giao dịch của test che nạp lười, test phụ thuộc số dòng của `data.sql`.

---

## 5.6 Tự kiểm tra

Sau khi hoàn thành, bạn nên tự trả lời được mà không cần xem tài liệu:

- `@DataJpaTest` nạp gì, dùng CSDL nào, giao dịch và rollback hoạt động ra sao.
- Vì sao lưu rồi đọc lại không chạm CSDL và cách sửa.
- Ba loại test xanh sai: thiếu flush, nạp lười bị che, ngoại lệ không được dịch.
- Khi nào dùng H2, khi nào dùng CSDL thật trong container.
- `@DataJpaTest` khác `@SpringBootTest` thế nào.
- Cách viết test khẳng định số câu SQL.
