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

Đặt code của phần này trong package `com.backend.springjdbc.tx`.

```text
src/main/java/com/backend/springjdbc/
└── tx/
    ├── theory/
    │   ├── exception/
    │   │   ├── OutOfStockException.java
    │   │   └── PaymentDeclinedException.java
    │   ├── OrderService.java
    │   ├── AuditService.java
    │   ├── RollbackRulesDemo.java
    │   └── ProxyPitfallsDemo.java
    └── exercises/
        ├── Ex01...java
        └── Ex10BrokenOrderService.java
src/test/java/com/backend/springjdbc/tx/
├── OrderServiceTest.java
└── PropagationTest.java
```

Quy tắc đặt tên và tổ chức:

- `@Transactional` đặt trên method `public` của lớp `...Service`. Repository không có `@Transactional`.
- Ngoại lệ nghiệp vụ kế thừa `RuntimeException` để luôn gây rollback, trừ khi có lý do rõ ràng.
- Mọi lớp demo in trạng thái giao dịch bằng `TransactionSynchronizationManager.isActualTransactionActive()` để tự kiểm chứng.

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `OrderService.java` | Ghi chú 1, 2 | `placeOrder` trừ tồn kho, tạo đơn, tạo dòng chi tiết trong một giao dịch, ném `OutOfStockException` khi thiếu hàng |
| `AuditService.java` | Ghi chú 4 | `log` với `REQUIRES_NEW`, `tryReserve` với `NESTED` |
| `RollbackRulesDemo.java` | Ghi chú 2 | Runtime, checked, `rollbackFor`, bắt ngoại lệ của method bên trong |
| `ProxyPitfallsDemo.java` | Ghi chú 3 | Gọi trong cùng lớp, method `private`, `readOnly` có ghi, `timeout` |
| `OrderServiceTest.java` | Ghi chú 1, 2 | Đặt hàng thành công, thiếu hàng ở sản phẩm thứ hai thì tồn kho sản phẩm thứ nhất không đổi |
| `PropagationTest.java` | Ghi chú 4 | Audit còn khi đơn hàng lỗi, pool 1 kết nối với `REQUIRES_NEW` |

Gợi ý khi viết:

- Test giao dịch **không** được đánh dấu `@Transactional` ở lớp test, vì khi đó test tự mở một giao dịch bao ngoài và mọi kết quả đều khác. Phần 06 giải thích kỹ.
- Kiểm tra kết quả bằng cách đếm dòng sau khi method trả về hoặc ném lỗi.

---

## 5.3 Lỗi thường gặp khi chạy

| Thông báo hoặc hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| Ném lỗi nhưng dữ liệu vẫn được lưu | Không có giao dịch, hoặc ngoại lệ là checked | Thêm `@Transactional`, dùng runtime exception hoặc `rollbackFor` |
| Có `@Transactional` mà log không có `Creating new transaction` | Gọi trong cùng lớp, method `private`, hoặc lớp không phải bean | Ghi chú 3 |
| `UnexpectedRollbackException: Transaction rolled back because it has been marked as rollback-only` | Bắt ngoại lệ của một method `REQUIRED` bên trong | Ghi chú 2 mục 2.5 |
| `CannotCreateTransactionException: Could not open JDBC Connection for transaction` dưới tải | `REQUIRES_NEW` cần thêm kết nối, pool cạn | Ghi chú 4 mục 4.4 |
| `TransactionTimedOutException: Transaction timed out` | Giao dịch quá `timeout` | Rút ngắn công việc trong giao dịch |
| `IllegalTransactionStateException: No existing transaction found for transaction marked with propagation 'mandatory'` | Gọi method `MANDATORY` ngoài giao dịch | Gọi từ method có giao dịch |
| Method `readOnly` ghi được trên H2 nhưng lỗi trên PostgreSQL | H2 bỏ qua gợi ý chỉ đọc | Không ghi trong method chỉ đọc |
| Một phần dữ liệu không bị rollback | Dùng `dataSource.getConnection()` trực tiếp | Đi qua `JdbcClient`, `JdbcTemplate` |

---

## 5.4 Cách chạy

Bật log giao dịch trong `application.properties` khi làm phần này:

```properties
logging.level.org.springframework.jdbc.support.JdbcTransactionManager=DEBUG
```

Chạy test:

```powershell
mvn test -Dtest="OrderServiceTest,PropagationTest"
```

Test cần pool nhỏ đặt thuộc tính ngay trên lớp test:

