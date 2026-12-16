# 3. Callback vòng đời

## Mục lục

1. [Các giai đoạn trong vòng đời bean](#31-các-giai-đoạn-trong-vòng-đời-bean)
2. [@PostConstruct và @PreDestroy](#32-postconstruct-và-predestroy)
3. [Vì sao không làm việc trong constructor](#33-vì-sao-không-làm-việc-trong-constructor)
4. [Ba cách khai báo callback](#34-ba-cách-khai-báo-callback)
5. [Thứ tự khi có nhiều callback](#35-thứ-tự-khi-có-nhiều-callback)
6. [Callback hủy và cách đóng context](#36-callback-hủy-và-cách-đóng-context)
7. [Thứ tự giữa các bean](#37-thứ-tự-giữa-các-bean)
8. [Câu hỏi ôn tập](#38-câu-hỏi-ôn-tập)

---

## 3.1 Các giai đoạn trong vòng đời bean

Với một bean singleton, container đi qua các bước:

```text
1. Khởi tạo         gọi constructor
2. Tiêm phụ thuộc   setter, field @Autowired
3. Aware            setBeanName, setApplicationContext
4. BPP trước        postProcessBeforeInitialization
5. Khởi tạo         @PostConstruct, afterPropertiesSet, initMethod
6. BPP sau          postProcessAfterInitialization, có thể trả về proxy
7. Sẵn sàng         bean được dùng
8. Hủy              @PreDestroy, destroy, destroyMethod khi đóng context
```

BPP là viết tắt của `BeanPostProcessor`, sẽ học ở ghi chú 4. Bước 3, 4, 6 được giải thích ở đó. Ghi chú này tập trung vào bước 5 và 8.

Một chi tiết bên trong: `@PostConstruct` thực chất được gọi bởi một BPP có sẵn của Spring. Spring xếp các BPP nội bộ loại này xuống cuối chuỗi, nên `postProcessBeforeInitialization` của BPP bạn tự viết vẫn chạy **trước** `@PostConstruct`, đúng như bảng trên. Bạn có thể tự kiểm chứng ở bài tập 5 của ghi chú thực hành.

---

## 3.2 @PostConstruct và @PreDestroy

```java
import jakarta.annotation.PostConstruct;
import jakarta.annotation.PreDestroy;

@Component
public class ConnectionPool {
    private final DbProperties props;
    private List<Connection> connections;

    public ConnectionPool(DbProperties props) {
        this.props = props;
    }

    @PostConstruct
    void open() {
        connections = createConnections(props.size());
        System.out.println("Mở " + connections.size() + " kết nối");
    }

    @PreDestroy
    void close() {
        connections.forEach(this::closeQuietly);
        System.out.println("Đóng kết nối");
    }
}
```

| Annotation | Chạy khi |
|---|---|
| `@PostConstruct` | Sau khi mọi phụ thuộc đã được tiêm, trước khi bean được dùng |
| `@PreDestroy` | Khi context đóng, trước khi bean bị bỏ đi |

Yêu cầu của method: không tham số, trả về `void`, có thể là `private`. Hai annotation này thuộc `jakarta.annotation-api`, nên phải có phụ thuộc đó trong `pom.xml`. Thiếu thư viện thì code không biên dịch được. Dùng nhầm `javax.annotation` với Spring 6 thì code biên dịch được nếu có thư viện cũ, nhưng **Spring bỏ qua method mà không báo lỗi**.

---

## 3.3 Vì sao không làm việc trong constructor

```java
@Component
public class CacheWarmer {
    @Autowired
    private ProductRepository repo;

    public CacheWarmer() {
        repo.findAll();          // NullPointerException: repo chưa được tiêm
    }
}
```

Constructor chạy ở bước 1, trước khi field và setter được tiêm ở bước 2. Với constructor injection thì phụ thuộc đã có, nhưng vẫn nên tránh làm việc nặng trong constructor vì:

- Proxy chưa được tạo. Nếu bean có `@Transactional`, gọi method trong constructor sẽ không có transaction.
- Exception trong constructor cho thông báo lỗi khó đọc hơn.
- Constructor nên chỉ gán field, giúp tạo object trong test nhanh và dễ.

Việc như kết nối, nạp cache, kiểm tra cấu hình nên đặt trong `@PostConstruct`. Việc thật sự nặng như nạp cả nghìn bản ghi nên chạy sau khi context sẵn sàng, bằng cách lắng nghe `ContextRefreshedEvent`, ghi chú 4.

---

## 3.4 Ba cách khai báo callback

| Cách | Khởi tạo | Hủy | Ghi chú |
|---|---|---|---|
| Annotation | `@PostConstruct` | `@PreDestroy` | Khuyên dùng |
| Interface | `InitializingBean.afterPropertiesSet` | `DisposableBean.destroy` | Gắn class với API Spring |
| Thuộc tính `@Bean` | `@Bean(initMethod = "start")` | `@Bean(destroyMethod = "stop")` | Dùng cho class thư viện |

Cách thứ ba dành cho class bạn không sửa được:

```java
@Bean(initMethod = "start", destroyMethod = "shutdown")
public ExternalScheduler scheduler() {
    return new ExternalScheduler();
}
```

Với `@Bean`, Spring còn tự **đoán method hủy**: nếu class có method public tên `close` hoặc `shutdown`, hoặc cài đặt `AutoCloseable`, Spring tự gọi khi đóng context. Muốn tắt, viết `@Bean(destroyMethod = "")`.

---

## 3.5 Thứ tự khi có nhiều callback

Một bean có thể dùng cả ba cách cùng lúc. Thứ tự luôn là:

```text
Khởi tạo:  @PostConstruct  →  afterPropertiesSet  →  initMethod
Hủy:       @PreDestroy     →  destroy             →  destroyMethod
```

Mẹo nhớ: annotation chạy trước, interface ở giữa, cấu hình bên ngoài chạy sau cùng. Nếu cùng một method được khai báo theo nhiều cách, Spring chỉ gọi nó một lần.

Trong thực tế, dùng **một cách duy nhất** cho mỗi bean để dễ đọc.

---

## 3.6 Callback hủy và cách đóng context

Callback hủy chỉ chạy khi context được đóng:

```java
try (var ctx = new AnnotationConfigApplicationContext(AppConfig.class)) {
    ...
}                              // close → @PreDestroy chạy
```

```java
var ctx = new AnnotationConfigApplicationContext(AppConfig.class);
ctx.registerShutdownHook();    // JVM tắt bình thường hoặc Ctrl+C → close
```

Các trường hợp callback hủy **không** chạy:

- Bean scope `prototype`.
- Không đóng context và không đăng ký shutdown hook.
- JVM bị giết đột ngột, ví dụ `kill -9` hoặc tắt nguồn.
- Gọi `System.exit` khi chưa đăng ký shutdown hook.

Vì trường hợp cuối, **không đặt logic quan trọng như lưu dữ liệu** vào `@PreDestroy`. Chỉ dùng nó để dọn dẹp tài nguyên.

---

## 3.7 Thứ tự giữa các bean

- **Khởi tạo:** bean được tạo sau mọi bean mà nó phụ thuộc. Nếu `A` cần `B`, thì `B` xong toàn bộ bước 1 tới 6 trước khi `A` bắt đầu bước 2.
- **Hủy:** ngược lại. `A` bị hủy trước `B`, vì `A` có thể vẫn dùng `B` trong `@PreDestroy`.

Khi hai bean không phụ thuộc trực tiếp nhưng vẫn cần thứ tự, ví dụ bean tạo bảng database phải chạy trước bean nạp dữ liệu, dùng `@DependsOn`:

```java
@Component
@DependsOn("schemaInitializer")
public class DataLoader { }
```

`@Order` **không** quyết định thứ tự tạo bean. Nó chỉ sắp xếp bean trong `List`.

---

## 3.8 Câu hỏi ôn tập

1. Liệt kê tám giai đoạn trong vòng đời của một bean singleton.
2. Vì sao dùng `@Autowired` trên field rồi gọi nó trong constructor lại gặp `NullPointerException`?
3. Dùng `javax.annotation.PostConstruct` với Spring 6 thì chuyện gì xảy ra?
4. Nêu ba cách khai báo callback khởi tạo và thứ tự của chúng khi dùng cùng lúc.
5. Spring tự đoán method hủy cho bean `@Bean` thế nào? Tắt bằng cách nào?
6. Kể bốn trường hợp `@PreDestroy` không chạy.
7. Muốn bean `A` khởi tạo sau bean `B` mà không tiêm `B` vào `A`, dùng gì?
