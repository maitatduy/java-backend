# 2. Các kiểu tiêm phụ thuộc

## Mục lục

1. [Ba kiểu tiêm](#21-ba-kiểu-tiêm)
2. [Constructor injection](#22-constructor-injection)
3. [Nhiều constructor](#23-nhiều-constructor)
4. [Setter injection](#24-setter-injection)
5. [Field injection](#25-field-injection)
6. [So sánh và lựa chọn](#26-so-sánh-và-lựa-chọn)
7. [Tiêm vào method bất kỳ](#27-tiêm-vào-method-bất-kỳ)
8. [Câu hỏi ôn tập](#28-câu-hỏi-ôn-tập)

---

## 2.1 Ba kiểu tiêm

Spring có ba cách đưa phụ thuộc vào bean:

| Kiểu | Phụ thuộc đi vào qua |
|---|---|
| Constructor injection | Tham số của constructor |
| Setter injection | Method setter có `@Autowired` |
| Field injection | Field có `@Autowired`, Spring gán bằng reflection |

---

## 2.2 Constructor injection

```java
@Service
public class OrderService {
    private final OrderRepository repo;
    private final PaymentGateway payment;

    public OrderService(OrderRepository repo, PaymentGateway payment) {
        this.repo = repo;
        this.payment = payment;
    }
}
```

Ưu điểm:

- **Field có thể `final`:** phụ thuộc không bị đổi sau khi tạo, object an toàn khi dùng đa luồng.
- **Object luôn đầy đủ:** không có lúc nào `OrderService` tồn tại mà thiếu `repo`. Nếu Spring không tìm được bean, ứng dụng dừng ngay lúc khởi động.
- **Phụ thuộc lộ rõ:** nhìn constructor là biết class cần gì.
- **Test không cần Spring:** chỉ cần `new OrderService(fakeRepo, fakePayment)`.
- **Cảnh báo thiết kế:** constructor dài tám, chín tham số là dấu hiệu class làm quá nhiều việc.

Từ Spring 4.3, class chỉ có **một constructor** không cần `@Autowired`.

Kết hợp với Lombok, code còn gọn hơn:

```java
@Service
@RequiredArgsConstructor     // Lombok sinh constructor cho mọi field final
public class OrderService {
    private final OrderRepository repo;
    private final PaymentGateway payment;
}
```

---

## 2.3 Nhiều constructor

Khi class có nhiều constructor, Spring cần biết dùng cái nào:

| Tình huống | Spring làm gì |
|---|---|
| Một constructor | Dùng constructor đó |
| Nhiều constructor, một cái có `@Autowired` | Dùng cái có `@Autowired` |
| Nhiều constructor, không cái nào có `@Autowired`, có constructor không tham số | Dùng constructor không tham số |
| Nhiều constructor, không `@Autowired`, không có constructor không tham số | Lỗi `No default constructor found` |

```java
@Component
public class ReportService {
    private final Formatter formatter;

    @Autowired                                   // bắt buộc vì có hai constructor
    public ReportService(Formatter formatter) { this.formatter = formatter; }

    public ReportService() { this(new PlainFormatter()); }
}
```

---

## 2.4 Setter injection

```java
@Service
public class ReportService {
    private Formatter formatter = new PlainFormatter();   // giá trị mặc định

    @Autowired(required = false)
    public void setFormatter(Formatter formatter) {
        this.formatter = formatter;
    }
}
```

Spring tạo object bằng constructor trước, sau đó gọi setter. Dùng khi:

- Phụ thuộc là **tùy chọn**, class vẫn chạy được với giá trị mặc định.
- Cần **đổi phụ thuộc** sau khi tạo, rất hiếm.
- Phá phụ thuộc vòng tròn khi không sửa thiết kế được, xem ghi chú 4.

Nhược điểm: field không `final` được, và có khoảng thời gian object tồn tại nhưng chưa có phụ thuộc.

---

## 2.5 Field injection

```java
@Service
public class OrderService {
    @Autowired
    private OrderRepository repo;
}
```

Ngắn gọn nhưng có nhiều vấn đề:

- **Không `final` được:** Spring gán sau khi tạo object bằng reflection.
- **Khó test:** không có cách nào truyền bản giả ngoài reflection hoặc dùng framework như Mockito với `@InjectMocks`.
- **Che giấu phụ thuộc:** class có thể có hai mươi field `@Autowired` mà không ai thấy nặng nề.
- **Dễ gặp `NullPointerException`:** tạo object bằng `new OrderService()` thì `repo` là `null`.
- **Gắn chặt với Spring:** class không dùng được nếu không có container.

IntelliJ hiện cảnh báo "Field injection is not recommended". Field injection chỉ còn chấp nhận được trong code test, ví dụ test class của Spring Boot.

---

## 2.6 So sánh và lựa chọn

| Tiêu chí | Constructor | Setter | Field |
|---|---|---|---|
| `final` | Được | Không | Không |
| Bắt buộc có phụ thuộc | Có | Không | Không |
| Test không cần Spring | Dễ | Được | Khó |
| Phụ thuộc vòng tròn | Báo lỗi ngay | Spring xử lý được | Spring xử lý được |
| Khuyên dùng | Mặc định | Phụ thuộc tùy chọn | Tránh |

Quy tắc của chính đội ngũ Spring: **dùng constructor cho phụ thuộc bắt buộc, setter cho phụ thuộc tùy chọn.**

---

## 2.7 Tiêm vào method bất kỳ

`@Autowired` dùng được trên method có tên bất kỳ, không bắt buộc bắt đầu bằng `set`, và có thể có nhiều tham số:

```java
@Autowired
public void init(Formatter formatter, Clock clock) {
    this.formatter = formatter;
    this.clock = clock;
}
```

Trong class `@Configuration`, tham số của method `@Bean` cũng được Spring tự tiêm mà không cần annotation:

```java
@Bean
OrderService orderService(OrderRepository repo, PaymentGateway payment) {
    return new OrderService(repo, payment);
}
```

---

## 2.8 Câu hỏi ôn tập

1. Nêu năm ưu điểm của constructor injection.
2. Khi nào được bỏ `@Autowired` trên constructor?
3. Class có hai constructor, không cái nào có `@Autowired`, và không có constructor rỗng. Điều gì xảy ra?
4. Khi nào setter injection là lựa chọn hợp lý?
5. Vì sao field injection bị khuyên tránh? Nêu ít nhất ba lý do.
6. Tham số của method `@Bean` được tiêm bằng cách nào?
