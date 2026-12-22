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

Đặt code của phần này trong package `com.backend.springdatajpa.performance`.

```text
src/main/java/com/backend/springdatajpa/
├── support/
│   └── SqlCapture.java
└── performance/
    ├── repo/
    │   └── OrderQueryRepository.java
    ├── dto/
    │   └── OrderRow.java
    ├── service/
    │   ├── OrderListService.java
    │   └── TagImportService.java
    └── exercises/
        ├── Ex01...java
        └── Ex10BrokenOrderListService.java
```

Quy tắc đặt tên và tổ chức:

- Mọi test về hiệu năng khẳng định **số câu SQL**, không khẳng định thời gian chạy.
- Truy vấn có fetch đặt tên rõ: `findWithCustomer`, `findWithItems`.
- Bật `default_batch_fetch_size` trong `application.properties`.

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `SqlCapture.java` | Ghi chú 1 | `StatementInspector` lưu câu SQL vào danh sách, có `clear` và `all` |
| `OrderQueryRepository.java` | Ghi chú 2 | `join fetch` cho khách hàng, `@EntityGraph` cho dòng chi tiết |
| `OrderRow.java` | Ghi chú 3 | Record cho màn hình danh sách |
| `OrderListService.java` | Ghi chú 1 đến 3 | Danh sách có phân trang, không N+1, không cắt trong bộ nhớ |
| `TagImportService.java` | Ghi chú 4 | Nhập nhiều dòng với `flush` và `clear` theo lô |

Gợi ý khi viết:

- Viết test N+1 **trước** khi sửa, xem nó đỏ, rồi sửa cho xanh.
- Thêm dữ liệu thử đủ nhiều để N+1 lộ ra, ít nhất 10 dòng cha.

---

## 5.3 Lỗi thường gặp khi chạy

| Thông báo hoặc hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| Hàng trăm câu `select ... where id=?` giống nhau | N+1 | `join fetch`, `@EntityGraph`, batch fetch |
| `HHH90003004: firstResult/maxResults specified with collection fetch; applying in memory` | Phân trang kèm fetch collection | Phân trang cha, nạp con theo lô |
| `MultipleBagFetchException: cannot simultaneously fetch multiple bags` | Fetch hai `List` cùng lúc | Fetch một, nạp cái còn lại theo lô |
| Mỗi đơn hàng lặp nhiều lần trong kết quả | Hibernate 5 không tự loại trùng | `select distinct`, hoặc nâng lên Hibernate 6 |
| `join` nhưng vẫn N+1 | Dùng `join` thay vì `join fetch` | Thêm `fetch` |
| Bật `batch_size` nhưng `JDBC batches` vẫn là 0 | Khóa `IDENTITY` | `SEQUENCE`, hoặc `JdbcTemplate.batchUpdate` |
| Nhập dữ liệu chậm dần rồi hết bộ nhớ | Persistence context phình to | `flush` và `clear` theo lô |

---

## 5.4 Cách chạy

```powershell
mvn test -Dtest="OrderListServiceTest,TagImportServiceTest"
```

Bật thống kê để đọc số lô:

```properties
spring.jpa.properties.hibernate.generate_statistics=true
logging.level.org.hibernate.engine.internal.StatisticalLoggingSessionEventListener=INFO
```

---

## 5.5 Bài tập

1. **Đo N+1:** thêm 10 khách hàng, mỗi khách một đơn hàng. Đếm câu SQL khi in tên khách của mọi đơn.
2. **Test bắt N+1:** viết test khẳng định danh sách đơn hàng dùng không quá 2 câu SQL. Xem nó đỏ.
3. **join fetch:** sửa bài 2 bằng `join fetch`. Xem test xanh.
4. **EntityGraph:** viết `findByStatus` nạp cả khách và dòng chi tiết. Đếm câu SQL và số đơn hàng.
5. **Phân trang sai:** tái hiện cảnh báo `HHH90003004`. Đọc câu SQL, chỉ ra vì sao không có `offset`.
6. **Phân trang đúng:** phân trang đơn hàng, nạp dòng chi tiết bằng batch fetch. Đếm câu SQL.
7. **Batch fetch:** so sánh số câu với kích thước lô 4, 16, 100 cho 12 đơn hàng.
8. **Projection:** viết `OrderRow` gồm mã đơn, tên khách, tổng tiền, có phân trang, một câu SQL.
9. **Ghi theo lô:** lưu 1 000 dòng bằng `IDENTITY` và `SEQUENCE`, đọc dòng `JDBC batches` của thống kê.
10. **Tìm lỗi:** đoạn code dưới đây có đúng năm lỗi. Tìm và sửa cả năm.

```java
public interface Ex10OrderRepository extends JpaRepository<Order, Long> {
    @Query("select o from Order o join o.customer")
    List<Order> findAllWithCustomer();

    @Query(value = "select o from Order o join fetch o.items",
           countQuery = "select count(o) from Order o")
    Page<Order> page(Pageable p);
}

@Service
public class Ex10BrokenOrderListService {
    private final Ex10OrderRepository orders;
    private final TagRepository tags;

    @Transactional(readOnly = true)
    public List<String> names() {
        return orders.findAllWithCustomer().stream()
                .map(o -> o.getCustomer().getFullName()).toList();
    }

    @Transactional(readOnly = true)
    public Page<Order> firstPage() {
        return orders.page(PageRequest.of(0, 20));
    }

    @Transactional
    public void importTags(List<String> names) {
        for (String n : names) tags.save(new Tag(n));
    }
}
```

Biết rằng `Tag` dùng `@GeneratedValue(strategy = GenerationType.IDENTITY)` và `jdbc.batch_size` chưa được đặt.

Gợi ý: `join` thay vì `join fetch`, phân trang kèm fetch collection, trả entity ra ngoài thay vì projection, khóa `IDENTITY` không gom lô, không bật `batch_size` và không `flush`, `clear` theo lô.

---

## 5.6 Tự kiểm tra

Sau khi hoàn thành, bạn nên tự trả lời được mà không cần xem tài liệu:

- N+1 là gì, đo bằng cách nào, vì sao `EAGER` không sửa được.
- `join fetch` và `@EntityGraph` sinh câu SQL thế nào, khác `join` ra sao.
- Vì sao phân trang kèm fetch collection cắt trong bộ nhớ và cách sửa.
- Batch fetch hoạt động thế nào, khi nào chọn nó thay cho fetch join.
- Điều kiện để Hibernate gửi `insert` theo lô, vì sao `IDENTITY` không được.
- Khi nào dùng projection hoặc SQL thuần thay cho entity.
