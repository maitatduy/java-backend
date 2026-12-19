# 1. Scope của bean

## Mục lục

1. [Scope là gì](#11-scope-là-gì)
2. [Các scope có sẵn](#12-các-scope-có-sẵn)
3. [singleton](#13-singleton)
4. [prototype](#14-prototype)
5. [Singleton và thread safety](#15-singleton-và-thread-safety)
6. [Lazy init](#16-lazy-init)
7. [Scope web](#17-scope-web)
8. [Chọn scope](#18-chọn-scope)
9. [Câu hỏi ôn tập](#19-câu-hỏi-ôn-tập)

---

## 1.1 Scope là gì

**Scope** quyết định container tạo bao nhiêu object cho một bean và giữ object đó bao lâu.

```java
@Component
@Scope("prototype")
public class ShoppingCart { }
```

Nên dùng hằng số thay cho chuỗi để tránh gõ sai:

```java
@Scope(ConfigurableBeanFactory.SCOPE_PROTOTYPE)
```

---

## 1.2 Các scope có sẵn

| Scope | Số object | Có ở |
|---|---|---|
| `singleton` | Một cho cả container, mặc định | Mọi loại context |
| `prototype` | Mới mỗi lần được yêu cầu | Mọi loại context |
| `request` | Một cho mỗi HTTP request | Context web |
| `session` | Một cho mỗi HTTP session | Context web |
| `application` | Một cho mỗi `ServletContext` | Context web |
| `websocket` | Một cho mỗi phiên WebSocket | Context web có WebSocket |

Có thể tự định nghĩa scope bằng cách cài đặt interface `Scope`, ví dụ scope theo thread với `SimpleThreadScope`, nhưng hiếm khi cần.

---

## 1.3 singleton

```java
@Component
public class PriceCalculator { }

var a = ctx.getBean(PriceCalculator.class);
var b = ctx.getBean(PriceCalculator.class);
System.out.println(a == b);    // true
```

- Tạo **một lần** khi context khởi động.
- Mọi chỗ tiêm và mọi lần `getBean` nhận **cùng một object**.
- Container quản lý trọn vòng đời: tạo, khởi tạo, và gọi callback hủy khi đóng context.

Singleton của Spring khác **Singleton pattern** của Gang of Four:

| | Singleton pattern | Singleton của Spring |
|---|---|---|
| Phạm vi | Một object cho mỗi ClassLoader | Một object cho mỗi bean trong một container |
| Cách đạt được | Constructor `private`, method `getInstance` static | Container giữ và trả lại cùng object |
| Có thể có nhiều object cùng class | Không | Có, nếu khai báo hai bean khác tên cùng class |
| Test | Khó thay thế | Dễ, vì vẫn là class thường |

---

## 1.4 prototype

```java
@Component
@Scope("prototype")
public class ReportBuilder {
    private final List<String> lines = new ArrayList<>();
    public void add(String line) { lines.add(line); }
}

var a = ctx.getBean(ReportBuilder.class);
var b = ctx.getBean(ReportBuilder.class);
System.out.println(a == b);    // false
```

- Tạo **mỗi lần** có người gọi `getBean` hoặc mỗi lần được tiêm vào một bean khác.
- Không được tạo lúc khởi động, chỉ tạo khi cần.
- **Spring không gọi callback hủy** cho prototype. Sau khi giao object, container không còn giữ tham chiếu tới nó. Nếu prototype giữ tài nguyên cần đóng, bạn phải tự đóng.

Dùng prototype cho object **có trạng thái riêng** cho từng lần sử dụng, ví dụ builder, object tính toán tạm.

---

## 1.5 Singleton và thread safety

Trong ứng dụng web, một bean singleton được **mọi request dùng chung**, mỗi request chạy trên một thread khác nhau. Nếu bean có field thay đổi được, dữ liệu sẽ bị ghi đè lẫn nhau:

```java
@Service
public class OrderService {
    private Order current;              // nguy hiểm: mọi thread dùng chung

    public void place(Order o) {
        current = o;                    // thread A gán
        validate();                     // thread B gán đè trước khi A kiểm tra
        save(current);                  // A lưu nhầm đơn hàng của B
    }
}
```

Quy tắc cho bean singleton:

- **Không lưu trạng thái của request** vào field. Truyền qua tham số và biến cục bộ.
- Field chỉ nên là **phụ thuộc** khai báo `final`, hoặc cấu hình không đổi.
- Nếu thật sự cần trạng thái dùng chung, như bộ đếm, dùng kiểu an toàn đa luồng: `AtomicLong`, `ConcurrentHashMap`.

```java
@Service
public class OrderService {
    private final OrderRepository repo;            // phụ thuộc: an toàn
    private final AtomicLong placed = new AtomicLong();   // đếm: an toàn

    public void place(Order o) {                   // dữ liệu request ở tham số
        validate(o);
        repo.save(o);
        placed.incrementAndGet();
    }
}
```

Bean không có trạng thái thay đổi được gọi là **stateless**, và hầu hết service, repository, controller đều nên stateless.

---

## 1.6 Lazy init

Mặc định singleton được tạo ngay lúc khởi động. `@Lazy` hoãn việc tạo tới lần đầu bean được dùng:

```java
@Component
@Lazy
public class HeavyReportEngine {
    public HeavyReportEngine() {
        System.out.println("Nạp mô hình báo cáo, mất 5 giây");
    }
}
```

| | Tạo sớm, mặc định | `@Lazy` |
|---|---|---|
| Khởi động | Chậm hơn | Nhanh hơn |
| Lỗi cấu hình | Lộ ngay khi khởi động | Lộ lúc bean được dùng lần đầu, có thể giữa lúc chạy thật |
| Request đầu tiên | Bình thường | Chậm vì phải tạo bean |

Lưu ý: nếu một bean không lazy tiêm bean lazy, bean lazy vẫn bị tạo ngay để tiêm. Muốn trì hoãn thật, đặt `@Lazy` cả ở chỗ tiêm, khi đó Spring tiêm một proxy.

Có thể bật lazy cho mọi bean bằng `@ComponentScan(lazyInit = true)`. Spring Boot có `spring.main.lazy-initialization=true`. Thường chỉ bật khi phát triển để khởi động nhanh, không bật trên production.

---

## 1.7 Scope web

Ba scope `request`, `session`, `application` chỉ có trong ứng dụng web:

```java
@Component
@RequestScope                   // viết tắt của @Scope(value = "request", proxyMode = TARGET_CLASS)
public class RequestContext {
    private String traceId;
}

@Component
@SessionScope
public class UserCart {
    private final List<Item> items = new ArrayList<>();
}
```

| Scope | Ví dụ dùng |
|---|---|
| `request` | Thông tin riêng của request: trace id, người dùng hiện tại |
| `session` | Giỏ hàng, lựa chọn ngôn ngữ của người dùng |
| `application` | Dữ liệu dùng chung cho toàn ứng dụng web, gần giống singleton |

Trong ứng dụng web, dùng bean scope `request` ở nơi không có request nào đang chạy, ví dụ trong một thread chạy nền, sẽ gặp lỗi `No thread-bound request found`. Trong context thường không phải web như ở module này, Spring báo `No Scope registered for scope name 'request'`.

Với REST API hiện đại không lưu trạng thái, scope `session` ít dùng, thay bằng token và lưu dữ liệu vào Redis hoặc database.

---

## 1.8 Chọn scope

| Bean | Scope |
|---|---|
| Service, repository, controller, client | `singleton` |
| Object có trạng thái riêng cho mỗi lần dùng | `prototype` |
| Thông tin của một request web | `request` |
| Dữ liệu theo phiên người dùng | `session` |

Hơn chín mươi phần trăm bean trong một ứng dụng thực tế là singleton. Nếu thấy mình cần nhiều prototype, hãy cân nhắc liệu object đó có nên là bean hay chỉ là object thường tạo bằng `new`.

---

## 1.9 Câu hỏi ôn tập

1. Scope mặc định của bean là gì?
2. Singleton của Spring khác Singleton pattern ở những điểm nào?
3. Vì sao Spring không gọi callback hủy cho prototype?
4. Vì sao không nên lưu dữ liệu của request vào field của bean singleton? Viết ví dụ lỗi.
5. `@Lazy` có ưu điểm và nhược điểm gì?
6. Bean lazy được tiêm vào bean không lazy thì còn lazy không?
7. Gọi bean scope `request` trong method `main` sẽ gặp lỗi gì?
