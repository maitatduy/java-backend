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

Đặt code của phần này trong package `com.backend.springdatajpa.mapping`.

```text
src/main/java/com/backend/springdatajpa/
├── config/
│   └── AuditingConfig.java
├── domain/
│   ├── BaseEntity.java
│   ├── Address.java
│   ├── OrderStatus.java
│   └── OrderStatusConverter.java
└── mapping/
    ├── theory/
    │   ├── TypeMappingDemo.java
    │   ├── EnumDemo.java
    │   └── EqualityDemo.java
    └── exercises/
        ├── Ex01...java
        └── Ex10BrokenCustomer.java
```

Quy tắc đặt tên và tổ chức:

- Embeddable và converter nằm cạnh entity trong `domain`.
- `BaseEntity` là `@MappedSuperclass` chứa `id`, `version` và các trường auditing.
- Cấu hình auditing tách riêng trong `config`.

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `BaseEntity.java` | Ghi chú 3, 4 | `@MappedSuperclass`, `@EntityListeners`, bốn trường auditing, `equals` và `hashCode` an toàn |
| `Address.java` | Ghi chú 3 | `@Embeddable` với `street`, `city`, constructor rỗng `protected` |
| `OrderStatus.java`, `OrderStatusConverter.java` | Ghi chú 2 | Enum có mã, converter `autoApply` |
| `AuditingConfig.java` | Ghi chú 3 | `@EnableJpaAuditing` và bean `AuditorAware` |
| `TypeMappingDemo.java` | Ghi chú 1 | In DDL, đọc giá trị thô bằng `JdbcClient` |
| `EnumDemo.java` | Ghi chú 2 | Tái hiện lỗi thêm giá trị vào giữa enum |
| `EqualityDemo.java` | Ghi chú 4 | Thí nghiệm `HashSet` với hai cách viết `equals` |

Gợi ý khi viết:

- Đọc giá trị thô trong CSDL bằng `JdbcClient` để thấy đúng thứ được lưu, không qua entity.
- Ứng dụng thí nghiệm riêng với `spring.sql.init.mode=never` giúp không đụng dữ liệu mẫu.

---

## 5.3 Lỗi thường gặp khi chạy

| Thông báo hoặc hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| Ưu tiên cao thành trung bình sau khi sửa enum | Enum lưu `ORDINAL`, thêm giá trị vào giữa | `@Enumerated(EnumType.STRING)` hoặc converter có mã |
| `reference to Id is ambiguous` | Import dấu sao từ hai package có `@Id` | Import tường minh |
| Các trường `@CreatedDate`, `@CreatedBy` luôn `null` | Thiếu `@EnableJpaAuditing` hoặc `@EntityListeners` | Ghi chú 3 mục 3.5 |
| `NullPointerException` khi đọc `billingAddress.city` | Embeddable toàn `null` đọc ra `null` | Kiểm tra `null` |
| Entity mới thêm vào `HashSet` rồi không tìm thấy | `hashCode` dựa trên `id` tự sinh | Ghi chú 4 mục 4.5 |
| Giờ lệch giữa hai máy chủ | `LocalDateTime` không có múi giờ | `Instant` hoặc `hibernate.jdbc.time_zone` |
| Tên cột khác khi đưa entity sang dự án Hibernate thuần | Chiến lược đặt tên khác nhau | Khai báo `@Column(name = ...)` tường minh |

---

## 5.4 Cách chạy

```powershell
mvn test -Dtest="TypeMappingDemoTest,EnumDemoTest,EqualityDemoTest"
```

Xem DDL trong log:

```properties
logging.level.org.hibernate.SQL=DEBUG
```

Xem cấu trúc bảng thật trên H2:

```sql
select column_name, data_type from information_schema.columns where table_name = 'TICKETS';
```

---

## 5.5 Bài tập

1. **Kiểu dữ liệu:** tạo entity có đủ các kiểu ở ghi chú 1 mục 1.2, đọc DDL và điền bảng đối chiếu của riêng bạn.
2. **Độ dài và độ chính xác:** sửa các giá trị mặc định `varchar(255)` và `numeric(38,2)` cho hợp với nghiệp vụ.
3. **Enum ORDINAL:** tái hiện lỗi thêm `MEDIUM` vào giữa enum, ghi lại dữ liệu trước và sau.
4. **Converter có mã:** viết `OrderStatus` có mã một ký tự và converter `autoApply`. Kiểm tra cột chứa `N`, `P`.
5. **Address:** dùng `Address` cho cả `Customer` và `Shop`. Shop có hai địa chỉ.
6. **Auditing:** thêm `BaseEntity` với bốn trường auditing. Test người tạo và người sửa khác nhau.
7. **Thiếu một mảnh:** bỏ lần lượt `@EnableJpaAuditing`, `@EntityListeners`, bean `AuditorAware`. Ghi lại hiện tượng mỗi lần.
8. **Sequence:** dùng `SEQUENCE` với `allocationSize = 50`, lưu 120 dòng, đếm số lần hỏi sequence bằng `SqlCapture`.
9. **equals và hashCode:** tái hiện thí nghiệm `HashSet` với ba cách: không ghi đè, dựa trên `id`, cách an toàn.
10. **Tìm lỗi:** entity dưới đây có đúng năm lỗi. Tìm và sửa cả năm.

```java
import jakarta.persistence.*;
import org.springframework.data.annotation.*;

@Entity
@Table(name = "customers")
public class Ex10BrokenCustomer {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(unique = true)
    private String email;

    private CustomerTier tier;

    @CreatedDate
    private LocalDateTime createdAt;

    @Override public boolean equals(Object o) { return o instanceof Ex10BrokenCustomer c && Objects.equals(id, c.id); }
    @Override public int hashCode() { return Objects.hash(id); }

    protected Ex10BrokenCustomer() {}
}
```

Gợi ý: hai package có `@Id`, enum lưu `ORDINAL`, thiếu `@EntityListeners` cho auditing, `hashCode` dựa trên `id` tự sinh, email dài mặc định 255 và không `nullable = false`.

---

## 5.6 Tự kiểm tra

Sau khi hoàn thành, bạn nên tự trả lời được mà không cần xem tài liệu:

- Tên cột được sinh thế nào, kiểu Java nào thành kiểu SQL nào, mặc định nào cần sửa.
- Vì sao `ORDINAL` nguy hiểm, `STRING` có điểm yếu gì, converter có mã giải quyết ra sao.
- Cách dùng `@Embeddable` và `@AttributeOverride`, embeddable toàn `null` đọc ra gì.
- Ba điều cần có cho auditing của Spring Data.
- Sequence với `allocationSize` giảm số lần hỏi CSDL thế nào, vì sao `IDENTITY` không ghi theo lô.
- Vì sao `hashCode` dựa trên `id` tự sinh làm lạc entity trong `HashSet`, và cách viết an toàn.
