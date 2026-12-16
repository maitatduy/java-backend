# 4. Proxy và giới hạn

## Mục lục

1. [Spring AOP chạy bằng proxy](#41-spring-aop-chạy-bằng-proxy)
2. [JDK dynamic proxy và CGLIB](#42-jdk-dynamic-proxy-và-cglib)
3. [Hệ quả của JDK proxy với getBean](#43-hệ-quả-của-jdk-proxy-với-getbean)
4. [Self-invocation](#44-self-invocation)
5. [Cách sửa self-invocation](#45-cách-sửa-self-invocation)
6. [Giới hạn của Spring AOP](#46-giới-hạn-của-spring-aop)
7. [AOP có sẵn trong Spring](#47-aop-có-sẵn-trong-spring)
8. [Lỗi thường gặp](#48-lỗi-thường-gặp)
9. [Câu hỏi ôn tập](#49-câu-hỏi-ôn-tập)

---

## 4.1 Spring AOP chạy bằng proxy

Khi một bean có method khớp pointcut, Spring không sửa class của bean. Nó tạo **proxy** bọc ngoài và đăng ký proxy vào container thay cho bean gốc:

```text
Caller ──► Proxy ──► advice ──► Target
           │                     │
           └── bean bạn nhận ─── └── object gốc
```

Mọi nơi tiêm `OrderService` đều nhận proxy. Khi gọi method trên proxy, proxy chạy các advice rồi chuyển lời gọi sang target.

Kiểm chứng:

```java
OrderService s = ctx.getBean(OrderService.class);
System.out.println(s.getClass().getName());
// com.backend...OrderService$$SpringCGLIB$$0     nếu dùng CGLIB
// jdk.proxy2.$Proxy23                             nếu dùng JDK proxy
System.out.println(AopUtils.isAopProxy(s));        // true
```

Proxy được tạo bởi `BeanPostProcessor` ở bước `postProcessAfterInitialization`, như đã học ở phần 03.

---

## 4.2 JDK dynamic proxy và CGLIB

Spring có hai cách tạo proxy:

| | JDK dynamic proxy | CGLIB |
|---|---|---|
| Cách tạo | Tạo class mới **cài đặt cùng interface** với target | Tạo **class con** của target |
| Yêu cầu | Target phải cài đặt ít nhất một interface | Class không `final` |
| Kiểu của proxy | Chỉ là các interface | Là class của target |
| Chặn được | Method khai báo trong interface | Method không `final`, không `private` |
| Thư viện | Có sẵn trong JDK | Spring đóng gói sẵn trong `spring-core` |

Spring chọn thế nào:

| Cấu hình | Bean có interface | Bean không có interface |
|---|---|---|
| Spring Framework mặc định, `proxyTargetClass = false` | JDK proxy | CGLIB |
| `@EnableAspectJAutoProxy(proxyTargetClass = true)` | CGLIB | CGLIB |
| Spring Boot mặc định | CGLIB | CGLIB |

Spring Boot chọn CGLIB mặc định từ phiên bản 2.0 để tránh lỗi ở mục sau, vốn rất hay gặp.

Với CGLIB, Spring dùng **Objenesis** để tạo object proxy mà không gọi constructor của class gốc. Vì vậy từ Spring 4, constructor của bean không bị gọi hai lần như các phiên bản rất cũ.

---

## 4.3 Hệ quả của JDK proxy với getBean

```java
public interface PaymentService { void pay(long amount); }

@Service
public class CardPaymentService implements PaymentService { ... }
```

Với cấu hình mặc định của Spring Framework và có aspect áp lên bean này:

```java
ctx.getBean(PaymentService.class);        // được: proxy cài đặt PaymentService
ctx.getBean(CardPaymentService.class);    // lỗi
```

```text
NoSuchBeanDefinitionException: No qualifying bean of type 'CardPaymentService' available
```

Proxy JDK chỉ **là** `PaymentService`, nó không phải `CardPaymentService`. Tiêm theo class cài đặt cũng lỗi tương tự, với thông báo `BeanNotOfRequiredTypeException` hoặc `UnsatisfiedDependencyException`.

Cách sửa, theo thứ tự nên ưu tiên:

1. Tiêm và lấy bean theo **interface**, đúng tinh thần của DI.
2. Bật `proxyTargetClass = true` để dùng CGLIB.

---

## 4.4 Self-invocation

Đây là giới hạn quan trọng nhất của Spring AOP, và là câu hỏi phỏng vấn kinh điển.

```java
@Service
public class OrderService {

    public void placeOrder(Order o) {
        // ...
        this.audit(o);              // gọi method trong cùng class
    }

    @Timed
    public void audit(Order o) { ... }
}
```

Gọi `orderService.placeOrder(o)` từ bên ngoài: advice của `@Timed` trên `audit` **không chạy**.

Lý do:

```text
Caller ──► Proxy.placeOrder ──► Target.placeOrder ──► this.audit
                                                       │
                                                       └── this là Target, không phải Proxy
```

Bên trong target, `this` trỏ tới object gốc. Lời gọi `this.audit` đi thẳng vào object gốc, **không qua proxy**, nên không có advice nào được chạy.

Cùng một nguyên nhân giải thích lỗi rất hay gặp:

```java
@Service
public class OrderService {
    public void importAll(List<Order> orders) {
        orders.forEach(this::save);        // @Transactional của save không có tác dụng
    }

    @Transactional
    public void save(Order o) { ... }
}
```

`@Transactional`, `@Cacheable`, `@Async` đều là AOP dựa trên proxy, nên đều bị bỏ qua khi gọi từ trong cùng class.

---

## 4.5 Cách sửa self-invocation

**1. Tách method sang bean khác.** Cách được khuyên dùng, thường cũng là thiết kế tốt hơn:

```java
@Service
class OrderService {
    private final AuditService audit;
    OrderService(AuditService audit) { this.audit = audit; }

    public void placeOrder(Order o) {
        audit.audit(o);                 // qua proxy của AuditService
    }
}

@Service
class AuditService {
    @Timed public void audit(Order o) { ... }
}
```

**2. Tiêm chính proxy của mình.** Dùng `@Lazy` để tránh phụ thuộc vòng tròn:

```java
@Service
class OrderService {
    private final OrderService self;

    OrderService(@Lazy OrderService self) { this.self = self; }

    public void placeOrder(Order o) {
        self.audit(o);                  // qua proxy
    }

    @Timed public void audit(Order o) { ... }
}
```

Có thể dùng `ObjectProvider<OrderService>` thay cho `@Lazy`.

**3. `AopContext.currentProxy()`.** Cần bật `exposeProxy`:

```java
@EnableAspectJAutoProxy(exposeProxy = true)
```

```java
((OrderService) AopContext.currentProxy()).audit(o);
```

Cách này gắn chặt code nghiệp vụ với API AOP của Spring và khó đọc, nên ít dùng.

**4. Dùng AspectJ đầy đủ** với weaving lúc biên dịch hoặc lúc nạp class. Không còn proxy nên không còn giới hạn, nhưng cài đặt phức tạp.

---

## 4.6 Giới hạn của Spring AOP

| Giới hạn | Lý do |
|---|---|
| Chỉ áp cho **bean do Spring quản lý** | Object tạo bằng `new` không có proxy |
| Không chặn method `private` | Proxy không gọi được, CGLIB không ghi đè được |
| Không chặn method `final`, `static` | CGLIB không ghi đè được |
| Class `final` không dùng CGLIB được | Không kế thừa được. Nếu có interface thì phải dùng JDK proxy |
| Không chặn constructor, truy cập field | Spring AOP chỉ có join point là lời gọi method |
| Gọi trong cùng class không qua advice | Self-invocation |
| JDK proxy chỉ chặn method của interface | Method chỉ có ở class cài đặt bị bỏ qua |

Với CGLIB, method `protected` và package-private cũng được chặn khi gọi từ class khác cùng package. Nhưng để rõ ràng, chỉ nên đặt annotation AOP lên method `public`.

Điểm chung: **mọi trường hợp advice không chạy đều không báo lỗi.** Khi nghi ngờ, in tên class của bean và đặt một dòng in trong advice để kiểm tra.

---

## 4.7 AOP có sẵn trong Spring

Nhiều tính năng quen thuộc của Spring chính là aspect viết sẵn:

| Annotation | Proxy làm gì | Học ở |
|---|---|---|
| `@Transactional` | Mở transaction, commit khi thành công, rollback khi có exception | Module Spring Data |
| `@Cacheable` | Trả kết quả từ cache nếu có, nếu không gọi method rồi lưu | Module Cache |
| `@Async` | Chạy method trên thread khác, trả về ngay | Module đa luồng |
| `@Retryable` | Gọi lại khi gặp lỗi | Spring Retry |
| `@PreAuthorize` | Kiểm tra quyền trước khi gọi | Spring Security |
| `@Validated` | Kiểm tra tham số theo Bean Validation | Module validation |

Vì tất cả đều dựa trên proxy, chúng chịu **cùng những giới hạn** ở mục 4.6. Hiểu AOP ở phần này là đã hiểu vì sao `@Transactional` không chạy trên method `private` hoặc khi gọi trong cùng class.

---

## 4.8 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| Advice không chạy | Thiếu `@EnableAspectJAutoProxy` | Thêm vào class cấu hình |
| Advice không chạy | Aspect thiếu `@Component` | Thêm `@Component` |
| Advice không chạy | Pointcut sai package, thiếu `..` | In thử, sửa biểu thức |
| Advice không chạy | Annotation thiếu `@Retention(RUNTIME)` | Thêm retention |
| Advice không chạy khi gọi nội bộ | Self-invocation | Tách bean |
| Advice không chạy trên method `private`, `final` | Proxy không chặn được | Đổi sang `public`, bỏ `final` |
| `NoSuchBeanDefinitionException` khi lấy theo class cài đặt | JDK proxy chỉ có kiểu interface | Lấy theo interface hoặc bật `proxyTargetClass` |
| Method trả về `null` | `@Around` quên `return` | `return pjp.proceed()` |
| Method thật không chạy | `@Around` quên `proceed` | Gọi `proceed` |
| `NoClassDefFoundError: org/aspectj/...` | Thiếu `aspectjweaver` | Thêm `spring-aspects` |
| `IllegalStateException: Cannot find current proxy` | Dùng `AopContext` khi chưa bật `exposeProxy` | Bật `exposeProxy = true` |

---

## 4.9 Câu hỏi ôn tập

1. Spring AOP chèn advice bằng cách nào? Bean bạn nhận được khi tiêm là gì?
2. Phân biệt JDK dynamic proxy và CGLIB.
3. Spring Framework và Spring Boot mặc định chọn loại proxy nào?
4. Vì sao `getBean(CardPaymentService.class)` lỗi khi bean có interface và có aspect?
5. Self-invocation là gì? Vì sao advice không chạy trong trường hợp đó?
6. Nêu bốn cách sửa self-invocation. Cách nào nên ưu tiên?
7. Vì sao `@Transactional` không có tác dụng trên method `private`?
8. Kể năm tính năng của Spring được xây trên AOP.
