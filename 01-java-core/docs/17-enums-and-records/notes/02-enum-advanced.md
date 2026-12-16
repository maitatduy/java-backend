# 2. Enum nâng cao

## Mục lục

1. [Field và constructor](#21-field-và-constructor)
2. [Method trong enum](#22-method-trong-enum)
3. [Method riêng cho từng hằng](#23-method-riêng-cho-từng-hằng)
4. [Enum cài đặt interface](#24-enum-cài-đặt-interface)
5. [EnumMap và EnumSet](#25-enummap-và-enumset)
6. [Lưu enum vào database](#26-lưu-enum-vào-database)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 Field và constructor

Enum gắn được **dữ liệu** cho từng hằng:

```java
public enum PaymentMethod {
    CASH("Tiền mặt", 0),
    CARD("Thẻ ngân hàng", 1.5),
    MOMO("Ví MoMo", 1.0),
    VNPAY("VNPay", 1.2);                        // dấu chấm phẩy kết thúc danh sách

    private final String displayName;
    private final double feePercent;

    PaymentMethod(String displayName, double feePercent) {     // ngầm private
        this.displayName = displayName;
        this.feePercent = feePercent;
    }

    public String getDisplayName() { return displayName; }
    public double getFeePercent() { return feePercent; }
}

PaymentMethod.MOMO.getDisplayName();    // "Ví MoMo"
```

Quy tắc:

- Danh sách hằng phải đứng **đầu tiên** trong thân enum.
- Constructor luôn `private`, ghi `public` là lỗi biên dịch.
- Field nên `final`: enum là hằng số, không nên có trạng thái thay đổi.

---

## 2.2 Method trong enum

```java
public enum OrderStatus {
    PENDING, PAID, SHIPPED, DELIVERED, CANCELLED;

    public boolean isFinal() {
        return this == DELIVERED || this == CANCELLED;
    }

    public boolean canCancel() {
        return this == PENDING || this == PAID;
    }

    public static OrderStatus fromCode(String code) {
        for (OrderStatus s : values()) {
            if (s.name().equalsIgnoreCase(code)) return s;
        }
        throw new IllegalArgumentException("Trạng thái không hợp lệ: " + code);
    }
}

if (order.getStatus().canCancel()) { ... }
```

Đưa logic liên quan **vào trong enum** thay vì rải `if (status == ...)` khắp nơi.

Tra cứu nhanh bằng `Map` khi enum có nhiều hằng:

```java
private static final Map<String, Country> BY_CODE = new HashMap<>();
static {
    for (Country c : values()) BY_CODE.put(c.code, c);
}
public static Country ofCode(String code) { return BY_CODE.get(code); }
```

---

## 2.3 Method riêng cho từng hằng

Mỗi hằng có thể có **thân riêng** ghi đè method trừu tượng:

```java
public enum Operation {
    PLUS("+") {
        @Override public int apply(int a, int b) { return a + b; }
    },
    MINUS("-") {
        @Override public int apply(int a, int b) { return a - b; }
    },
    TIMES("*") {
        @Override public int apply(int a, int b) { return a * b; }
    };

    private final String symbol;
    Operation(String symbol) { this.symbol = symbol; }

    public abstract int apply(int a, int b);
}

Operation.PLUS.apply(2, 3);     // 5
```

Thêm hằng mới mà quên cài đặt `apply` là lỗi biên dịch. Đây là đa hình **bên trong** enum, thay cho `switch` theo hằng.

Mỗi hằng có thân riêng thực chất là một class con ẩn danh: `Operation.PLUS.getClass()` là `Operation$1`. Dùng `getDeclaringClass()` để lấy đúng `Operation`.

Cách ngắn hơn khi đã biết lambda:

```java
public enum Operation {
    PLUS("+", (a, b) -> a + b),
    TIMES("*", (a, b) -> a * b);

    private final String symbol;
    private final IntBinaryOperator op;
    ...
    public int apply(int a, int b) { return op.applyAsInt(a, b); }
}
```

---

## 2.4 Enum cài đặt interface

Enum không `extends` được nhưng `implements` được:

```java
public interface Discount {
    BigDecimal apply(BigDecimal amount);
}

public enum MemberTier implements Discount {
    SILVER {
        public BigDecimal apply(BigDecimal a) { return a.multiply(new BigDecimal("0.95")); }
    },
    GOLD {
        public BigDecimal apply(BigDecimal a) { return a.multiply(new BigDecimal("0.90")); }
    };
}
```

Mẫu **singleton bằng enum**, cách viết singleton được Effective Java khuyên dùng:

```java
public enum IdGenerator {
    INSTANCE;
    private final AtomicLong counter = new AtomicLong();
    public long next() { return counter.incrementAndGet(); }
}

IdGenerator.INSTANCE.next();
```

An toàn với nhiều thread, chống tạo object qua reflection và serialization.

---

## 2.5 EnumMap và EnumSet

Collection chuyên dụng cho enum, **nhanh và gọn** hơn `HashMap`, `HashSet`:

```java
EnumMap<OrderStatus, Integer> countByStatus = new EnumMap<>(OrderStatus.class);
for (Order o : orders) {
    countByStatus.merge(o.getStatus(), 1, Integer::sum);
}
// in theo thứ tự khai báo của enum: {PENDING=2, PAID=5, ...}
```

```java
EnumSet<Day> weekend = EnumSet.of(Day.SATURDAY, Day.SUNDAY);
EnumSet<Day> weekdays = EnumSet.complementOf(weekend);
EnumSet<Day> firstHalf = EnumSet.range(Day.MONDAY, Day.WEDNESDAY);
EnumSet<Day> all = EnumSet.allOf(Day.class);
EnumSet<Day> none = EnumSet.noneOf(Day.class);

if (weekend.contains(today)) { ... }
```

| | `EnumMap`, `EnumSet` | `HashMap`, `HashSet` |
|---|---|---|
| Bên trong | Mảng hoặc dãy bit theo `ordinal` | Bảng băm |
| Tốc độ | Rất nhanh | Nhanh |
| Thứ tự duyệt | Theo khai báo enum | Không đảm bảo |
| Khóa `null` | Không cho phép | Cho phép |

`EnumSet` thay thế cho kiểu "cờ bit" kiểu C như `READ | WRITE`.

---

## 2.6 Lưu enum vào database

Khi ánh xạ enum sang cột database với JPA:

| Cách | Lưu | Đánh giá |
|---|---|---|
| `@Enumerated(EnumType.ORDINAL)` | `0`, `1`, `2` | **Nguy hiểm**: thêm hằng vào giữa làm sai toàn bộ dữ liệu cũ |
| `@Enumerated(EnumType.STRING)` | `"PENDING"`, `"PAID"` | **Nên dùng**: dễ đọc, an toàn khi thêm hằng |
| Field mã riêng và converter | `"P"`, `"D"` | Khi cần mã ngắn cố định, không phụ thuộc tên Java |

Mặc định của JPA là `ORDINAL`, nên **luôn ghi rõ** `EnumType.STRING`:

```java
@Enumerated(EnumType.STRING)
@Column(length = 20)
private OrderStatus status;
```

Với `STRING`, đổi tên hằng trong Java cũng làm dữ liệu cũ không đọc được. Đổi tên enum cần migration dữ liệu.

Khi nhận enum trong JSON, Jackson mặc định ánh xạ theo `name()`, phân biệt hoa thường. Gửi `"paid"` cho trường kiểu `OrderStatus` sẽ báo lỗi 400.

---

## 2.7 Câu hỏi ôn tập

1. Viết enum `PaymentMethod` có tên hiển thị và phí.
2. Constructor của enum có mức truy cập gì?
3. Vì sao nên đưa logic như `canCancel()` vào trong enum?
4. Method riêng cho từng hằng là gì? Lợi ích so với `switch`?
5. Vì sao singleton bằng enum được khuyên dùng?
6. `EnumMap` khác `HashMap` thế nào?
7. Vì sao không nên lưu enum bằng `ordinal` vào database?
8. Mặc định JPA lưu enum theo cách nào?
