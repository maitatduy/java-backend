# 4. Phụ thuộc vòng tròn và thiết kế

## Mục lục

1. [Phụ thuộc vòng tròn là gì](#41-phụ-thuộc-vòng-tròn-là-gì)
2. [Vòng tròn qua constructor](#42-vòng-tròn-qua-constructor)
3. [Vòng tròn qua setter và field](#43-vòng-tròn-qua-setter-và-field)
4. [Cách phá vòng](#44-cách-phá-vòng)
5. [Spring Boot chặn vòng tròn mặc định](#45-spring-boot-chặn-vòng-tròn-mặc-định)
6. [Dấu hiệu thiết kế DI xấu](#46-dấu-hiệu-thiết-kế-di-xấu)
7. [Câu hỏi ôn tập](#47-câu-hỏi-ôn-tập)

---

## 4.1 Phụ thuộc vòng tròn là gì

Hai hoặc nhiều bean phụ thuộc lẫn nhau tạo thành vòng:

```text
A ──► B ──► A
A ──► B ──► C ──► A
```

```java
@Component
class OrderService {
    OrderService(CustomerService customers) { }
}

@Component
class CustomerService {
    CustomerService(OrderService orders) { }
}
```

---

## 4.2 Vòng tròn qua constructor

Với constructor injection, vòng tròn **không thể giải**: muốn tạo `OrderService` phải có `CustomerService`, muốn tạo `CustomerService` phải có `OrderService`. Spring dừng ngay khi khởi động:

```text
BeanCurrentlyInCreationException: Error creating bean with name 'orderService':
Requested bean is currently in creation: Is there an unresolvable circular reference?
```

Đây là **ưu điểm** của constructor injection: vòng tròn là dấu hiệu thiết kế có vấn đề, và bạn được báo ngay.

---

## 4.3 Vòng tròn qua setter và field

Với setter hoặc field injection, Spring có thể xử lý được vòng tròn giữa các bean singleton:

1. Tạo object `OrderService` bằng constructor rỗng, chưa tiêm gì.
2. Đặt một tham chiếu sớm của object này vào bộ nhớ đệm.
3. Tiêm phụ thuộc cho `OrderService`, cần `CustomerService`.
4. Tạo `CustomerService`, cần `OrderService`, lấy tham chiếu sớm ở bước 2.
5. `CustomerService` xong, quay lại tiêm vào `OrderService`.

Cơ chế này gọi là **early reference** dựa trên bộ đệm ba tầng của `DefaultSingletonBeanRegistry`. Nó chỉ chạy được với singleton. Hai bean prototype phụ thuộc vòng tròn vẫn báo lỗi.

Chạy được không có nghĩa là nên viết như vậy. Vòng tròn vẫn là dấu hiệu hai class dính nhau quá chặt.

---

## 4.4 Cách phá vòng

Theo thứ tự nên ưu tiên:

**1. Tách phần dùng chung ra class thứ ba.** Thường hai class phụ thuộc nhau vì cùng cần một nhóm logic. Đưa logic đó ra ngoài:

```text
Trước:  OrderService ◄──► CustomerService
Sau:    OrderService ──► PricingService ◄── CustomerService
```

**2. Dùng sự kiện.** Một bên phát sự kiện, bên kia lắng nghe, không bên nào giữ tham chiếu tới bên kia:

```java
@Component
class OrderService {
    private final ApplicationEventPublisher events;
    OrderService(ApplicationEventPublisher events) { this.events = events; }

    void place(Order o) {
        events.publishEvent(new OrderPlacedEvent(o.customerId()));
    }
}

@Component
class CustomerService {
    @EventListener
    void on(OrderPlacedEvent e) { /* cộng điểm cho khách */ }
}
```

**3. Tiêm muộn bằng `@Lazy`.** Spring tiêm một proxy thay cho object thật, object thật chỉ được tạo khi gọi method lần đầu:

```java
@Component
class OrderService {
    OrderService(@Lazy CustomerService customers) { }
}
```

**4. Dùng `ObjectProvider`.** Lấy bean khi cần thay vì lúc tạo.

Cách 3 và 4 chỉ là giải pháp tạm. Chúng che vòng tròn chứ không bỏ được vòng tròn.

---

## 4.5 Spring Boot chặn vòng tròn mặc định

Từ Spring Boot 2.6, ứng dụng Boot **từ chối mọi phụ thuộc vòng tròn**, kể cả qua setter hoặc field, với thông báo:

```text
The dependencies of some of the beans in the application context form a cycle
```

Có thể bật lại bằng `spring.main.allow-circular-references=true`, nhưng đội ngũ Spring khuyên sửa thiết kế thay vì bật cờ này. Với Spring Framework thuần trong module này, vòng tròn qua setter vẫn được cho phép mặc định.

---

## 4.6 Dấu hiệu thiết kế DI xấu

| Dấu hiệu | Vấn đề | Hướng sửa |
|---|---|---|
| Constructor có từ bảy tham số trở lên | Class làm quá nhiều việc | Tách class theo trách nhiệm |
| Phụ thuộc vòng tròn | Hai class dính nhau | Tách class thứ ba, dùng sự kiện |
| `@Autowired ApplicationContext` để gọi `getBean` | Service Locator | Tiêm thẳng phụ thuộc |
| `new` một service bên trong bean | Bỏ qua container, mất proxy, mất cấu hình | Để Spring tiêm |
| Field `static` có `@Autowired` | Spring không tiêm field static | Dùng field instance |
| Phụ thuộc vào class cài đặt thay vì interface | Khó thay thế, dễ lỗi với JDK proxy | Phụ thuộc vào interface |

Lỗi `new` một service bên trong bean đặc biệt nguy hiểm vì không báo lỗi gì: object tạo bằng `new` không có `@Transactional`, không có aspect, không được tiêm phụ thuộc, mọi field `@Autowired` của nó đều là `null`.

---

## 4.7 Câu hỏi ôn tập

1. Vì sao phụ thuộc vòng tròn qua constructor không thể giải được?
2. Spring xử lý vòng tròn qua setter bằng cơ chế nào? Vì sao không áp dụng được cho prototype?
3. Nêu bốn cách phá phụ thuộc vòng tròn. Cách nào nên ưu tiên?
4. `@Lazy` trên tham số constructor hoạt động thế nào?
5. Spring Boot xử lý phụ thuộc vòng tròn khác Spring Framework thuần ra sao?
6. Vì sao `new` một service bên trong bean là lỗi nguy hiểm?
