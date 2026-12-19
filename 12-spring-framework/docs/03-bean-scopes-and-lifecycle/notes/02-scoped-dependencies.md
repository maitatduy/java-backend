# 2. Phụ thuộc khác scope

## Mục lục

1. [Prototype trong singleton](#21-prototype-trong-singleton)
2. [Cách 1: ObjectProvider](#22-cách-1-objectprovider)
3. [Cách 2: scoped proxy](#23-cách-2-scoped-proxy)
4. [Cách 3: lookup method](#24-cách-3-lookup-method)
5. [Cách 4: Provider của jakarta.inject](#25-cách-4-provider-của-jakartainject)
6. [Scope web trong singleton](#26-scope-web-trong-singleton)
7. [So sánh các cách](#27-so-sánh-các-cách)
8. [Câu hỏi ôn tập](#28-câu-hỏi-ôn-tập)

---

## 2.1 Prototype trong singleton

Đây là cái bẫy kinh điển khi học scope:

```java
@Component
@Scope("prototype")
class Ticket {
    final String id = UUID.randomUUID().toString();
}

@Service
class BookingService {
    private final Ticket ticket;

    BookingService(Ticket ticket) { this.ticket = ticket; }

    String book() { return ticket.id; }
}
```

```java
var booking = ctx.getBean(BookingService.class);
System.out.println(booking.book());   // 7f3a...
System.out.println(booking.book());   // 7f3a... cùng id
```

Vì sao `Ticket` là prototype mà id không đổi? Vì **tiêm chỉ xảy ra một lần**, lúc tạo `BookingService`. Singleton được tạo một lần, nên nó nhận đúng một `Ticket` và giữ mãi. Prototype chỉ có nghĩa "mỗi lần container được hỏi thì tạo mới", nhưng container chỉ được hỏi một lần.

Quy tắc chung: **bean có vòng đời ngắn hơn không thể tiêm trực tiếp vào bean có vòng đời dài hơn.** Phải có một cơ chế để mỗi lần dùng lại hỏi container.

---

## 2.2 Cách 1: ObjectProvider

```java
@Service
class BookingService {
    private final ObjectProvider<Ticket> tickets;

    BookingService(ObjectProvider<Ticket> tickets) { this.tickets = tickets; }

    String book() {
        Ticket t = tickets.getObject();   // mỗi lần gọi là một Ticket mới
        return t.id;
    }
}
```

Cách này rõ ràng nhất: người đọc thấy ngay `Ticket` được lấy mỗi lần. Đây là cách khuyên dùng.

`getObject` còn nhận tham số để truyền vào constructor của prototype:

```java
Ticket t = tickets.getObject("VIP");    // gọi constructor Ticket(String type)
```

---

## 2.3 Cách 2: scoped proxy

```java
@Component
@Scope(value = "prototype", proxyMode = ScopedProxyMode.TARGET_CLASS)
class Ticket { ... }
```

Spring tiêm vào `BookingService` một **proxy** thay cho `Ticket` thật. Mỗi lần gọi method trên proxy, proxy hỏi container lấy object thật rồi chuyển lời gọi sang đó.

```text
BookingService ──► Ticket proxy ──getBean──► Ticket mới
```

Ưu điểm: `BookingService` không cần biết gì, vẫn tiêm `Ticket` như bình thường.

Nhược điểm cần cẩn thận: với prototype, **mỗi lần gọi method là một object mới**:

```java
ticket.setSeat("A1");
ticket.getSeat();     // null: đây là object Ticket khác
```

Vì vậy scoped proxy hợp với scope `request` và `session` hơn là prototype. `proxyMode` có hai giá trị: `TARGET_CLASS` dùng CGLIB, `INTERFACES` dùng JDK proxy và yêu cầu bean có interface.

---

## 2.4 Cách 3: lookup method

```java
@Service
abstract class BookingService {
    String book() {
        return createTicket().id;
    }

    @Lookup
    protected abstract Ticket createTicket();
}
```

Spring tạo class con của `BookingService` bằng CGLIB và cài đặt `createTicket` để trả về `getBean(Ticket.class)`. Method có thể không `abstract`, Spring vẫn ghi đè.

Hạn chế: `@Lookup` **không chạy với bean tạo bằng `@Bean`**, vì Spring không kiểm soát được lệnh `new` trong method. Cách này ít gặp trong code mới.

---

## 2.5 Cách 4: Provider của jakarta.inject

Nếu thêm thư viện `jakarta.inject-api`, có thể dùng `Provider<T>`:

```java
BookingService(Provider<Ticket> tickets) { }
...
tickets.get();
```

Hoạt động giống `ObjectProvider.getObject`, nhưng là chuẩn Java chung, không gắn với Spring. Ít tính năng hơn `ObjectProvider`.

---

## 2.6 Scope web trong singleton

Cùng vấn đề xảy ra với bean `request` tiêm vào controller singleton. Lời giải là scoped proxy, và Spring đã bật sẵn với `@RequestScope`, `@SessionScope`:

```java
@Component
@RequestScope           // proxyMode = TARGET_CLASS có sẵn
class CurrentUser {
    private String username;
}

@RestController
class ProfileController {
    private final CurrentUser currentUser;     // thực chất là proxy

    ProfileController(CurrentUser currentUser) { this.currentUser = currentUser; }

    @GetMapping("/me")
    String me() {
        return currentUser.getUsername();      // proxy tìm CurrentUser của request hiện tại
    }
}
```

Mỗi request có một `CurrentUser` riêng, dù controller chỉ có một. Proxy biết request hiện tại nhờ `RequestContextHolder` lưu request theo thread.

Thiếu `proxyMode` khi dùng `@Scope("request")` thì Spring báo lỗi ngay lúc khởi động: `Scope 'request' is not active for the current thread`.

---

## 2.7 So sánh các cách

| Cách | Ưu điểm | Nhược điểm | Hợp với |
|---|---|---|---|
| `ObjectProvider` | Rõ ràng, nhiều tính năng | Code phụ thuộc API Spring | Prototype |
| Scoped proxy | Code dùng không đổi | Mỗi lời gọi một object với prototype, khó hiểu | `request`, `session` |
| `@Lookup` | Không cần tiêm gì thêm | Class phải được CGLIB kế thừa, không dùng với `@Bean` | Code cũ |
| `Provider` | Chuẩn chung | Cần thêm thư viện | Code muốn độc lập với Spring |
| `ApplicationContext.getBean` | Đơn giản | Service Locator | Tránh dùng |

---

## 2.8 Câu hỏi ôn tập

1. Vì sao bean prototype tiêm vào singleton lại chỉ có một object?
2. Phát biểu quy tắc chung về việc tiêm bean có vòng đời khác nhau.
3. Viết lại `BookingService` dùng `ObjectProvider`.
4. Scoped proxy với prototype có bẫy gì?
5. Vì sao `@Lookup` không chạy với bean tạo bằng `@Bean`?
6. Controller singleton dùng bean scope `request` thế nào mà mỗi request vẫn có object riêng?
