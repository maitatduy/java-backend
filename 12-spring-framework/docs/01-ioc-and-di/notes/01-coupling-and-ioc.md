# 1. Coupling và IoC

## Mục lục

1. [Coupling là gì](#11-coupling-là-gì)
2. [Bước 1: lập trình theo interface](#12-bước-1-lập-trình-theo-interface)
3. [Bước 2: nhận phụ thuộc từ bên ngoài](#13-bước-2-nhận-phụ-thuộc-từ-bên-ngoài)
4. [Bước 3: ai lắp ráp object](#14-bước-3-ai-lắp-ráp-object)
5. [IoC và DI khác nhau thế nào](#15-ioc-và-di-khác-nhau-thế-nào)
6. [Nguyên tắc Dependency Inversion](#16-nguyên-tắc-dependency-inversion)
7. [Lợi ích khi test](#17-lợi-ích-khi-test)
8. [Câu hỏi ôn tập](#18-câu-hỏi-ôn-tập)

---

## 1.1 Coupling là gì

**Coupling** là mức độ một class phụ thuộc vào chi tiết của class khác. Coupling càng chặt, sửa một chỗ càng kéo theo nhiều chỗ khác.

```java
public class NotificationService {
    private final SmtpEmailSender sender = new SmtpEmailSender();

    public void notifyUser(String to) {
        sender.send(to, "Xin chào");
    }
}
```

`NotificationService` bị gắn chặt với `SmtpEmailSender` theo hai cách:

1. **Biết class cụ thể:** kiểu của field là `SmtpEmailSender`, không phải một khái niệm chung.
2. **Tự tạo object:** lệnh `new` nằm bên trong class.

Muốn gửi qua SMS hoặc dùng bản giả để test, bắt buộc phải sửa `NotificationService`.

---

## 1.2 Bước 1: lập trình theo interface

Tách khái niệm "gửi tin" thành interface:

```java
public interface MessageSender {
    void send(String to, String content);
}

public class SmtpEmailSender implements MessageSender { ... }
public class SmsSender implements MessageSender { ... }
```

```java
public class NotificationService {
    private final MessageSender sender = new SmtpEmailSender();
}
```

Kiểu của field đã là interface, nhưng lệnh `new SmtpEmailSender()` vẫn còn. Coupling mới được gỡ một nửa.

---

## 1.3 Bước 2: nhận phụ thuộc từ bên ngoài

Bỏ lệnh `new`, nhận phụ thuộc qua constructor:

```java
public class NotificationService {
    private final MessageSender sender;

    public NotificationService(MessageSender sender) {
        this.sender = sender;
    }
}
```

Bây giờ `NotificationService` chỉ biết tới interface `MessageSender`. Nó không biết, và không cần biết, object thật là email hay SMS. Đây chính là **Dependency Injection**: phụ thuộc được **tiêm vào** từ bên ngoài thay vì tự tạo bên trong.

---

## 1.4 Bước 3: ai lắp ráp object

Vẫn phải có người gọi `new` và nối các object với nhau. Không có Spring, đó là method `main`:

```java
public static void main(String[] args) {
    MessageSender sender = new SmtpEmailSender();
    NotificationService service = new NotificationService(sender);
    service.notifyUser("duy@example.com");
}
```

Code lắp ráp như thế gọi là **composition root**. Với vài class thì viết tay được. Với hàng trăm class, kèm cấu hình, vòng đời và proxy, việc này trở nên rất nặng. Spring đóng vai trò composition root tự động:

```java
@Component class SmtpEmailSender implements MessageSender { ... }
@Component class NotificationService {
    NotificationService(MessageSender sender) { ... }
}
```

Container thấy `NotificationService` cần một `MessageSender`, tìm bean nào cài đặt interface đó, tạo trước rồi truyền vào.

Điểm quan trọng: **`NotificationService` không thay đổi gì giữa bản có Spring và không có Spring.** Thiết kế tốt tới từ DI, Spring chỉ là công cụ thực hiện việc lắp ráp.

---

## 1.5 IoC và DI khác nhau thế nào

| | IoC | DI |
|---|---|---|
| Là gì | Nguyên lý chung: framework gọi code của bạn, không phải ngược lại | Một kỹ thuật cụ thể để đạt IoC |
| Phạm vi | Rộng: callback, event, template method đều là IoC | Hẹp: chỉ về việc cung cấp phụ thuộc |
| Ví dụ | Servlet container gọi `doGet`, JUnit gọi method `@Test` | Spring truyền `MessageSender` vào constructor |

Câu tóm tắt dễ nhớ: **IoC là "đừng gọi tôi, tôi sẽ gọi bạn". DI là cách Spring áp dụng nguyên lý đó cho việc tạo object.**

Một cách khác để đạt IoC là **Service Locator**, tức class tự hỏi container `ctx.getBean(...)`. Cách này vẫn che giấu phụ thuộc và gắn code với container, nên DI được ưu tiên hơn.

---

## 1.6 Nguyên tắc Dependency Inversion

Chữ D trong SOLID là **Dependency Inversion Principle**:

1. Module cấp cao không phụ thuộc module cấp thấp. Cả hai phụ thuộc vào abstraction.
2. Abstraction không phụ thuộc chi tiết. Chi tiết phụ thuộc abstraction.

```text
Trước:   NotificationService  ───►  SmtpEmailSender

Sau:     NotificationService  ───►  MessageSender  ◄───  SmtpEmailSender
                                                   ◄───  SmsSender
```

Mũi tên phụ thuộc từ `SmtpEmailSender` đã đổi chiều, nó giờ trỏ vào interface. Đó là lý do có chữ "inversion".

DIP là nguyên tắc thiết kế, DI là kỹ thuật, IoC container là công cụ. Ba khái niệm hay bị nhầm lẫn nhưng bổ trợ nhau.

---

## 1.7 Lợi ích khi test

Vì phụ thuộc được truyền vào, test có thể truyền bản giả mà không cần Spring:

```java
class FakeSender implements MessageSender {
    List<String> sent = new ArrayList<>();
    public void send(String to, String content) { sent.add(to); }
}

@Test
void notifyUser_sendsMessage() {
    var fake = new FakeSender();
    var service = new NotificationService(fake);

    service.notifyUser("a@x.com");

    assertEquals(List.of("a@x.com"), fake.sent);
}
```

Test chạy trong vài mili giây, không gửi email thật, không khởi động container. Đây là lợi ích lớn nhất và trực tiếp nhất của DI.

---

## 1.8 Câu hỏi ôn tập

1. Coupling chặt thể hiện qua những dấu hiệu nào trong code?
2. Chỉ đổi kiểu field sang interface đã đủ gỡ coupling chưa? Vì sao?
3. Composition root là gì? Trong ứng dụng Spring, ai đóng vai trò đó?
4. Phân biệt IoC, DI và Dependency Inversion Principle.
5. Vì sao DI giúp viết unit test dễ hơn?
6. Service Locator có phải IoC không? Vì sao DI được ưu tiên hơn?
