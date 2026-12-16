# 3. Container tìm phụ thuộc thế nào

## Mục lục

1. [Quy trình tìm bean](#31-quy-trình-tìm-bean)
2. [Tìm theo kiểu](#32-tìm-theo-kiểu)
3. [Khi có nhiều ứng viên](#33-khi-có-nhiều-ứng-viên)
4. [Phụ thuộc tùy chọn](#34-phụ-thuộc-tùy-chọn)
5. [ObjectProvider](#35-objectprovider)
6. [Tiêm List và Map](#36-tiêm-list-và-map)
7. [Thứ tự trong List](#37-thứ-tự-trong-list)
8. [Tiêm chính container](#38-tiêm-chính-container)
9. [Câu hỏi ôn tập](#39-câu-hỏi-ôn-tập)

---

## 3.1 Quy trình tìm bean

Với mỗi điểm cần tiêm, như một tham số constructor, Spring đi qua các bước:

```text
1. Tìm mọi bean có kiểu gán được cho tham số
2. Không có ứng viên    → lỗi, trừ khi phụ thuộc là tùy chọn
3. Đúng một ứng viên    → dùng luôn
4. Nhiều ứng viên       → lọc theo @Qualifier
                         → chọn bean @Primary
                         → chọn bean có tên trùng tên tham số
                         → chọn theo @Priority
5. Vẫn còn nhiều        → NoUniqueBeanDefinitionException
```

Thứ tự lọc ở bước 4 đáng nhớ vì hay được hỏi khi phỏng vấn. `@Qualifier` và `@Primary` sẽ học kỹ ở phần 02.

---

## 3.2 Tìm theo kiểu

"Gán được" nghĩa là theo quy tắc kế thừa của Java:

```java
interface PaymentMethod { }
class CardPayment implements PaymentMethod { }

class Checkout {
    Checkout(PaymentMethod pm) { }   // CardPayment là ứng viên
}
```

Spring còn so khớp cả **generic**: tham số `Repository<User>` chỉ nhận bean cài đặt `Repository<User>`, không nhận `Repository<Order>`.

Tìm theo kiểu khác với Java thuần ở một điểm: kiểu thật của bean có thể là **proxy**. Nếu bean bị bọc bằng JDK proxy, kiểu của nó chỉ là interface, không phải class cài đặt. Phần 05 sẽ giải thích chi tiết.

---

## 3.3 Khi có nhiều ứng viên

```java
@Component class CardPayment implements PaymentMethod { }
@Component class CashPayment implements PaymentMethod { }

@Component
class Checkout {
    Checkout(PaymentMethod pm) { }
}
```

```text
NoUniqueBeanDefinitionException: No qualifying bean of type 'PaymentMethod' available:
expected single matching bean but found 2: cardPayment,cashPayment
```

Các cách sửa:

| Cách | Viết |
|---|---|
| Đổi tên tham số trùng tên bean | `Checkout(PaymentMethod cardPayment)` |
| Đánh dấu bean mặc định | `@Primary` trên `CardPayment` |
| Chỉ định tại chỗ tiêm | `Checkout(@Qualifier("cashPayment") PaymentMethod pm)` |
| Nhận tất cả | `Checkout(List<PaymentMethod> all)` |

Cách đổi tên tham số hoạt động được là nhờ `maven.compiler.parameters` giữ lại tên tham số trong bytecode. Cách này dễ vỡ khi đổi tên, nên ưu tiên `@Qualifier` hoặc `@Primary`.

---

## 3.4 Phụ thuộc tùy chọn

Đôi khi một bean có thể có hoặc không. Có bốn cách diễn đạt:

```java
// 1. required = false: không có bean thì setter không được gọi
@Autowired(required = false)
void setCache(Cache cache) { this.cache = cache; }

// 2. Optional
OrderService(Optional<Cache> cache) {
    this.cache = cache.orElse(new NoCache());
}

// 3. @Nullable: không có bean thì nhận null
OrderService(@Nullable Cache cache) { }

// 4. ObjectProvider, xem mục sau
OrderService(ObjectProvider<Cache> cache) { }
```

Với constructor injection, `Optional` là cách rõ ràng nhất. `@Nullable` ở đây là `org.springframework.lang.Nullable`.

---

## 3.5 ObjectProvider

`ObjectProvider<T>` là một "người đi lấy bean hộ", rất linh hoạt:

```java
@Service
class ReportService {
    private final ObjectProvider<Formatter> formatters;

    ReportService(ObjectProvider<Formatter> formatters) {
        this.formatters = formatters;
    }

    void print() {
        Formatter f = formatters.getIfAvailable(PlainFormatter::new);
        formatters.ifAvailable(x -> System.out.println("Có formatter"));
        formatters.orderedStream().forEach(System.out::println);
    }
}
```

| Method | Ý nghĩa |
|---|---|
| `getObject()` | Lấy bean, lỗi nếu không có hoặc có nhiều |
| `getIfAvailable()` | Lấy bean hoặc trả `null` |
| `getIfAvailable(supplier)` | Lấy bean hoặc dùng giá trị mặc định |
| `getIfUnique()` | Chỉ lấy khi có đúng một |
| `orderedStream()` | Stream mọi bean theo `@Order` |

Hai điểm đặc biệt:

- **Lấy muộn:** bean chỉ được tìm khi gọi method, không phải lúc tạo `ReportService`. Hữu ích khi cần bean prototype mới mỗi lần, phần 03.
- **Không bao giờ ném lỗi lúc tiêm**, kể cả khi không có bean nào.

---

## 3.6 Tiêm List và Map

Khi cần **tất cả** bean của một kiểu, khai báo `List`, `Set` hoặc `Map`:

```java
@Component
class PaymentRouter {
    private final Map<String, PaymentMethod> byName;

    PaymentRouter(List<PaymentMethod> all, Map<String, PaymentMethod> byName) {
        System.out.println(all.size());          // 2
        System.out.println(byName.keySet());     // [cardPayment, cashPayment]
        this.byName = byName;
    }

    void pay(String method) {
        byName.get(method).pay();
    }
}
```

`Map<String, T>` có khóa là tên bean. Đây là cách gọn để cài **Strategy pattern**: thêm một cách thanh toán mới chỉ cần thêm một class `@Component`, không sửa `PaymentRouter`.

Nếu không có bean nào, Spring báo lỗi như thiếu bean đơn. Muốn nhận danh sách rỗng, dùng `Optional<List<T>>` hoặc `ObjectProvider`.

---

## 3.7 Thứ tự trong List

Mặc định thứ tự trong `List` theo thứ tự đăng ký bean, không đảm bảo. Dùng `@Order` để cố định:

```java
@Component @Order(1) class AuthFilter implements Filter { }
@Component @Order(2) class LogFilter implements Filter { }
```

Số nhỏ đứng trước. Có thể cài đặt interface `Ordered` thay cho annotation khi thứ tự cần tính lúc chạy.

Lưu ý: `@Order` chỉ ảnh hưởng thứ tự trong `List` và `orderedStream`. Nó **không** quyết định bean nào được chọn khi tiêm một bean đơn, cũng không quyết định thứ tự tạo bean.

---

## 3.8 Tiêm chính container

Một số đối tượng của container cũng tiêm được như bean thường:

```java
@Component
class Info {
    Info(ApplicationContext ctx, Environment env, ResourceLoader loader) { }
}
```

Chỉ dùng khi thật sự cần, ví dụ đọc cấu hình động hoặc phát sự kiện. Lạm dụng `ApplicationContext` dẫn tới Service Locator như đã nói ở phần 00.

---

## 3.9 Câu hỏi ôn tập

1. Khi có nhiều ứng viên cho một tham số, Spring lọc theo thứ tự nào?
2. Vì sao đặt tên tham số trùng tên bean lại giúp Spring chọn đúng? Cần điều kiện gì?
3. Nêu bốn cách khai báo phụ thuộc tùy chọn.
4. `ObjectProvider` khác tiêm trực tiếp ở điểm nào?
5. Tiêm `Map<String, PaymentMethod>` thì khóa của Map là gì? Ứng dụng vào pattern nào?
6. `@Order` ảnh hưởng tới những gì và không ảnh hưởng tới những gì?
