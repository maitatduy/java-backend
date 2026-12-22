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

Đặt code của phần này trong package `com.backend.springjdbc.querying`.

```text
src/main/java/com/backend/springjdbc/
└── querying/
    ├── theory/
    │   ├── model/
    │   │   ├── ProductRow.java
    │   │   ├── Customer.java
    │   │   ├── Item.java
    │   │   └── OrderView.java
    │   ├── ProductQueryRepository.java
    │   ├── CustomerQueryRepository.java
    │   └── OrderQueryRepository.java
    └── exercises/
        ├── Ex01...java
        └── Ex10BrokenOrderRepository.java
src/test/java/com/backend/springjdbc/querying/
├── ProductQueryRepositoryTest.java
└── OrderQueryRepositoryTest.java
```

Quy tắc đặt tên và tổ chức:

- Kiểu trả về là record đặt trong package `model`, tên theo ý nghĩa: `OrderView` cho một cách nhìn đơn hàng, không phải `OrderDto2`.
- Mapper là hằng số `private static final` trong repository dùng nó, viết hoa: `PRODUCT`, `CUSTOMER`.
- Method tìm một đối tượng trả `Optional`, method tìm nhiều trả `List`, không bao giờ trả `null`.

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `model/*` | Ghi chú 2, 3 | Record cho sản phẩm, đơn hàng, dòng chi tiết; một lớp có setter cho `Customer` |
| `ProductQueryRepository.java` | Ghi chú 1, 2, 4 | `count`, `names`, `findById` trả `Optional`, `findAll`, `maxStock` an toàn với tập rỗng |
| `CustomerQueryRepository.java` | Ghi chú 2 | Cùng truy vấn với `BeanPropertyRowMapper` và lambda, để so sánh |
| `OrderQueryRepository.java` | Ghi chú 3, 4 | `findAllWithItems` bằng extractor, `totalStock` bằng `RowCallbackHandler`, `forEachName` bằng stream có đóng |
| `*Test.java` | Mọi ghi chú | Trường hợp có, không có, nhiều dòng, đơn hàng rỗng |

Gợi ý khi viết:

- Bật log `JdbcTemplate` mức `DEBUG` khi chạy test để đếm số câu SQL của mỗi method.
- Viết test cho đơn hàng rỗng trước khi viết extractor.

---

## 5.3 Lỗi thường gặp khi chạy

| Thông báo hoặc hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `Incorrect result size: expected 1, actual 0` | `queryForObject` không có dòng | Trả `Optional`, ghi chú 4 |
| `Incorrect column count: expected 1, actual 2` | Chọn nhiều cột nhưng truyền một kiểu đơn | Dùng `RowMapper` hoặc chọn một cột |
| `NullPointerException ... Integer.intValue()` | `max`, `sum` trên tập rỗng trả `NULL`, gán vào `int` | `coalesce` hoặc nhận `Integer` |
| Thuộc tính `null` dù cột có giá trị | `BeanPropertyRowMapper` với tên cột hoặc bí danh không khớp | Sửa bí danh, hoặc dùng `DataClassRowMapper` |
| `BeanInstantiationException ... wrong number of arguments` | `BeanPropertyRowMapper` với record | `DataClassRowMapper` |
| `Column "price" not found` | `DataClassRowMapper` khi câu SQL thiếu cột | Chọn đủ cột của record |
| Đơn hàng có một `Item` với `productId=0` | Quên `wasNull` trong `LEFT JOIN` | Ghi chú 3 mục 3.3 |
| Số đơn hàng gấp đôi số thật | Dùng `RowMapper` trên câu `JOIN` | `ResultSetExtractor` |
| `Connection is not available` sau vài lần gọi | `queryForStream` không đóng | try-with-resources |
| `Data conversion error converting "JAVA_OBJECT to BIGINT"` | Truyền `List` cho `in (?)` | Phần 02 |

---

## 5.4 Cách chạy

Chạy test của phần này:

```powershell
mvn test -Dtest="*QueryRepositoryTest"
```

Thí nghiệm rò kết nối với pool nhỏ, đặt trong test:

```java
@SpringBootTest(properties = {
        "spring.datasource.hikari.maximum-pool-size=1",
        "spring.datasource.hikari.connection-timeout=300"})
```

Xem câu SQL của mỗi test:

```powershell
mvn test "-Dlogging.level.org.springframework.jdbc.core.JdbcTemplate=DEBUG"
```

---

## 5.5 Bài tập

1. **Chọn method:** viết bốn method đếm sản phẩm, lấy tên mọi sản phẩm, lấy một sản phẩm đầy đủ theo id, lấy mọi sản phẩm đầy đủ. Giải thích lựa chọn method cho từng cái.
2. **Ba cách đọc một dòng:** viết `findById` bằng `queryForObject` bắt ngoại lệ, bằng `stream().findFirst()`, bằng `DataAccessUtils.optionalResult`. Viết test cho 0, 1 và 2 dòng với mỗi cách.
3. **Map và record:** đọc khách hàng bằng `queryForList` dạng Map rồi bằng record. Đổi tên một cột trong SQL và xem bản nào báo lỗi khi biên dịch, bản nào khi chạy, bản nào không báo.
4. **Bẫy bí danh:** dùng `BeanPropertyRowMapper` với bí danh sai. Viết test phát hiện lỗi bằng `setCheckFullyPopulated` và bằng cách chuyển sang `DataClassRowMapper`.
5. **NULL trong mapper:** thêm cột `discount INT` cho phép `NULL`. Viết mapper phân biệt `0` và `NULL`.
6. **Gom đơn hàng:** viết `findAllWithItems` bằng `ResultSetExtractor`. Test với đơn không có chi tiết, một chi tiết, nhiều chi tiết.
7. **Hai truy vấn:** viết lại bài 6 bằng hai truy vấn, đơn hàng rồi `where order_id in (...)`. So sánh số câu SQL trong log với cách N+1.
8. **Tổng an toàn:** viết `maxStock(BigDecimal minPrice)` trả `0` khi không có sản phẩm nào, bằng hai cách sửa ở mục 4.3 của ghi chú 4.
9. **Stream:** viết `exportNames(Consumer<String>)` dùng `queryForStream` có đóng. Viết test với pool 1 kết nối chứng minh gọi hai lần liên tiếp không bị treo.
10. **Tìm lỗi:** repository dưới đây có đúng năm lỗi. Tìm và sửa cả năm.

```java
@Repository
public class Ex10BrokenOrderRepository {
    private final JdbcTemplate jdbc;

    public Ex10BrokenOrderRepository(JdbcTemplate jdbc) {
        this.jdbc = jdbc;
    }

    public record ProductRow(Long id, String name, BigDecimal price, int stock) {}

    public ProductRow findProduct(long id) {
        return jdbc.queryForObject("select * from products where id = ?",
                new BeanPropertyRowMapper<>(ProductRow.class), id);
    }

    public List<OrderView> findAllWithItems() {
        String sql = "select o.id, o.status, i.product_id, i.quantity, i.unit_price "
                + "from orders o left join order_items i on i.order_id = o.id";
        return jdbc.query(sql, rs -> {
            Map<Long, OrderView> byId = new LinkedHashMap<>();
            while (rs.next()) {
                OrderView o = byId.computeIfAbsent(rs.getLong("id"), k -> newOrder(k));
                o.items().add(new Item(rs.getLong("product_id"), rs.getInt("quantity"), rs.getBigDecimal("unit_price")));
            }
            return new ArrayList<>(byId.values());
        });
    }

    public Stream<String> statuses() {
        return jdbc.queryForStream("select status from orders", (rs, n) -> rs.getString(1));
    }
}
```

Gợi ý: kiểu mapper cho record, đơn hàng không tìm thấy, thứ tự kết quả, đơn hàng không có dòng chi tiết, tài nguyên của stream.

---

## 5.6 Tự kiểm tra

Sau khi hoàn thành, bạn nên tự trả lời được mà không cần xem tài liệu:

- Chọn method đọc dữ liệu dựa trên số dòng và số cột của kết quả.
- Các kiểu `RowMapper`, khi nào mỗi kiểu im lặng và khi nào báo lỗi.
- Khác biệt giữa `RowMapper`, `ResultSetExtractor`, `RowCallbackHandler`.
- Cách gom kết quả `JOIN` thành cây đối tượng và xử lý `LEFT JOIN` không có dòng con.
- Cách trả `Optional`, xử lý `NULL` từ hàm gộp, và bẫy unboxing.
- Vì sao `queryForStream` phải được đóng và cách chứng minh rò kết nối.