```java
@SpringBootTest(properties = {
        "spring.datasource.hikari.maximum-pool-size=1",
        "spring.datasource.hikari.connection-timeout=500"})
```

---

## 5.5 Bài tập

1. **Có và không có giao dịch:** viết method thêm hai khách hàng rồi ném lỗi, chạy với và không có `@Transactional`. Đếm dòng còn lại và chép log.
2. **Đặt hàng:** viết `placeOrder(customerId, Map<productId, qty>)`. Test trường hợp sản phẩm thứ hai không đủ hàng: tồn kho sản phẩm thứ nhất, số đơn hàng, số dòng chi tiết phải không đổi.
3. **Checked exception:** tạo `PaymentDeclinedException extends Exception`. Chứng minh nó commit theo mặc định, rồi sửa bằng hai cách khác nhau.
4. **UnexpectedRollbackException:** tái hiện lỗi ở mục 2.5 của ghi chú 2. Sửa theo hai ý định khác nhau: cả nghiệp vụ thất bại, và chỉ phần bên trong thất bại.
5. **Gọi trong cùng lớp:** tái hiện bẫy ở mục 3.1 của ghi chú 3, in trạng thái giao dịch, rồi sửa bằng cách tách bean và bằng `TransactionTemplate`.
6. **readOnly:** viết test chứng minh H2 cho ghi trong giao dịch chỉ đọc. Ghi lại vì sao test này không bảo vệ được bạn trên PostgreSQL.
7. **Audit với REQUIRES_NEW:** ghi audit mỗi lần đặt hàng, kể cả khi đặt hàng thất bại. Test cả hai nhánh.
8. **Cạn pool:** tái hiện thí nghiệm pool 1 kết nối ở mục 4.4 của ghi chú 4. Tính số kết nối tối thiểu cho 20 yêu cầu đồng thời.
9. **NESTED:** viết `tryReserve` dùng `NESTED`. Đặt hàng nhiều sản phẩm, sản phẩm nào thiếu hàng thì bỏ qua, còn lại vẫn đặt thành công.
10. **Tìm lỗi:** service dưới đây có đúng năm lỗi. Tìm và sửa cả năm.

```java
@Service
public class Ex10BrokenOrderService {
    private final JdbcClient db;
    private final AuditService audit;

    public Ex10BrokenOrderService(JdbcClient db, AuditService audit) {
        this.db = db;
        this.audit = audit;
    }

    public void placeOrders(List<Long> productIds) {
        for (Long id : productIds) {
            placeOne(id);
        }
    }

    @Transactional
    private void placeOne(long productId) {
        db.sql("update products set stock = stock - 1 where id = :id").param("id", productId).update();
        db.sql("insert into orders (customer_id, status) values (1, 'NEW')").update();
    }

    @Transactional
    public void pay(long orderId) throws PaymentDeclinedException {
        db.sql("update orders set status = 'PAID' where id = :id").param("id", orderId).update();
        if (orderId % 2 == 0) {
            throw new PaymentDeclinedException();
        }
    }

    @Transactional
    public void cancel(long orderId) {
        db.sql("update orders set status = 'CANCELLED' where id = :id").param("id", orderId).update();
        try {
            audit.logRequired("cancel " + orderId);
        } catch (RuntimeException e) {
            // ghi audit lỗi thì bỏ qua
        }
    }

    @Transactional(readOnly = true)
    public int report() {
        db.sql("insert into reports (created_at) values (current_timestamp)").update();
        return db.sql("select count(*) from orders").query(Integer.class).single();
    }
}
```

Gợi ý: method `private` và lời gọi trong cùng lớp, tồn kho có thể âm, checked exception, bắt ngoại lệ của một method `REQUIRED`, ghi trong giao dịch chỉ đọc.

---

## 5.6 Tự kiểm tra

Sau khi hoàn thành, bạn nên tự trả lời được mà không cần xem tài liệu:

- Proxy làm gì khi gọi một method `@Transactional`, và vì sao các lần gọi `JdbcClient` dùng chung một kết nối.
- Cách đọc log của transaction manager.
- Quy tắc rollback mặc định, cách đổi, và nguyên nhân của `UnexpectedRollbackException`.
- Các trường hợp `@Transactional` không có tác dụng và cách phát hiện.
- Ý nghĩa và giới hạn của `readOnly` và `timeout`.
- Khác biệt giữa `REQUIRED`, `REQUIRES_NEW`, `NESTED`, và rủi ro cạn pool của `REQUIRES_NEW`.
- Khi nào dùng `TransactionTemplate`.
