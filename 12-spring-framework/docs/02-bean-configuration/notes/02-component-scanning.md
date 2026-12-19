# 2. Component scanning

## Mục lục

1. [Stereotype annotation](#21-stereotype-annotation)
2. [@ComponentScan](#22-componentscan)
3. [Quét những package nào](#23-quét-những-package-nào)
4. [Bộ lọc khi quét](#24-bộ-lọc-khi-quét)
5. [Đặt tên bean](#25-đặt-tên-bean)
6. [Annotation ghép](#26-annotation-ghép)
7. [Xem bean đã đăng ký](#27-xem-bean-đã-đăng-ký)
8. [Câu hỏi ôn tập](#28-câu-hỏi-ôn-tập)

---

## 2.1 Stereotype annotation

Đánh dấu class là bean bằng một trong các **stereotype annotation**:

| Annotation | Dùng cho | Thêm gì so với @Component |
|---|---|---|
| `@Component` | Bean chung | Không |
| `@Service` | Lớp nghiệp vụ | Không, chỉ thể hiện ý nghĩa |
| `@Repository` | Lớp truy cập dữ liệu | Chuyển exception của JDBC, JPA sang `DataAccessException` của Spring |
| `@Controller` | Lớp web | Được Spring MVC nhận diện là controller |
| `@RestController` | API trả JSON | `@Controller` kèm `@ResponseBody` |
| `@Configuration` | Class cấu hình | Được proxy bằng CGLIB, ghi chú 3 |

`@Service`, `@Repository`, `@Controller` đều được đánh dấu bằng `@Component` bên trong định nghĩa của chúng. Vì vậy quét `@Component` sẽ tìm thấy cả ba.

Nên dùng đúng annotation theo lớp. Nó giúp người đọc hiểu kiến trúc, và AOP có thể nhắm theo annotation, ví dụ chỉ áp aspect cho mọi `@Service`.

---

## 2.2 @ComponentScan

```java
@Configuration
@ComponentScan("com.backend.springframework.configuration")
public class AppConfig { }
```

Các cách chỉ định package:

```java
@ComponentScan                                              // package chứa AppConfig
@ComponentScan("com.backend.app")                           // một package
@ComponentScan({"com.backend.order", "com.backend.user"})   // nhiều package
@ComponentScan(basePackageClasses = OrderModule.class)      // package của class này
```

`basePackageClasses` an toàn hơn chuỗi: đổi tên package thì IDE đổi theo, gõ sai thì lỗi biên dịch. Một số dự án tạo một interface rỗng tên `Marker` trong mỗi package gốc chỉ để dùng cho mục đích này.

---

## 2.3 Quét những package nào

Spring quét **package được chỉ định và mọi package con**. Class nằm ngoài cây đó sẽ không được tìm thấy, dù có `@Component`:

```text
com.backend.app            ← @ComponentScan đặt ở đây
├── order/OrderService     ✓ được quét
├── user/UserService       ✓ được quét
com.backend.shared
└── Clock                  ✗ không được quét
```

Đây là nguyên nhân số một của `NoSuchBeanDefinitionException`. Spring Boot cũng theo quy tắc này: nó quét từ package chứa class `@SpringBootApplication`. Vì thế class đó thường đặt ở package gốc của dự án.

Không nên quét quá rộng như `@ComponentScan("com")`: Spring phải duyệt mọi class, chậm khởi động, và dễ nạp nhầm bean của thư viện khác.

---

## 2.4 Bộ lọc khi quét

```java
@ComponentScan(
    basePackages = "com.backend",
    excludeFilters = @ComponentScan.Filter(
        type = FilterType.ANNOTATION,
        classes = Controller.class),
    includeFilters = @ComponentScan.Filter(
        type = FilterType.REGEX,
        pattern = ".*Stub"))
```

| `FilterType` | Lọc theo |
|---|---|
| `ANNOTATION` | Class có annotation chỉ định |
| `ASSIGNABLE_TYPE` | Class là con hoặc cài đặt của kiểu chỉ định |
| `REGEX` | Tên class đầy đủ khớp biểu thức chính quy |
| `ASPECTJ` | Biểu thức kiểu AspectJ |
| `CUSTOM` | Class tự viết cài đặt `TypeFilter` |

`includeFilters` có thể biến cả class **không có** `@Component` thành bean, ví dụ mọi class tên kết thúc bằng `Stub`.

Muốn chỉ quét đúng những gì trong `includeFilters`, đặt `useDefaultFilters = false`.

---

## 2.5 Đặt tên bean

| Khai báo | Tên bean |
|---|---|
| `@Component class EmailSender` | `emailSender` |
| `@Component class URLParser` | `URLParser`, vì hai chữ đầu đều hoa |
| `@Component("mailer") class EmailSender` | `mailer` |
| `@Bean EmailSender sender()` | `sender`, theo tên method |
| `@Bean(name = {"ds", "mainDataSource"})` | `ds`, kèm alias `mainDataSource` |

Tên bean phải duy nhất. Hai class khác package nhưng cùng tên như `order.Validator` và `user.Validator` sẽ cùng ra tên `validator`:

```text
ConflictingBeanDefinitionException: Annotation-specified bean name 'validator'
for bean class [user.Validator] conflicts with existing, non-compatible bean definition
```

Sửa bằng cách đặt tên riêng cho một trong hai: `@Component("userValidator")`.

---

## 2.6 Annotation ghép

Bạn có thể tạo annotation riêng gom nhiều annotation lại:

```java
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Service
@Transactional
public @interface TransactionalService { }
```

```java
@TransactionalService
public class OrderService { }     // vừa là bean vừa có @Transactional
```

Đây là cách Spring tự xây các annotation như `@RestController` hay `@SpringBootApplication`. `@Retention(RUNTIME)` là bắt buộc, thiếu nó thì annotation biến mất lúc chạy và Spring không thấy.

---

## 2.7 Xem bean đã đăng ký

```java
for (String name : ctx.getBeanDefinitionNames()) {
    System.out.println(name + " → " + ctx.getType(name).getSimpleName());
}
```

Danh sách in ra gồm cả các bean nội bộ của Spring, tên bắt đầu bằng `org.springframework.context.annotation.internal...`. Đó là các post processor xử lý `@Autowired`, `@Configuration`, `@PostConstruct`. Lọc bỏ chúng để chỉ xem bean của bạn:

```java
Arrays.stream(ctx.getBeanDefinitionNames())
      .filter(n -> !n.startsWith("org.springframework"))
      .forEach(System.out::println);
```

---

## 2.8 Câu hỏi ôn tập

1. `@Service` và `@Component` khác nhau thế nào? Vậy vì sao vẫn nên dùng `@Service`?
2. `@Repository` thêm khả năng gì?
3. `@ComponentScan` không tham số quét package nào?
4. Vì sao `basePackageClasses` an toàn hơn chuỗi tên package?
5. Hai class `order.Validator` và `user.Validator` cùng có `@Component`. Điều gì xảy ra và sửa thế nào?
6. Muốn mọi class tên kết thúc bằng `Stub` thành bean mà không thêm annotation, làm thế nào?
