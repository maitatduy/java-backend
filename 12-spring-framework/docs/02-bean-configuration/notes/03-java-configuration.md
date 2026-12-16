# 3. Java config

## Mục lục

1. [@Configuration và @Bean](#31-configuration-và-bean)
2. [Khi nào dùng @Bean](#32-khi-nào-dùng-bean)
3. [Phụ thuộc giữa các @Bean](#33-phụ-thuộc-giữa-các-bean)
4. [@Configuration và proxy CGLIB](#34-configuration-và-proxy-cglib)
5. [Chế độ lite](#35-chế-độ-lite)
6. [Ghép nhiều cấu hình](#36-ghép-nhiều-cấu-hình)
7. [Chia cấu hình theo lớp](#37-chia-cấu-hình-theo-lớp)
8. [Câu hỏi ôn tập](#38-câu-hỏi-ôn-tập)

---

## 3.1 @Configuration và @Bean

```java
@Configuration
public class AppConfig {

    @Bean
    public Clock clock() {
        return Clock.systemDefaultZone();
    }

    @Bean
    public OrderService orderService(OrderRepository repo, Clock clock) {
        return new OrderService(repo, clock);
    }
}
```

- Mỗi method `@Bean` trả về một bean. **Tên bean là tên method**: `clock`, `orderService`.
- Tham số của method là phụ thuộc, Spring tự tiêm.
- Bạn tự viết `new`, nên toàn quyền quyết định cách tạo object.

`@Bean` có các thuộc tính:

```java
@Bean(name = "utcClock", initMethod = "start", destroyMethod = "stop")
```

---

## 3.2 Khi nào dùng @Bean

`@Component` chỉ đặt được lên class **của bạn**. Với class của thư viện, bạn không sửa được mã nguồn để thêm annotation. Lúc đó dùng `@Bean`:

```java
@Bean
public ObjectMapper objectMapper() {
    return new ObjectMapper()
        .registerModule(new JavaTimeModule())
        .disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS);
}

@Bean
public Clock clock() {
    return Clock.systemDefaultZone();
}
```

Ví dụ `Clock` đáng để làm theo. Thay vì gọi `LocalDate.now()` trong code nghiệp vụ, tiêm `Clock` rồi gọi `LocalDate.now(clock)`. Khi test, truyền `Clock.fixed(...)` để thời gian không đổi giữa các lần chạy.

Các trường hợp khác nên dùng `@Bean`:

- Logic tạo phức tạp, cần nhiều bước hoặc điều kiện.
- Muốn tạo hai bean khác nhau từ cùng một class, ví dụ hai `DataSource` cho hai database.
- Muốn giữ class nghiệp vụ sạch, không phụ thuộc annotation của Spring.

---

## 3.3 Phụ thuộc giữa các @Bean

Có hai cách để bean này dùng bean kia trong cùng class cấu hình:

```java
// Cách 1: nhận qua tham số, khuyên dùng
@Bean
OrderService orderService(OrderRepository repo) {
    return new OrderService(repo);
}

// Cách 2: gọi thẳng method @Bean khác
@Bean
OrderService orderService() {
    return new OrderService(orderRepository());
}
```

Cách 1 rõ ràng và chạy được với cả bean nằm ở class cấu hình khác. Cách 2 chỉ đúng nhờ cơ chế proxy ở mục sau.

---

## 3.4 @Configuration và proxy CGLIB

Xét đoạn code:

```java
@Configuration
public class AppConfig {
    @Bean A a() { return new A(); }
    @Bean B b() { return new B(a()); }
    @Bean C c() { return new C(a()); }
}
```

`a()` được gọi ba lần: một lần bởi Spring, một lần trong `b()`, một lần trong `c()`. Theo Java thuần sẽ có ba object `A`. Nhưng `A` là singleton, chỉ được có một.

Spring giải quyết bằng cách tạo **class con của `AppConfig` bằng CGLIB** lúc khởi động. Class con ghi đè mọi method `@Bean`:

```text
Gọi a() → proxy kiểm tra container đã có bean "a" chưa
       → có rồi: trả bean cũ
       → chưa có: gọi a() gốc, lưu vào container
```

Kiểm chứng:

```java
System.out.println(ctx.getBean(AppConfig.class).getClass());
// class AppConfig$$SpringCGLIB$$0
```

Hệ quả:

- Class `@Configuration` **không được `final`**, method `@Bean` **không được `private` hoặc `final`**, vì CGLIB cần kế thừa và ghi đè.
- Method `@Bean` trả về `BeanFactoryPostProcessor` nên khai báo `static`, để Spring gọi được trước khi tạo object cấu hình.

---

## 3.5 Chế độ lite

Method `@Bean` đặt trong class **không có** `@Configuration`, ví dụ trong class `@Component`, chạy ở **chế độ lite**: không có proxy, gọi `a()` là tạo object mới.

```java
@Component                       // không phải @Configuration
public class AppConfig {
    @Bean A a() { return new A(); }
    @Bean B b() { return new B(a()); }    // A mới, không phải bean
}
```

Kết quả là có hai object `A`: một bean trong container, một object riêng nằm trong `B`. Lỗi này không báo gì, chỉ lộ ra khi trạng thái của hai object khác nhau.

Có thể chủ động tắt proxy bằng `@Configuration(proxyBeanMethods = false)`. Spring Boot dùng cách này cho các class tự cấu hình để khởi động nhanh hơn. Khi tắt, luôn lấy phụ thuộc qua tham số, không gọi thẳng method `@Bean`.

---

## 3.6 Ghép nhiều cấu hình

```java
@Configuration
@Import({DataConfig.class, ServiceConfig.class})
public class AppConfig { }
```

```java
new AnnotationConfigApplicationContext(AppConfig.class);   // nạp cả ba class
```

| Cách | Dùng khi |
|---|---|
| `@Import(X.class)` | Nạp class cấu hình khác |
| `@ImportResource("classpath:x.xml")` | Nạp file XML |
| `@ComponentScan` | Class cấu hình nằm trong package được quét cũng được nạp |
| Truyền nhiều class vào context | `new AnnotationConfigApplicationContext(A.class, B.class)` |

`@Import` còn nhận được class thường không có annotation. Spring sẽ đăng ký nó như một bean.

---

## 3.7 Chia cấu hình theo lớp

Một class cấu hình chứa mọi thứ sẽ nhanh chóng dài hàng trăm dòng. Nên chia theo trách nhiệm:

```text
AppConfig              @Import ba class dưới
├── DataConfig         DataSource, repository
├── ServiceConfig      service
└── ClientConfig       client gọi API ngoài
```

Lợi ích:

- Mỗi file ngắn, dễ đọc.
- Khi test, có thể chỉ nạp `ServiceConfig` kèm một `DataConfig` giả.
- Bật tắt cả một nhóm bean bằng `@Profile` hoặc `@Conditional` trên class, phần 04.

Bean ở class cấu hình này có thể tiêm vào method `@Bean` ở class cấu hình khác qua tham số, như mọi bean bình thường.

---

## 3.8 Câu hỏi ôn tập

1. Tên bean của method `@Bean Clock systemClock()` là gì?
2. Nêu ba trường hợp nên dùng `@Bean` thay vì `@Component`.
3. Vì sao tiêm `Clock` lại giúp test dễ hơn gọi `LocalDate.now()`?
4. Gọi `a()` hai lần trong class `@Configuration` thì có mấy object `A`? Vì sao?
5. Vì sao class `@Configuration` không được `final`?
6. Chế độ lite là gì và nguy hiểm ở đâu?
7. Nêu bốn cách ghép nhiều cấu hình lại với nhau.
