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

Đặt code của phần này trong package `com.backend.springdatajpa.queries`.

```text
src/main/java/com/backend/springdatajpa/
├── repo/
│   └── ProductRepository.java
└── queries/
    ├── dto/
    │   ├── ProductSummary.java
    │   └── ProductNameOnly.java
    ├── theory/
    │   ├── DerivedQueryDemo.java
    │   ├── JpqlDemo.java
    │   ├── ProjectionDemo.java
    │   └── PagingDemo.java
    └── exercises/
        ├── Ex01...java
        └── Ex10BrokenProductRepository.java
```

Quy tắc đặt tên và tổ chức:

- Mọi truy vấn của một entity nằm trong repository của entity đó.
- Projection dạng record nằm trong `dto`, tên kết thúc bằng `Summary`, `View` hoặc mô tả nội dung.
- Method `@Query` đặt tên theo nghĩa nghiệp vụ, không theo cấu trúc truy vấn.

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `ProductRepository.java` | Ghi chú 1 đến 4 | Năm method từ tên, hai `@Query`, một native, projection, `Page`, `Slice`, `Window`, một `@Modifying` |
| `ProductSummary.java` | Ghi chú 3 | Record `id`, `name`, `price` |
| `DerivedQueryDemo.java` | Ghi chú 1 | In kết quả và câu SQL của từng method |
| `JpqlDemo.java` | Ghi chú 2 | Cùng truy vấn viết bằng JPQL và native |
| `ProjectionDemo.java` | Ghi chú 3 | So sánh cột được `select` giữa entity, interface, record, projection mở |
| `PagingDemo.java` | Ghi chú 4 | Trang đầu, trang cuối, trang quá xa, `Slice`, `Window` |

Gợi ý khi viết:

- Dùng `SqlCapture` để in câu SQL ngay sau mỗi lời gọi.
- Viết một test chỉ khởi động context: mọi lỗi tên method và JPQL sẽ lộ ra ở đó.

---

## 5.3 Lỗi thường gặp khi chạy

| Thông báo hoặc hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `No property 'nam' found for type 'Product'; Did you mean 'name'` | Sai tên thuộc tính trong tên method hoặc `Sort` | Sửa tên theo gợi ý |
| `Could not resolve root entity 'products'` | Dùng tên bảng trong JPQL | Dùng tên entity `Product` |
| `Query did not return a unique result: 2 results were returned` | Kiểu trả về đơn nhưng có nhiều dòng | `findFirstBy`, trả `List`, hoặc thêm `unique` |
| `Expecting a SELECT Query ... but found ... SqmUpdateStatement` | Thiếu `@Modifying` | Thêm `@Modifying` |
| Đọc lại sau `update` hàng loạt vẫn thấy giá trị cũ | Persistence context giữ đối tượng cũ | `clearAutomatically = true` |
| Hai người sửa, không ai gặp xung đột | `update` hàng loạt không tăng `version` | Tăng `version` trong câu `update` |
| `Referential integrity constraint violation` khi `deleteBy` | Dòng đang được tham chiếu | Xử lý quan hệ trước khi xóa |
| Tìm `%` trả mọi dòng ở truy vấn native | Không thoát ký tự `LIKE` | Tự thoát như Module 14, hoặc dùng `Containing` |

---

## 5.4 Cách chạy

```powershell
mvn test -Dtest="DerivedQueryDemoTest,ProjectionDemoTest,PagingDemoTest"
```

Thuộc tính gợi ý:

```properties
logging.level.org.hibernate.SQL=DEBUG
logging.level.org.hibernate.orm.jdbc.bind=TRACE
```

---

## 5.5 Bài tập

1. **Từ tên method:** viết năm method từ tên cho `Product`, đoán câu SQL trước rồi chạy so sánh.
2. **Ký tự đặc biệt:** gọi `findByNameContainingIgnoreCase` với `%`, `_`, `\`. Ghi lại kết quả và câu SQL.
3. **Hai dòng:** tái hiện lỗi `NonUniqueResultException`, sửa bằng hai cách khác nhau.
4. **JPQL và native:** viết truy vấn lấy sản phẩm theo tên danh mục bằng tên method, JPQL và native. So sánh câu SQL.
5. **JPQL sai:** cố ý viết tên bảng trong JPQL và trong native. Ghi lại lỗi nào xuất hiện lúc khởi động, lỗi nào lúc chạy.
6. **Projection:** viết interface projection, record projection, projection mở cho cùng một truy vấn. Đếm số cột mỗi câu `select`.
7. **Page và Slice:** lấy trang đầu, trang cuối, trang quá xa bằng `Page`, đếm số câu SQL mỗi lần. Làm lại với `Slice`.
8. **Window:** đi hết sản phẩm bằng `Window` với cỡ 2, in câu SQL của mỗi cửa sổ.
9. **Cập nhật hàng loạt:** viết `@Modifying` giảm giá 10 phần trăm theo danh mục. Tái hiện dữ liệu cũ, sửa bằng `clearAutomatically`, và tăng `version` trong câu `update`.
10. **Tìm lỗi:** repository dưới đây có đúng năm lỗi. Tìm và sửa cả năm.

```java
public interface Ex10BrokenProductRepository extends JpaRepository<Product, Long> {

    Product findByCategoryName(String categoryName);

    @Query("select p from products p where p.price > :min")
    List<Product> expensive(@Param("min") BigDecimal min);

    @Query("update Product p set p.stock = p.stock - :qty where p.id = :id and p.stock >= :qty")
    int decreaseStock(@Param("id") Long id, @Param("qty") int qty);

    @Query(value = "select * from products where name like concat('%', :q, '%')", nativeQuery = true)
    List<Product> search(@Param("q") String q);

    interface Label {
        @Value("#{target.name + ' ' + target.price}")
        String getText();
    }
    Page<Label> findByStockGreaterThan(int stock, Pageable pageable);
}
```

Gợi ý: kiểu trả về đơn cho nhiều dòng, tên bảng trong JPQL, thiếu `@Modifying`, native không thoát ký tự `LIKE`, projection mở đọc mọi cột.

---

## 5.6 Tự kiểm tra

Sau khi hoàn thành, bạn nên tự trả lời được mà không cần xem tài liệu:

- Tên method được dịch thành câu SQL thế nào, kiểu trả về nào an toàn khi có nhiều dòng.
- JPQL khác SQL ở đâu, lỗi nào bị bắt lúc khởi động, lỗi nào không.
- Các loại projection, loại nào chỉ đọc cột cần thiết.
- `Page`, `Slice`, `Window` sinh những câu SQL nào và hợp với giao diện nào.
- Vì sao cập nhật hàng loạt cần `@Modifying`, không tăng `version`, và để lại dữ liệu cũ trong persistence context.
