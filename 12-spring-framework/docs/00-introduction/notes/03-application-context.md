# 3. ApplicationContext

## Mục lục

1. [BeanFactory và ApplicationContext](#31-beanfactory-và-applicationcontext)
2. [Các cài đặt của ApplicationContext](#32-các-cài-đặt-của-applicationcontext)
3. [Tạo context từ Java config](#33-tạo-context-từ-java-config)
4. [Lấy bean từ context](#34-lấy-bean-từ-context)
5. [Container khởi động thế nào](#35-container-khởi-động-thế-nào)
6. [Đóng context](#36-đóng-context)
7. [Không gọi getBean khắp nơi](#37-không-gọi-getbean-khắp-nơi)
8. [Câu hỏi ôn tập](#38-câu-hỏi-ôn-tập)

---

## 3.1 BeanFactory và ApplicationContext

Spring có hai interface đại diện cho container:

| | `BeanFactory` | `ApplicationContext` |
|---|---|---|
| Vị trí | `spring-beans` | `spring-context`, kế thừa `BeanFactory` |
| Tạo singleton | Khi có người gọi `getBean` lần đầu | Tạo tất cả ngay khi khởi động |
| Xử lý annotation | Phải tự đăng ký các post processor | Tự động |
| Sự kiện, i18n, `Environment` | Không có | Có |

Trong thực tế bạn **luôn dùng `ApplicationContext`**. `BeanFactory` chỉ còn ý nghĩa khi đọc mã nguồn Spring hoặc trả lời phỏng vấn.

Việc `ApplicationContext` tạo singleton ngay lúc khởi động là một ưu điểm: lỗi cấu hình như thiếu bean sẽ lộ ra **ngay khi chạy ứng dụng**, không phải đợi tới lúc có request đầu tiên.

---

## 3.2 Các cài đặt của ApplicationContext

| Class | Đọc cấu hình từ |
|---|---|
| `AnnotationConfigApplicationContext` | Class `@Configuration` hoặc package có `@Component` |
| `ClassPathXmlApplicationContext` | File XML trong classpath |
| `FileSystemXmlApplicationContext` | File XML theo đường dẫn trên ổ đĩa |
| `GenericApplicationContext` | Đăng ký bean bằng code, linh hoạt nhất |
| `AnnotationConfigWebApplicationContext` | Như bản annotation, dùng cho ứng dụng web |

Module này dùng chủ yếu `AnnotationConfigApplicationContext`. Phần 02 sẽ có thêm ví dụ với XML.

---

## 3.3 Tạo context từ Java config

Cách thường dùng nhất là truyền vào một class cấu hình:

```java
@Configuration
@ComponentScan("com.backend.springframework.introduction")
public class AppConfig { }
```

```java
public class Main {
    public static void main(String[] args) {
        try (var ctx = new AnnotationConfigApplicationContext(AppConfig.class)) {
            GreetingService service = ctx.getBean(GreetingService.class);
            service.greet("Duy");
        }
    }
}
```

Có thể truyền thẳng tên package thay vì class cấu hình:

```java
var ctx = new AnnotationConfigApplicationContext("com.backend.springframework.introduction");
```

Hoặc tạo context rỗng rồi đăng ký dần. Cách này cần gọi `refresh` ở cuối:

```java
var ctx = new AnnotationConfigApplicationContext();
ctx.register(AppConfig.class);
ctx.refresh();          // bắt đầu tạo bean
```

Quên `refresh` sẽ gặp `IllegalStateException` với thông báo context chưa được refresh.

---

## 3.4 Lấy bean từ context

| Cách gọi | Kết quả |
|---|---|
| `ctx.getBean(GreetingService.class)` | Bean duy nhất thuộc kiểu đó |
| `ctx.getBean("greetingService")` | Bean theo tên, trả về `Object` |
| `ctx.getBean("greetingService", GreetingService.class)` | Theo tên, có kiểu |
| `ctx.getBeansOfType(PaymentMethod.class)` | `Map` từ tên tới bean, mọi bean của kiểu |
| `ctx.getBeanDefinitionNames()` | Mảng tên mọi bean đã đăng ký |
| `ctx.containsBean("greetingService")` | Kiểm tra có bean hay không |

**Tên bean mặc định** khi dùng `@Component` là tên class viết thường chữ cái đầu: `GreetingService` thành `greetingService`. Nếu hai chữ đầu đều viết hoa như `URLParser`, tên giữ nguyên là `URLParser`.

Hai lỗi hay gặp nhất khi gọi `getBean`:

```text
NoSuchBeanDefinitionException: No qualifying bean of type 'GreetingService' available
NoUniqueBeanDefinitionException: expected single matching bean but found 2: emailSender,smsSender
```

Lỗi đầu là không có bean nào. Lỗi sau là có nhiều bean cùng kiểu mà bạn hỏi theo kiểu.

---

## 3.5 Container khởi động thế nào

Khi gọi `new AnnotationConfigApplicationContext(AppConfig.class)`, Spring làm lần lượt:

1. **Đọc cấu hình:** xử lý `AppConfig`, quét package nếu có `@ComponentScan`.
2. **Tạo BeanDefinition:** với mỗi bean tìm thấy, Spring lưu một bản mô tả gồm class, scope, phụ thuộc, có lazy hay không. Lúc này chưa có object nào.
3. **Chạy BeanFactoryPostProcessor:** có thể sửa các BeanDefinition, ví dụ thay `${...}` bằng giá trị thật.
4. **Tạo singleton:** với mỗi bean không lazy, tạo object, tiêm phụ thuộc, gọi các callback khởi tạo.
5. **Sẵn sàng:** phát sự kiện `ContextRefreshedEvent`.

Phân biệt **BeanDefinition** và **bean**: BeanDefinition giống bản vẽ, bean là ngôi nhà xây từ bản vẽ đó. Phần 03 sẽ đi sâu vào bước 3 và 4.

---

## 3.6 Đóng context

Context giữ các tài nguyên như connection pool, thread pool. Khi ứng dụng kết thúc, phải đóng context để Spring gọi các callback hủy như `@PreDestroy`.

```java
try (var ctx = new AnnotationConfigApplicationContext(AppConfig.class)) {
    // dùng bean
}   // tự gọi ctx.close()
```

`AnnotationConfigApplicationContext` cài đặt `AutoCloseable` nên dùng được với `try` có tài nguyên. Một cách khác là đăng ký shutdown hook để context tự đóng khi JVM tắt:

```java
ctx.registerShutdownHook();
```

Spring Boot đăng ký shutdown hook sẵn, nên bạn ít khi thấy dòng này trong ứng dụng Boot.

---

## 3.7 Không gọi getBean khắp nơi

`getBean` chỉ nên xuất hiện ở **điểm vào** của ứng dụng, thường là method `main`. Bên trong các bean, hãy để Spring tiêm phụ thuộc qua constructor.

```java
// không nên
@Service
class OrderService {
    @Autowired ApplicationContext ctx;
    void place() {
        ctx.getBean(PaymentService.class).pay();
    }
}

// nên
@Service
class OrderService {
    private final PaymentService payment;
    OrderService(PaymentService payment) { this.payment = payment; }
}
```

Gọi `getBean` bên trong bean được gọi là mẫu **Service Locator**. Nó che giấu phụ thuộc thật của class, làm class khó test và gắn chặt code với Spring.

---

## 3.8 Câu hỏi ôn tập

1. `BeanFactory` và `ApplicationContext` khác nhau ở những điểm nào?
2. Vì sao việc tạo singleton ngay lúc khởi động là có lợi?
3. Khi tạo context rỗng rồi `register`, bước nào bắt buộc phải gọi?
4. Tên bean mặc định của class `UserService` và `URLParser` là gì?
5. BeanDefinition khác bean thế nào?
6. Vì sao nên đóng context, và có những cách nào để đóng?
7. Vì sao không nên gọi `getBean` bên trong một bean?
