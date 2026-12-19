# 1. Test double và mock

## Mục lục

1. [Vì sao cần mock](#11-vì-sao-cần-mock)
2. [Các loại test double](#12-các-loại-test-double)
3. [Ví dụ dùng xuyên suốt](#13-ví-dụ-dùng-xuyên-suốt)
4. [Cài đặt và tạo mock](#14-cài-đặt-và-tạo-mock)
5. [Giá trị mặc định của mock](#15-giá-trị-mặc-định-của-mock)
6. [Giới hạn](#16-giới-hạn)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Vì sao cần mock

`OrderService.place` cần cơ sở dữ liệu, cổng thanh toán và máy chủ email. Test với hệ thống thật:

- **Chậm**: kết nối mạng, cơ sở dữ liệu.
- **Không ổn định**: mạng lỗi thì test hỏng dù code đúng.
- **Có tác dụng thật**: trừ tiền thật, gửi email thật.
- **Khó tạo tình huống**: làm sao để cổng thanh toán từ chối đúng lúc cần?

Mock là đối tượng **giả** thay cho phụ thuộc. Test kiểm soát hoàn toàn nó trả về gì, và kiểm tra code đã gọi nó thế nào.

---

## 1.2 Các loại test double

| Loại | Đặc điểm | Ví dụ |
|---|---|---|
| Dummy | Chỉ để lấp tham số, không dùng | `null` hoặc đối tượng rỗng |
| Stub | Trả về giá trị dựng sẵn | Cổng thanh toán luôn trả `true` |
| Fake | Cài đặt thật nhưng đơn giản | Repository lưu trong `HashMap` |
| Mock | Ghi lại lời gọi để kiểm tra | Kiểm tra email đã được gửi đúng một lần |
| Spy | Đối tượng thật, ghi lại lời gọi, ghi đè vài phương thức | `spy(new ArrayList<>())` |

Mockito tạo được stub, mock, spy. Trong thực tế mọi người gọi chung là "mock".

---

## 1.3 Ví dụ dùng xuyên suốt

```java
record Order(String id, String email, int total) {}

interface OrderRepository { Optional<Order> findById(String id); Order save(Order o); }
interface PaymentGateway  { boolean charge(String email, int amount); }
interface EmailSender     { void send(String to, String subject); }

class OrderService {
    private final OrderRepository repo; private final PaymentGateway pay; private final EmailSender mail;
    OrderService(OrderRepository repo, PaymentGateway pay, EmailSender mail) { ... }

    Order place(String email, int total) {
        if (total <= 0) throw new IllegalArgumentException("total phai duong");
        if (!pay.charge(email, total)) throw new IllegalStateException("thanh toan that bai");
        Order saved = repo.save(new Order(UUID.randomUUID().toString(), email, total));
        mail.send(email, "Don hang " + saved.id());
        return saved;
    }
}
```

Phụ thuộc là **interface**, nhận qua **constructor**. Đây là thiết kế dễ test. Lớp tự `new` phụ thuộc bên trong thì không thay được bằng mock.

---

## 1.4 Cài đặt và tạo mock

```xml
<dependency>
  <groupId>org.mockito</groupId>
  <artifactId>mockito-junit-jupiter</artifactId>
  <version>5.25.0</version>
  <scope>test</scope>
</dependency>
```

`mockito-junit-jupiter` kéo theo `mockito-core` và cung cấp `MockitoExtension`.

```java
@ExtendWith(MockitoExtension.class)
class OrderServiceTest {
    @Mock OrderRepository repo;
    @Mock PaymentGateway pay;
    @Mock EmailSender mail;
    @InjectMocks OrderService service;
}
```

| Annotation | Tác dụng |
|---|---|
| `@Mock` | Tạo mock cho trường |
| `@InjectMocks` | Tạo đối tượng thật, tiêm các mock vào qua constructor, setter hoặc trường |
| `@Captor` | Tạo `ArgumentCaptor`, ghi chú 3 |
| `@Spy` | Tạo spy, ghi chú 4 |

Không dùng annotation thì gọi `mock(PaymentGateway.class)`.

Quên `@ExtendWith(MockitoExtension.class)`, kết quả thật:

```text
forgotExtension() [X] Cannot invoke "Repo.find(int)" because "this.repo" is null
```

Không có extension thì không ai khởi tạo các trường `@Mock`.

---

## 1.5 Giá trị mặc định của mock

Gọi mock chưa được stub, kết quả thật:

```text
charge=false find=Optional.empty save=null
```

| Kiểu trả về | Mặc định |
|---|---|
| `boolean`, số | `false`, `0` |
| `Optional` | `Optional.empty()` |
| Collection | Collection rỗng |
| Đối tượng khác | `null` |
| `void` | Không làm gì |

---

## 1.6 Giới hạn

Mockito 5 dùng **inline mock maker** mặc định, mock được cả lớp `final` và phương thức static. Kết quả thật:

```java
final class TaxCalc { int tax(int x) { return x / 10; } static int rate() { return 10; } }

TaxCalc c = mock(TaxCalc.class);
when(c.tax(100)).thenReturn(99);          // qua

try (var m = mockStatic(TaxCalc.class)) {
    m.when(TaxCalc::rate).thenReturn(5);  // trong khối: 5
}
assertEquals(10, TaxCalc.rate());          // ngoài khối: lại là 10
```

Không mock được, kết quả thật:

```text
Cannot mock/spy class java.lang.String
Mockito cannot mock/spy because :
 - Cannot mock primitive wrapper types, String, Class, or WeakReference
```

---

## 1.7 Câu hỏi ôn tập

1. Kể bốn lý do không test với phụ thuộc thật.
2. Phân biệt dummy, stub, fake, mock, spy.
3. Thiết kế lớp thế nào để dễ thay phụ thuộc bằng mock?
4. `@Mock` và `@InjectMocks` làm gì?
5. Quên `MockitoExtension` thì lỗi gì?
6. Mock chưa stub trả về gì cho `boolean`, `Optional`, đối tượng?
7. Mockito 5 mock được lớp final không? Không mock được kiểu nào?
