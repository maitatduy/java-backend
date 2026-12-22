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

Phần này chủ yếu là code test, đặt trong `src/test`.

```text
src/test/java/com/backend/springjdbc/
└── testing/
    ├── support/
    │   └── TestData.java
    ├── ProductRepositoryTest.java
    ├── CustomerRepositoryTest.java
    ├── OrderServiceTxTest.java
    ├── TestTransactionPitfallTest.java
    └── exercises/
        ├── Ex01...java
        └── Ex10BrokenRepositoryTest.java
src/test/resources/
└── sql/
    ├── extra-products.sql
    └── cleanup.sql
```

Quy tắc đặt tên và tổ chức:

- Tên test mô tả hành vi: `findById_returnsEmpty_whenMissing`.
- Test repository dùng `@JdbcTest` và `@Import` đúng repository đó.
- Test giao dịch của service đặt trong lớp riêng, có giao dịch test tắt.

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `TestData.java` | Ghi chú 2 | Method dựng khách hàng, sản phẩm, đơn hàng, trả id |
| `ProductRepositoryTest.java` | Ghi chú 1, 2 | `findById` có và không có, phân trang keyset đi hết không trùng, khóa lạc quan |
| `CustomerRepositoryTest.java` | Ghi chú 1 | Trùng email ném `EmailAlreadyUsedException`, tên tiếng Việt tìm được |
| `OrderServiceTxTest.java` | Ghi chú 3 | Tắt giao dịch test, thiếu hàng thì tồn kho không đổi, dọn bằng `@Sql` |
| `TestTransactionPitfallTest.java` | Ghi chú 3 | Cùng một test, có và không có giao dịch test, kết quả khác nhau |
| `cleanup.sql` | Ghi chú 2 | Xóa dữ liệu test thêm vào, chạy pha `AFTER_TEST_METHOD` |

Gợi ý khi viết:

- Dùng AssertJ: `assertThat(optional).isEmpty()`, `assertThatThrownBy(...).isInstanceOf(...)`.
- Khi nghi ngờ, in `TransactionSynchronizationManager.isActualTransactionActive()` bên trong service.

---

## 5.3 Lỗi thường gặp khi chạy

| Thông báo hoặc hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `No qualifying bean of type '...Repository'` | `@JdbcTest` không quét `@Repository` | `@Import(...Repository.class)` |
| `Failed to replace DataSource with an embedded database for tests` | Không có H2 hoặc CSDL nhúng trên classpath | Thêm H2 phạm vi `test`, hoặc `replace = NONE` |
| Test rollback của service thấy dữ liệu còn | Giao dịch của test bao ngoài | Ghi chú 3 mục 3.2 |
| Test qua, chạy thật thì method không có giao dịch | Giao dịch của test che lỗi | Ghi chú 3 mục 3.3 |
| Chạy riêng thì qua, chạy cả bộ thì lỗi | `@Commit`, hoặc test tắt giao dịch không dọn dữ liệu | Ghi chú 2 mục 2.4 |
| `NoTransactionException: No transaction aspect-managed TransactionStatus in scope` | Gọi `TransactionAspectSupport.currentTransactionStatus()` trong test | Dùng `TestTransaction` |
| Bộ test chậm dần | Nhiều cấu hình context khác nhau, `@DirtiesContext` | Ghi chú 4 mục 4.5 |

---

## 5.4 Cách chạy

```powershell
mvn test
mvn test -Dtest="ProductRepositoryTest"
mvn test -Dtest="ProductRepositoryTest#findById_returnsEmpty_whenMissing"
```

Đếm số lần khởi động context trong log:

```powershell
mvn test | Select-String "Started .* in"
```

---

## 5.5 Bài tập

1. **Lát cắt:** viết một test `@JdbcTest` và một test `@SpringBootTest`, in số bean và trạng thái giao dịch của mỗi cái.
2. **Repository:** test đầy đủ `ProductRepository`: tìm thấy, không tìm thấy, thêm và lấy id, `decreaseStock` đủ và thiếu hàng.
3. **@Sql:** viết một test dùng `@Sql` thêm 2 sản phẩm và một test ngay sau đó chứng minh chúng đã bị rollback.
4. **TestData:** viết lớp dựng dữ liệu và viết lại bài 3 bằng nó.
5. **@Commit:** tái hiện lỗi ở ghi chú 2 mục 2.4, rồi sửa bằng `@Sql` pha `AFTER_TEST_METHOD`.
6. **Che rollback:** tái hiện ghi chú 3 mục 3.2, rồi sửa bằng cách tắt giao dịch test.
7. **Che gọi trong cùng lớp:** tái hiện ghi chú 3 mục 3.3 và viết một test phát hiện được lỗi đó.
8. **Bộ nhớ đệm context:** viết ba lớp test sao cho chỉ có một lần khởi động context. Thêm một `@Import` khác vào một lớp và đếm lại.
9. **Khác biệt H2:** chọn hai khác biệt trong ghi chú 4 mục 4.3, viết test qua trên H2 và ghi lại vì sao nó có thể lỗi trên CSDL thật.
10. **Tìm lỗi:** lớp test dưới đây có đúng năm lỗi. Tìm và sửa cả năm.

```java
@JdbcTest
class Ex10BrokenRepositoryTest {
    @Autowired ProductRepository repo;
    @Autowired OrderService service;
    @Autowired JdbcClient db;

    @Test
    @Commit
    void insert_returnsId() {
        long id = repo.insert(new NewProduct("Tai nghe", new BigDecimal("900000"), 7));
        assertThat(id).isEqualTo(4);
    }

    @Test
    void placeOrder_rollsBack_whenOutOfStock() {
        assertThatThrownBy(() -> service.placeOrder(1, Map.of(1L, 1, 3L, 99)));
        long stock = db.sql("select stock from products where id = 1").query(Long.class).single();
        assertThat(stock).isEqualTo(10);
    }

    @Test
    void findById_mapsName() {
        JdbcTemplate mock = Mockito.mock(JdbcTemplate.class);
        when(mock.queryForObject(anyString(), eq(String.class), eq(2L))).thenReturn("Chuột");
        assertThat(mock.queryForObject("select name from products where id = ?", String.class, 2L)).isEqualTo("Chuột");
    }
}
```

Gợi ý: thiếu `@Import`, `@Commit` làm bẩn test khác, khẳng định id tự sinh, giao dịch của test che rollback của service, giả lập thay vì chạy SQL thật.

---

## 5.6 Tự kiểm tra

Sau khi hoàn thành, bạn nên tự trả lời được mà không cần xem tài liệu:

- `@JdbcTest` gồm gì, thay CSDL thế nào, và khác `@SpringBootTest` ra sao.
- Bộ nhớ đệm context hoạt động thế nào và điều gì phá nó.
- Cách dùng `@Sql`, các pha chạy, và vì sao tránh `@Commit`.
- Vì sao giao dịch của test che lỗi rollback và lỗi gọi trong cùng lớp, và cách tắt nó.
- Test gì ở repository, gì ở service, và vì sao không giả lập `JdbcTemplate`.
- H2 khác CSDL thật ở đâu và Testcontainers giải quyết thế nào.
