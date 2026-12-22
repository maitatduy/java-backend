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

Project của module có package gốc `com.backend.springdatajpa`.

```text
src/main/java/com/backend/springdatajpa/
├── SpringDataJpaApplication.java
├── domain/
│   ├── Category.java
│   ├── Product.java
│   ├── Customer.java
│   ├── Order.java
│   ├── OrderItem.java
│   └── OrderStatus.java
├── repo/
│   ├── ProductRepository.java
│   └── CustomerRepository.java
├── support/
│   └── SqlCapture.java
└── intro/
    ├── theory/
    │   └── RepositoryTour.java
    └── exercises/
        ├── Ex01...java
        └── Ex10BrokenProduct.java
src/main/resources/
├── application.properties
└── data.sql
```

Quy tắc đặt tên và tổ chức:

- Entity nằm trong `domain`, tên số ít trùng ý nghĩa nghiệp vụ, `@Table` đặt tên bảng số nhiều.
- Repository nằm trong `repo`, tên `<Entity>Repository`, mỗi interface một file. Interface lồng trong lớp khác **không** được Spring Data quét, kết quả thật: `No qualifying bean of type`.
- Dữ liệu mẫu giống phần README, có tiếng Việt.

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `Product.java` | Ghi chú 2 | Khóa `IDENTITY`, `@Column` đủ ràng buộc, `@Version`, constructor `protected` rỗng |
| `Customer.java` | Ghi chú 2 | `full_name`, `created_at` với `updatable = false`, gán bằng `@PrePersist` |
| `application.properties` | Ghi chú 3 | `defer-datasource-initialization`, `encoding`, logger SQL |
| `SqlCapture.java` | Ghi chú 3 | `StatementInspector` ghi lại câu SQL |
| `RepositoryTour.java` | Ghi chú 4 | Gọi từng method của `JpaRepository`, in kết quả và câu SQL |

Gợi ý khi viết:

- Bật `logging.level.org.hibernate.SQL=DEBUG` ngay từ đầu.
- Đọc câu DDL trong log, đối chiếu với từng annotation.

---

## 5.3 Lỗi thường gặp khi chạy

| Thông báo hoặc hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `Entity '...' has no identifier` | Thiếu `@Id` | Ghi chú 2 mục 2.6 |
| `No default constructor for entity '...'`, chỉ khi đọc | Thiếu constructor rỗng | Thêm constructor `protected` rỗng |
| `Table "CATEGORIES" not found` lúc khởi động | `data.sql` chạy trước khi Hibernate tạo bảng | `spring.jpa.defer-datasource-initialization=true` |
| Tiếng Việt bị hỏng trong dữ liệu mẫu | Script đọc theo bảng mã mặc định | `spring.sql.init.encoding=UTF-8` |
| `No qualifying bean of type '...Repository'` | Interface lồng trong lớp, hoặc nằm ngoài package của ứng dụng | Đưa ra file riêng trong package con |
| Lỗi biên dịch `package javax.persistence does not exist` | Code theo tài liệu cũ | Dùng `jakarta.persistence` |
| Sửa entity nhưng CSDL không đổi | Sửa ngoài giao dịch mà không `save` | Ghi chú 4 mục 4.6 |
| `deleteById` không ném lỗi khi không tìm thấy | Hành vi của Spring Data 3 | Kiểm tra `existsById` trước |

---

## 5.4 Cách chạy

```powershell
mvn spring-boot:run
mvn test
```

Thuộc tính gợi ý khi học:

```properties
spring.sql.init.encoding=UTF-8
spring.jpa.defer-datasource-initialization=true
logging.level.org.hibernate.SQL=DEBUG
logging.level.org.hibernate.orm.jdbc.bind=TRACE
```

---

## 5.5 Bài tập

1. **Entity Category:** viết entity `Category` với tên duy nhất dài tối đa 100 ký tự. Đọc DDL và chỉ ra dòng ứng với từng annotation.
2. **So sánh DDL:** đổi `int stock` thành `Integer stock`, `String name` không có `length`. Ghi lại DDL thay đổi thế nào.
3. **Constructor rỗng:** xóa constructor rỗng của một entity, chạy `save` rồi `findAll`. Ghi lại lỗi xuất hiện ở bước nào.
4. **ddl-auto:** chạy với `validate` khi bảng chưa có, rồi với `update` sau khi thêm một trường mới. Ghi lại thông báo và DDL.
5. **Repository tour:** gọi đủ các method của bảng ở ghi chú 4 mục 4.3, in kết quả và câu SQL.
6. **save mới và cũ:** tái hiện ghi chú 4 mục 4.4 và 4.5, đếm số câu SQL bằng `SqlCapture`.
7. **Có và không có giao dịch:** sửa giá một sản phẩm không gọi `save`, chạy ngoài giao dịch và trong `TransactionTemplate`. So sánh.
8. **deleteById:** xóa một id có và một id không có. Viết method `deleteOrThrow` ném ngoại lệ khi không tìm thấy.
9. **Repository chỉ đọc:** viết `ProductReadRepository extends Repository<Product, Long>` chỉ có `findById` và `findAll`.
10. **Tìm lỗi:** entity dưới đây có đúng năm lỗi. Tìm và sửa cả năm.

```java
import javax.persistence.*;

@Entity
@Table(name = "products")
public final class Ex10BrokenProduct {
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private long id;

    @Column(nullable = false)
    private String name;

    private double price;

    public Ex10BrokenProduct(String name, double price) {
        this.name = name;
        this.price = price;
    }
}
```

Gợi ý: package cũ, lớp `final`, thiếu `@Id` và kiểu khóa nguyên thủy, giá kiểu `double`, thiếu constructor rỗng.

---

## 5.6 Tự kiểm tra

Sau khi hoàn thành, bạn nên tự trả lời được mà không cần xem tài liệu:

- JPA, Hibernate và Spring Data JPA là gì, nằm ở tầng nào.
- Mỗi annotation cơ bản của entity ảnh hưởng tới DDL ra sao, và annotation nào không kiểm tra dữ liệu lúc ghi.
- Các bean Spring Boot tạo sẵn, `ddl-auto` mặc định và nên dùng gì cho CSDL thật.
- Cách xem câu SQL và tham số.
- Mỗi method cơ bản của `JpaRepository` sinh câu SQL nào.
- Vì sao `save` đối tượng cũ sinh thêm một câu `select`, và vì sao sửa trong giao dịch không cần `save`.
