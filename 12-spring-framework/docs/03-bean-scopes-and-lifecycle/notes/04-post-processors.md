# 4. Post processor

## Mục lục

1. [Aware interface](#41-aware-interface)
2. [BeanPostProcessor](#42-beanpostprocessor)
3. [Spring dùng BeanPostProcessor để làm gì](#43-spring-dùng-beanpostprocessor-để-làm-gì)
4. [BeanFactoryPostProcessor](#44-beanfactorypostprocessor)
5. [So sánh hai loại post processor](#45-so-sánh-hai-loại-post-processor)
6. [Sự kiện của context](#46-sự-kiện-của-context)
7. [Lỗi thường gặp](#47-lỗi-thường-gặp)
8. [Câu hỏi ôn tập](#48-câu-hỏi-ôn-tập)

---

## 4.1 Aware interface

Một bean có thể yêu cầu container đưa cho nó thông tin về chính container bằng cách cài đặt interface `...Aware`:

```java
@Component
public class Reporter implements BeanNameAware, ApplicationContextAware {
    private String name;
    private ApplicationContext ctx;

    @Override
    public void setBeanName(String name) { this.name = name; }

    @Override
    public void setApplicationContext(ApplicationContext ctx) { this.ctx = ctx; }
}
```

| Interface | Nhận được |
|---|---|
| `BeanNameAware` | Tên của bean |
| `BeanFactoryAware` | `BeanFactory` |
| `ApplicationContextAware` | `ApplicationContext` |
| `EnvironmentAware` | `Environment` |
| `ResourceLoaderAware` | `ResourceLoader` |
| `ApplicationEventPublisherAware` | Bộ phát sự kiện |

Các method `set...` được gọi sau khi tiêm phụ thuộc, trước `@PostConstruct`.

Ngày nay hầu hết các thứ trên **tiêm thẳng qua constructor được**, nên Aware ít dùng. `BeanNameAware` là trường hợp vẫn hữu ích, vì tên bean không tiêm được theo cách khác.

---

## 4.2 BeanPostProcessor

`BeanPostProcessor` là một bean đặc biệt, được Spring gọi cho **mọi bean khác** trong lúc khởi tạo:

```java
@Component
public class TimingPostProcessor implements BeanPostProcessor {

    @Override
    public Object postProcessBeforeInitialization(Object bean, String name) {
        System.out.println("Trước init: " + name);
        return bean;
    }

    @Override
    public Object postProcessAfterInitialization(Object bean, String name) {
        System.out.println("Sau init: " + name);
        return bean;
    }
}
```

| Method | Chạy khi |
|---|---|
| `postProcessBeforeInitialization` | Sau tiêm và Aware, trước `@PostConstruct` |
| `postProcessAfterInitialization` | Sau mọi callback khởi tạo |

Kết quả in thật khi một bean có `@PostConstruct` và cài đặt `InitializingBean`:

```text
bpp before
postConstruct
afterPropertiesSet
bpp after
```

Điểm quan trọng nhất: method trả về `Object`. **Object trả về sẽ thay thế bean gốc trong container.** Một BPP có thể trả về một proxy bọc bean gốc, và mọi nơi tiêm bean đó sẽ nhận proxy.

```java
@Override
public Object postProcessAfterInitialization(Object bean, String name) {
    if (bean instanceof PaymentService) {
        return Proxy.newProxyInstance(
            bean.getClass().getClassLoader(),
            new Class<?>[]{PaymentService.class},
            (proxy, method, args) -> {
                System.out.println("Gọi " + method.getName());
                return method.invoke(bean, args);
            });
    }
    return bean;
}
```

Trả về `null` là lỗi, luôn trả về bean gốc nếu không muốn thay đổi gì. Có thể dùng `@Order` hoặc `Ordered` để sắp thứ tự nhiều BPP.

---

## 4.3 Spring dùng BeanPostProcessor để làm gì

Hầu hết "phép màu" của annotation trong Spring đều là BPP:

| BeanPostProcessor có sẵn | Xử lý |
|---|---|
| `AutowiredAnnotationBeanPostProcessor` | `@Autowired`, `@Value`, `@Inject` |
| `CommonAnnotationBeanPostProcessor` | `@PostConstruct`, `@PreDestroy`, `@Resource` |
| `ApplicationContextAwareProcessor` | Các interface Aware |
| `AnnotationAwareAspectJAutoProxyCreator` | Tạo proxy cho AOP, phần 05 |
| `AsyncAnnotationBeanPostProcessor` | `@Async` |

Đây là lý do khi in `getBeanDefinitionNames` bạn thấy các bean tên `org.springframework.context.annotation.internal...`: chúng là những BPP được `AnnotationConfigApplicationContext` đăng ký sẵn.

Hiểu điều này giúp giải thích vì sao `@Transactional` là proxy: bean gốc được tạo, rồi một BPP ở bước `postProcessAfterInitialization` bọc nó lại.

---

## 4.4 BeanFactoryPostProcessor

`BeanFactoryPostProcessor` chạy **sớm hơn nhiều**: sau khi đọc xong mọi BeanDefinition, **trước khi tạo bất kỳ bean thường nào**. Nó làm việc với bản mô tả, không phải object.

```java
@Component
public class LazyAllProcessor implements BeanFactoryPostProcessor {
    @Override
    public void postProcessBeanFactory(ConfigurableListableBeanFactory factory) {
        for (String name : factory.getBeanDefinitionNames()) {
            BeanDefinition def = factory.getBeanDefinition(name);
            System.out.println(name + " scope=" + def.getScope());
        }
    }
}
```

Ví dụ có sẵn trong Spring:

| BeanFactoryPostProcessor | Làm gì |
|---|---|
| `PropertySourcesPlaceholderConfigurer` | Thay `${...}` trong BeanDefinition bằng giá trị thật, phần 04 |
| `ConfigurationClassPostProcessor` | Đọc `@Configuration`, `@ComponentScan`, `@Import`, `@Bean` để sinh BeanDefinition |

Khi khai báo bằng `@Bean`, method trả về `BeanFactoryPostProcessor` phải là `static`:

```java
@Bean
static PropertySourcesPlaceholderConfigurer placeholderConfigurer() {
    return new PropertySourcesPlaceholderConfigurer();
}
```

Nếu không `static`, Spring phải tạo object class cấu hình trước để gọi method, nghĩa là tạo bean trước khi BFPP kịp chạy. Spring sẽ in cảnh báo và các `@Autowired`, `@Value` trong class cấu hình đó có thể không được xử lý.

---

## 4.5 So sánh hai loại post processor

| | `BeanFactoryPostProcessor` | `BeanPostProcessor` |
|---|---|---|
| Chạy khi | Sau khi đọc cấu hình, trước khi tạo bean | Trong lúc khởi tạo từng bean |
| Làm việc với | `BeanDefinition`, bản vẽ | Object bean thật |
| Số lần gọi | Một lần cho cả container | Hai lần cho mỗi bean |
| Ví dụ | Thay `${...}`, đọc `@Configuration` | `@Autowired`, `@PostConstruct`, tạo proxy AOP |
| Khai báo bằng `@Bean` | Nên `static` | Nên `static` |

Hình dung: BFPP sửa **bản vẽ** ngôi nhà, BPP sửa **ngôi nhà** sau khi xây.

Một lưu ý về BPP: bean nào được tiêm vào một BPP sẽ bị tạo rất sớm, trước khi các BPP khác sẵn sàng, nên nó không được xử lý đầy đủ, ví dụ không có proxy AOP. Spring in thông báo `is not eligible for getting processed by all BeanPostProcessors`. Vì vậy BPP nên có càng ít phụ thuộc càng tốt.

---

## 4.6 Sự kiện của context

Container phát sự kiện ở các mốc quan trọng, bean nào cũng có thể lắng nghe:

```java
@Component
public class StartupListener {

    @EventListener(ContextRefreshedEvent.class)
    void onReady() {
        System.out.println("Mọi bean đã sẵn sàng");
    }

    @EventListener(ContextClosedEvent.class)
    void onClose() {
        System.out.println("Context đang đóng");
    }
}
```

| Sự kiện | Phát khi |
|---|---|
| `ContextRefreshedEvent` | `refresh` xong, mọi singleton đã tạo |
| `ContextStartedEvent` | Gọi `ctx.start()` |
| `ContextStoppedEvent` | Gọi `ctx.stop()` |
| `ContextClosedEvent` | Bắt đầu đóng context |

`ContextRefreshedEvent` là chỗ tốt để chạy việc khởi động nặng, vì lúc đó mọi bean và proxy đều đã sẵn sàng. Spring Boot có thêm `ApplicationReadyEvent` và interface `CommandLineRunner` cho mục đích này.

Bạn cũng có thể tự định nghĩa sự kiện và phát bằng `ApplicationEventPublisher`, như đã thấy ở phần 01 khi phá phụ thuộc vòng tròn.

---

## 4.7 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `@PostConstruct` không chạy | Thiếu `jakarta.annotation-api` hoặc dùng nhầm `javax` | Thêm phụ thuộc, sửa import |
| `@PreDestroy` không chạy | Không đóng context, hoặc bean là prototype | `try` có tài nguyên, `registerShutdownHook` |
| `NullPointerException` trong constructor | Dùng field `@Autowired` trong constructor | Chuyển sang `@PostConstruct` |
| `@Value` trong class cấu hình là `null` | Method `@Bean` trả về BFPP không `static` | Thêm `static` |
| Cảnh báo `not eligible for getting processed by all BeanPostProcessors` | BPP tiêm bean thường | Giảm phụ thuộc của BPP, dùng `ObjectProvider` |
| `BeanCreationException` khi khởi động | Exception trong `@PostConstruct` | Đọc exception gốc ở dòng `Caused by` |

---

## 4.8 Câu hỏi ôn tập

1. Aware interface dùng để làm gì? Vì sao ngày nay ít dùng?
2. `BeanPostProcessor` có hai method nào và chạy lúc nào?
3. Vì sao giá trị trả về của `postProcessAfterInitialization` lại quan trọng?
4. Kể ba BPP có sẵn trong Spring và annotation mà chúng xử lý.
5. `BeanFactoryPostProcessor` khác `BeanPostProcessor` ở những điểm nào?
6. Vì sao method `@Bean` trả về `PropertySourcesPlaceholderConfigurer` phải `static`?
7. Nên chạy việc khởi động nặng ở `@PostConstruct` hay ở `ContextRefreshedEvent`? Vì sao?
