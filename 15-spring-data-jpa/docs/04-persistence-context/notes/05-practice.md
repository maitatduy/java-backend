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

Đặt code của phần này trong package `com.backend.springdatajpa.context`.

```text
src/main/java/com/backend/springdatajpa/
└── context/
    ├── theory/
    │   ├── EntityStatesDemo.java
    │   ├── FirstLevelCacheDemo.java
    │   ├── FlushDemo.java
    │   └── LockingDemo.java
    ├── repo/
    │   └── LockingProductRepository.java
    ├── service/
    │   └── PriceService.java
    └── exercises/
        ├── Ex01...java
        └── Ex10BrokenPriceService.java
```

Quy tắc đặt tên và tổ chức:

- Mở giao dịch bằng `@Transactional` ở service, hoặc `TransactionTemplate` trong demo để thấy rõ ranh giới.
- Mọi entity có thể bị sửa đồng thời có `@Version`.
- Bật `logging.level.org.hibernate.SQL=DEBUG` để thấy thời điểm SQL được gửi.

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `EntityStatesDemo.java` | Ghi chú 1 | `em.contains` qua các bước, `detach`, `merge` trả bản sao |
| `FirstLevelCacheDemo.java` | Ghi chú 2 | `findById` hai lần, truy vấn theo tên trả cùng đối tượng |
| `FlushDemo.java` | Ghi chú 3 | Tự flush trước JPQL, `JdbcClient` không thấy, `readOnly` |
| `LockingDemo.java` | Ghi chú 4 | Xung đột `@Version`, hai luồng với `@Lock` |
| `LockingProductRepository.java` | Ghi chú 4 | `findForUpdate` có `@Lock(PESSIMISTIC_WRITE)` |
| `PriceService.java` | Ghi chú 3, 4 | `changePrice(id, price, version)` ném lỗi khi lệch `version` |

Gợi ý khi viết:

- In một dòng đánh dấu trước và sau mỗi thao tác để biết câu SQL thuộc bước nào.
- So sánh đối tượng bằng `==` để kiểm tra bộ đệm cấp một.

---

## 5.3 Lỗi thường gặp khi chạy

| Thông báo hoặc hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| Sửa entity nhưng không có `update` | Đối tượng tách rời, ngoài giao dịch | Sửa trong `@Transactional`, hoặc gọi `save` |
| Sửa sau `save` nhưng không lưu | Sửa đối tượng truyền vào, không phải giá trị `merge` trả về | Dùng giá trị trả về của `save` |
| Sửa trong giao dịch nhưng không lưu, không lỗi | Giao dịch `readOnly` | Bỏ `readOnly` ở method ghi |
| `JdbcClient` đọc ra giá trị cũ trong cùng giao dịch | Thay đổi chưa flush | `entityManager.flush()` trước |
| `findById` trả giá trị cũ | Bộ đệm cấp một | `refresh`, `clear`, giao dịch ngắn |
| `ObjectOptimisticLockingFailureException ... StaleObjectStateException` | Lưu đối tượng có `version` cũ | Đọc lại, trả 409 hoặc thử lại |
| `InvalidDataAccessApiUsageException`, gốc `TransactionRequiredException: Query requires transaction be in progress` | Gọi `findForUpdate` có `@Lock` ngoài giao dịch | Gọi trong `@Transactional` |
| Hết bộ nhớ khi xử lý nhiều dòng | Persistence context giữ mọi entity | Projection, `flush` và `clear` theo lô |

---

## 5.4 Cách chạy

```powershell
mvn test -Dtest="EntityStatesDemoTest,FirstLevelCacheDemoTest,FlushDemoTest,LockingDemoTest"
```

Kiểm tra trạng thái trong test:

```java
assertThat(entityManager.contains(product)).isTrue();
```

---

## 5.5 Bài tập

1. **Trạng thái:** in `em.contains` cho một sản phẩm mới, sau `save`, sau `detach`, sau `merge`.
2. **merge:** chứng minh sửa đối tượng truyền vào `save` sau khi gọi không được lưu, còn sửa giá trị trả về thì được.
3. **Bộ đệm cấp một:** gọi `findById(1L)` ba lần trong và ngoài giao dịch, đếm câu SQL.
4. **Dữ liệu cũ:** sửa giá bằng `JdbcClient` trong giao dịch sau khi đã đọc entity, rồi `findById` lại. Sửa bằng `refresh`.
5. **Dirty checking:** tái hiện ba thí nghiệm ở ghi chú 3 mục 3.2.
6. **Flush:** tái hiện ghi chú 3 mục 3.4 và 3.5, rồi thêm `flush` cho đúng.
7. **readOnly:** viết method service `readOnly` có sửa entity, kiểm tra không có `update`.
8. **Xung đột:** viết `PriceService.changePrice(id, price, version)` ném `ObjectOptimisticLockingFailureException` khi `version` lệch. Viết test hai lần đổi giá cùng `version`.
9. **Khóa bi quan:** hai luồng cùng trừ kho sản phẩm 2 qua `findForUpdate`, kiểm tra kho cuối cùng đúng.
10. **Tìm lỗi:** đoạn code dưới đây có đúng năm lỗi. Tìm và sửa cả năm.

```java
@Service
public class Ex10BrokenPriceService {
    private final ProductRepository products;
    private final LockingProductRepository locking;
    private final JdbcClient db;

    @Transactional(readOnly = true)
    public void changePrice(Long id, BigDecimal price) {
        Product p = products.findById(id).orElseThrow();
        p.setPrice(price);
    }

    public Product rename(Product detached, String name) {
        products.save(detached);
        detached.setName(name);
        return detached;
    }

    @Transactional
    public long stockAfterSale(Long id, int qty) {
        Product p = products.findById(id).orElseThrow();
        p.setStock(p.getStock() - qty);
        return db.sql("select stock from products where id = ?").param(id).query(Long.class).single();
    }

    public void reserve(Long id) {
        Product p = locking.findForUpdate(id).orElseThrow();
        p.setStock(p.getStock() - 1);
    }

    @Transactional
    public void retry(Product stale, BigDecimal price) {
        try { stale.setPrice(price); products.save(stale); }
        catch (ObjectOptimisticLockingFailureException e) { products.save(stale); }
    }
}
```

Gợi ý: sửa trong giao dịch `readOnly`, sửa đối tượng thay vì giá trị trả về của `save`, đọc bằng `JdbcClient` mà chưa flush, `@Lock` không có giao dịch, thử lại bằng đối tượng mang `version` cũ.

---

## 5.6 Tự kiểm tra

Sau khi hoàn thành, bạn nên tự trả lời được mà không cần xem tài liệu:

- Persistence context là gì, sống bao lâu, bốn trạng thái của entity.
- Vì sao `merge` trả bản sao và phải dùng giá trị trả về.
- Bộ đệm cấp một hoạt động thế nào và khi nào nó làm dữ liệu cũ.
- Dirty checking so sánh gì, flush xảy ra khi nào, vì sao `JdbcClient` không thấy thay đổi.
- `readOnly` ảnh hưởng gì đến flush.
- Khóa lạc quan và bi quan khác nhau thế nào, xử lý xung đột ra sao.
