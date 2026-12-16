# 4. Dùng enum và record trong thực tế

## Mục lục

1. [Record làm DTO](#41-record-làm-dto)
2. [Record làm value object](#42-record-làm-value-object)
3. [Record hay class](#43-record-hay-class)
4. [Sealed interface với record](#44-sealed-interface-với-record)
5. [Máy trạng thái bằng enum](#45-máy-trạng-thái-bằng-enum)
6. [Local record và record tạm](#46-local-record-và-record-tạm)
7. [Câu hỏi ôn tập](#47-câu-hỏi-ôn-tập)

---

## 4.1 Record làm DTO

**DTO**, Data Transfer Object, là object chỉ để chuyển dữ liệu giữa các tầng hoặc qua mạng. Record rất hợp:

```java
public record CreateOrderRequest(
        @NotNull Long customerId,
        @NotEmpty List<OrderItemRequest> items,
        String note
) { }

public record OrderItemRequest(@NotNull Long productId, @Positive int quantity) { }

public record OrderResponse(
        Long id,
        OrderStatus status,
        BigDecimal total,
        LocalDateTime createdAt
) {
    public static OrderResponse from(Order order) {
        return new OrderResponse(order.getId(), order.getStatus(), order.getTotal(), order.getCreatedAt());
    }
}
```

Spring Boot với Jackson từ phiên bản 2.12 đọc và ghi JSON cho record trực tiếp. Bean Validation như `@NotNull` đặt được ngay trên thành phần record.

---

## 4.2 Record làm value object

**Value object** là object được xác định bởi **giá trị**, không có danh tính riêng: tiền, email, tọa độ, khoảng thời gian.

```java
public record Money(BigDecimal amount, Currency currency) {
    public Money {
        Objects.requireNonNull(amount);
        Objects.requireNonNull(currency);
        if (amount.signum() < 0) throw new IllegalArgumentException("Tiền âm");
        amount = amount.setScale(currency.getDefaultFractionDigits(), RoundingMode.HALF_UP);
    }

    public Money plus(Money other) {
        if (!currency.equals(other.currency)) throw new IllegalArgumentException("Khác loại tiền");
        return new Money(amount.add(other.amount), currency);
    }
}
```

Lợi ích so với dùng `BigDecimal` và `String` rời rạc:

- Không thể tạo tiền âm hay sai định dạng: kiểm tra một lần trong constructor.
- Method nhận `Money` thay vì `BigDecimal` và `String`, không truyền nhầm thứ tự.
- `equals` đúng theo giá trị, dùng được làm khóa `Map`.

---

## 4.3 Record hay class

| Dùng record | Dùng class |
|---|---|
| Dữ liệu bất biến | Trạng thái thay đổi theo thời gian |
| DTO, request, response | Entity JPA |
| Value object | Object có danh tính, như `User` có id |
| Khóa `Map` ghép nhiều giá trị | Cần kế thừa |
| Kết quả trả về nhiều giá trị | Cần ẩn bớt dữ liệu bên trong |

**Không dùng record cho entity JPA**: JPA cần constructor không tham số, field không `final` để gán sau, và proxy kế thừa class. Record không đáp ứng được những điều đó.

So sánh với Lombok:

| | Record | Lombok `@Value` | Lombok `@Data` |
|---|---|---|---|
| Có sẵn trong Java | Có | Thư viện ngoài | Thư viện ngoài |
| Bất biến | Có | Có | Không |
| Accessor | `name()` | `getName()` | `getName()`, `setName()` |
| Kế thừa | Không | Không | Có |

Với code mới, ưu tiên record cho dữ liệu bất biến.

---

## 4.4 Sealed interface với record

Kết hợp sealed interface, học ở phần 11 và 13, với record để mô hình hóa **một tập kiểu đóng**:

```java
public sealed interface PaymentResult permits Success, Failed, Pending { }

public record Success(String transactionId, BigDecimal amount) implements PaymentResult { }
public record Failed(String errorCode, String message) implements PaymentResult { }
public record Pending(String redirectUrl) implements PaymentResult { }
```

Xử lý với Java 17 bằng pattern matching cho `instanceof`:

```java
String describe(PaymentResult r) {
    if (r instanceof Success s) return "Thành công: " + s.transactionId();
    if (r instanceof Failed f) return "Lỗi " + f.errorCode() + ": " + f.message();
    if (r instanceof Pending p) return "Chuyển hướng tới " + p.redirectUrl();
    throw new IllegalStateException();
}
```

Từ Java 21, `switch` với pattern kiểm tra đủ mọi trường hợp và còn **tách thành phần** của record:

```java
return switch (r) {
    case Success(var id, var amount) -> "Thành công: " + id;
    case Failed(var code, var msg) -> "Lỗi " + code;
    case Pending(var url) -> "Chuyển hướng";
};
```

Mẫu này rất hợp cho kết quả gọi API bên ngoài, sự kiện trong hệ thống, lệnh xử lý.

---

## 4.5 Máy trạng thái bằng enum

Enum diễn tả rất tốt **trạng thái và các bước chuyển hợp lệ**:

```java
public enum OrderStatus {
    PENDING, PAID, SHIPPED, DELIVERED, CANCELLED;

    private static final Map<OrderStatus, Set<OrderStatus>> TRANSITIONS = new EnumMap<>(OrderStatus.class);
    static {
        TRANSITIONS.put(PENDING, EnumSet.of(PAID, CANCELLED));
        TRANSITIONS.put(PAID, EnumSet.of(SHIPPED, CANCELLED));
        TRANSITIONS.put(SHIPPED, EnumSet.of(DELIVERED));
        TRANSITIONS.put(DELIVERED, EnumSet.noneOf(OrderStatus.class));
        TRANSITIONS.put(CANCELLED, EnumSet.noneOf(OrderStatus.class));
    }

    public boolean canMoveTo(OrderStatus next) {
        return TRANSITIONS.get(this).contains(next);
    }
}

public void ship(Order order) {
    if (!order.getStatus().canMoveTo(OrderStatus.SHIPPED)) {
        throw new IllegalStateException("Không thể giao đơn ở trạng thái " + order.getStatus());
    }
    order.setStatus(OrderStatus.SHIPPED);
}
```

```text
PENDING ──> PAID ──> SHIPPED ──> DELIVERED
   │          │
   └──────────┴──> CANCELLED
```

Mọi quy tắc chuyển trạng thái nằm ở **một chỗ**, dễ đọc và dễ test.

---

## 4.6 Local record và record tạm

Record khai báo được **bên trong method**, tiện để nhóm dữ liệu tạm:

```java
List<String> topCustomers(List<Order> orders) {
    record CustomerTotal(String name, BigDecimal total) { }

    Map<String, BigDecimal> totals = new HashMap<>();
    for (Order o : orders) {
        totals.merge(o.getCustomerName(), o.getTotal(), BigDecimal::add);
    }

    List<CustomerTotal> list = new ArrayList<>();
    totals.forEach((name, total) -> list.add(new CustomerTotal(name, total)));
    list.sort(Comparator.comparing(CustomerTotal::total).reversed());

    return list.stream().limit(3).map(CustomerTotal::name).toList();
}
```

Record làm khóa `Map` ghép nhiều giá trị:

```java
record StockKey(long productId, long warehouseId) { }
Map<StockKey, Integer> stock = new HashMap<>();
stock.put(new StockKey(1, 10), 50);
stock.get(new StockKey(1, 10));         // 50
```

Không cần ghép chuỗi kiểu `"1-10"` làm khóa nữa.

---

## 4.7 Câu hỏi ôn tập

1. DTO là gì? Vì sao record hợp làm DTO?
2. Value object là gì? Cho ví dụ với `Money`.
3. Vì sao không dùng record làm entity JPA?
4. So sánh record với Lombok `@Value` và `@Data`.
5. Sealed interface kết hợp record dùng để mô hình hóa gì?
6. Viết enum `OrderStatus` với method `canMoveTo`.
7. Local record là gì? Dùng khi nào?
8. Vì sao record là khóa `Map` tốt hơn chuỗi ghép?
