# 3. Embeddable và auditing

## Mục lục

1. [@Embeddable](#31-embeddable)
2. [Hai địa chỉ trong một entity](#32-hai-địa-chỉ-trong-một-entity)
3. [Embeddable toàn null](#33-embeddable-toàn-null)
4. [Thời điểm tạo và sửa của Hibernate](#34-thời-điểm-tạo-và-sửa-của-hibernate)
5. [Auditing của Spring Data](#35-auditing-của-spring-data)
6. [Hai annotation @Id](#36-hai-annotation-id)
7. [Câu hỏi ôn tập](#37-câu-hỏi-ôn-tập)

---

## 3.1 @Embeddable

Một nhóm trường luôn đi cùng nhau, như địa chỉ, có thể gom thành một lớp riêng mà **không** cần bảng riêng:

```java
@Embeddable
public class Address {
    String street;
    String city;
    protected Address() {}
    public Address(String street, String city) { ... }
}

@Entity
@Table(name = "shops")
public class Shop {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY) Long id;
    String name;
    @Embedded Address address;
}
```

Các trường của `Address` thành cột của bảng `shops`: `street`, `city`. Không có khóa, không có bảng `addresses`. Một `Address` sống và chết cùng `Shop` chứa nó.

Lợi ích: logic của địa chỉ, như kiểm tra hay định dạng, nằm trong `Address` và dùng lại được ở `Customer`, `Order`, `Shop`. Theo tài liệu Hibernate 6.2 trở lên, record cũng dùng được làm embeddable.

---

## 3.2 Hai địa chỉ trong một entity

Hai trường cùng kiểu `Address` sẽ tranh nhau tên cột `street`, `city`. Đổi tên bằng `@AttributeOverride`:

```java
@Embedded Address address;

@Embedded
@AttributeOverride(name = "street", column = @Column(name = "billing_street"))
@AttributeOverride(name = "city", column = @Column(name = "billing_city"))
Address billingAddress;
```

Kết quả thật, các cột của bảng `shops`:

```text
[CREATED_DATE, HIBERNATE_CREATED, HIBERNATE_UPDATED, ID, LAST_MODIFIED_DATE,
 BILLING_CITY, BILLING_STREET, CITY, CREATED_BY, LAST_MODIFIED_BY, NAME, STREET]
```

---

## 3.3 Embeddable toàn null

Shop được tạo không có địa chỉ thanh toán. Kết quả thật khi đọc lại: `billingAddress` là `null`, không phải một `Address` rỗng.

Theo tài liệu Hibernate, nếu mọi cột của một embeddable đều `null`, Hibernate trả `null` cho cả đối tượng. Code đọc phải kiểm tra `null` trước khi gọi `billingAddress.city`.

---

## 3.4 Thời điểm tạo và sửa của Hibernate

```java
@CreationTimestamp LocalDateTime hibernateCreated;
@UpdateTimestamp   LocalDateTime hibernateUpdated;
```

Hibernate tự gán khi `insert` và mỗi lần `update`. Không cần thêm cấu hình. Thời điểm lấy từ máy chạy Java, theo tài liệu có thể đổi sang lấy từ CSDL bằng `source = SourceType.DB`.

Entity `Customer` của lab dùng cách thứ ba, `@PrePersist`, một callback của JPA: method được gọi ngay trước khi `insert`.

---

## 3.5 Auditing của Spring Data

Spring Data có thêm **người** tạo và sửa:

```java
@SpringBootApplication
@EnableJpaAuditing
public class MappingApp {
    @Bean
    AuditorAware<String> auditor() {
        return () -> Optional.of(currentUser);   // thực tế lấy từ Spring Security
    }
}

@Entity
@EntityListeners(AuditingEntityListener.class)
public class Shop {
    @CreatedDate      LocalDateTime createdDate;
    @LastModifiedDate LocalDateTime lastModifiedDate;
    @CreatedBy        String createdBy;
    @LastModifiedBy   String lastModifiedBy;
}
```

Thí nghiệm: người dùng `an` tạo shop, sau đó người dùng `binh` đổi tên shop trong một giao dịch. Kết quả thật, rút gọn thời điểm:

```text
sau insert : created=00:18:44.2957 by an, modified=00:18:44.2957 by an
sau update : created=00:18:44.2957 by an, modified=00:18:44.4255 by binh
```

Ba điều cần có, thiếu một cái là các trường im lặng giữ `null`:

- `@EnableJpaAuditing` trên một lớp cấu hình.
- `@EntityListeners(AuditingEntityListener.class)` trên entity, hoặc khai báo chung trong `orm.xml`.
- Một bean `AuditorAware` nếu dùng `@CreatedBy`, `@LastModifiedBy`.

Thường gom các trường này vào một lớp cha `@MappedSuperclass` như `BaseEntity` để mọi entity kế thừa.

| | Hibernate | Spring Data |
|---|---|---|
| Thời điểm | `@CreationTimestamp`, `@UpdateTimestamp` | `@CreatedDate`, `@LastModifiedDate` |
| Người | Không có | `@CreatedBy`, `@LastModifiedBy` |
| Cấu hình | Không cần | Ba thứ ở trên |

---

## 3.6 Hai annotation @Id

Viết `import org.springframework.data.annotation.*;` để lấy các annotation auditing, cùng với `import jakarta.persistence.*;`. Kết quả thật, lỗi biên dịch:

```text
reference to Id is ambiguous
  both class org.springframework.data.annotation.Id in org.springframework.data.annotation
  and class jakarta.persistence.Id in jakarta.persistence match
```

Spring Data có `@Id` riêng cho các kho dữ liệu không phải JPA. Với entity JPA, `@Id` phải là `jakarta.persistence.Id`. Import từng annotation của Spring Data một cách tường minh. Nếu IDE tự chọn nhầm `org.springframework.data.annotation.Id`, theo tài liệu Spring Data, entity sẽ không có khóa JPA và Hibernate báo thiếu `@Id`.

---

## 3.7 Câu hỏi ôn tập

1. `@Embeddable` khác một entity riêng thế nào? Cột của nó nằm ở đâu?
2. Hai trường cùng kiểu embeddable cần gì? Viết annotation.
3. Mọi cột của embeddable đều `null` thì đọc ra gì?
4. So sánh `@CreationTimestamp` và `@CreatedDate`.
5. Ba điều cần có để auditing của Spring Data hoạt động.
6. Vì sao import dấu sao từ `org.springframework.data.annotation` gây lỗi?
