# 1. Cơ bản về enum

## Mục lục

1. [Vì sao cần enum](#11-vì-sao-cần-enum)
2. [Khai báo enum](#12-khai-báo-enum)
3. [Method có sẵn](#13-method-có-sẵn)
4. [So sánh enum](#14-so-sánh-enum)
5. [Enum trong switch](#15-enum-trong-switch)
6. [Enum thật ra là gì](#16-enum-thật-ra-là-gì)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Vì sao cần enum

Trước Java 5, tập giá trị cố định thường viết bằng hằng số `int`:

```java
public static final int STATUS_PENDING = 0;
public static final int STATUS_PAID = 1;
public static final int STATUS_SHIPPED = 2;

void updateStatus(int status) { ... }

updateStatus(1);        // 1 là gì?
updateStatus(99);       // biên dịch được, nhưng 99 không có nghĩa
updateStatus(MAX_ITEMS);    // nhầm hằng số khác, vẫn biên dịch được
```

Vấn đề:

| Vấn đề | Hậu quả |
|---|---|
| Không an toàn kiểu | Truyền số bất kỳ cũng được |
| In ra khó hiểu | Log thấy `status=1` |
| Không duyệt được | Không có cách lấy "mọi trạng thái" |
| Không gắn được dữ liệu, hành vi | Tên hiển thị, màu sắc phải để ở chỗ khác |

**Enum**, kiểu liệt kê, giải quyết tất cả:

```java
public enum OrderStatus {
    PENDING, PAID, SHIPPED, DELIVERED, CANCELLED
}

void updateStatus(OrderStatus status) { ... }

updateStatus(OrderStatus.PAID);     // rõ ràng
updateStatus(99);                   // lỗi biên dịch
```

Dùng enum cho mọi tập giá trị **cố định, biết trước**: trạng thái đơn hàng, vai trò người dùng, ngày trong tuần, phương thức thanh toán, mức log.

---

## 1.2 Khai báo enum

```java
public enum Day {
    MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY, SUNDAY
}

Day today = Day.MONDAY;
```

Quy tắc:

- Từ khóa `enum` thay cho `class`.
- Tên hằng viết **UPPER_SNAKE_CASE**.
- Các hằng cách nhau bằng dấu phẩy. Nếu sau đó còn field hoặc method thì kết thúc danh sách bằng dấu chấm phẩy.
- Có thể đặt enum trong file riêng, hoặc lồng trong class khác. Enum lồng ngầm là `static`.

---

## 1.3 Method có sẵn

Mọi enum tự động có:

| Method | Ví dụ | Kết quả |
|---|---|---|
| `values()` | `OrderStatus.values()` | Mảng mọi hằng theo thứ tự khai báo |
| `valueOf(String)` | `OrderStatus.valueOf("PAID")` | Hằng `PAID` |
| `name()` | `OrderStatus.PAID.name()` | `"PAID"` |
| `toString()` | `OrderStatus.PAID.toString()` | `"PAID"`, ghi đè được |
| `ordinal()` | `OrderStatus.PAID.ordinal()` | `1`, vị trí bắt đầu từ 0 |
| `compareTo(e)` | `PAID.compareTo(SHIPPED)` | `-1`, so theo `ordinal` |

```java
for (OrderStatus s : OrderStatus.values()) {
    System.out.println(s.ordinal() + ": " + s);
}
```

### valueOf phân biệt hoa thường

```java
OrderStatus.valueOf("paid");
// IllegalArgumentException: No enum constant OrderStatus.paid
```

Khi nhận chuỗi từ người dùng hoặc request:

```java
static Optional<OrderStatus> parse(String s) {
    try {
        return Optional.of(OrderStatus.valueOf(s.strip().toUpperCase()));
    } catch (IllegalArgumentException | NullPointerException e) {
        return Optional.empty();
    }
}
```

### Đừng dựa vào ordinal

`ordinal` thay đổi khi thêm hoặc đổi thứ tự hằng. Không lưu `ordinal` vào database, không dùng nó làm logic nghiệp vụ. Xem ghi chú 2.

---

## 1.4 So sánh enum

Mỗi hằng enum là **duy nhất** trong JVM, nên so sánh bằng **`==`** là đúng và được khuyên dùng:

```java
if (order.getStatus() == OrderStatus.PAID) { ... }
```

| | `==` | `equals` |
|---|---|---|
| Kết quả | Giống nhau | Giống nhau |
| Với `null` bên trái | Không lỗi | NPE nếu gọi `null.equals(...)` |
| Kiểm tra kiểu lúc biên dịch | Có: so `OrderStatus` với `Day` là lỗi | Không |

Enum là ngoại lệ duy nhất mà `==` được khuyên dùng thay cho `equals` khi so sánh object.

---

## 1.5 Enum trong switch

```java
String label = switch (status) {
    case PENDING -> "Chờ thanh toán";
    case PAID -> "Đã thanh toán";
    case SHIPPED -> "Đang giao";
    case DELIVERED -> "Đã giao";
    case CANCELLED -> "Đã hủy";
};
```

Điểm cần nhớ:

- Trong `case` chỉ viết tên hằng `PAID`, không viết `OrderStatus.PAID`.
- `switch` biểu thức, có từ Java 14, với enum **bắt buộc đủ mọi trường hợp** hoặc có `default`. Thêm hằng mới mà quên xử lý thì trình biên dịch báo lỗi. Đây là lợi ích lớn so với hằng `int`.
- `switch` với giá trị `null` ném `NullPointerException`.

---

## 1.6 Enum thật ra là gì

Enum là một **class đặc biệt**. Trình biên dịch biến khai báo enum thành:

```java
public final class OrderStatus extends java.lang.Enum<OrderStatus> {
    public static final OrderStatus PENDING = new OrderStatus("PENDING", 0);
    public static final OrderStatus PAID = new OrderStatus("PAID", 1);
    ...
    private OrderStatus(String name, int ordinal) { super(name, ordinal); }
    public static OrderStatus[] values() { ... }
    public static OrderStatus valueOf(String name) { ... }
}
```

Hệ quả:

| Đặc điểm | Vì sao |
|---|---|
| Không `extends` được class khác | Đã ngầm `extends Enum` |
| Không ai kế thừa enum | Ngầm `final`, trừ khi hằng có thân riêng |
| Không `new` được | Constructor luôn `private` |
| Có field, method, constructor | Vì là class |
| Cài đặt được interface | Như class bình thường |
| Mỗi hằng là một object duy nhất | Tạo một lần khi class được nạp |

---

## 1.7 Câu hỏi ôn tập

1. Hằng số `int` có những vấn đề gì mà enum giải quyết được?
2. `values()`, `valueOf()`, `name()`, `ordinal()` trả về gì?
3. `OrderStatus.valueOf("paid")` cho kết quả gì?
4. Vì sao không nên dựa vào `ordinal`?
5. So sánh enum nên dùng `==` hay `equals`? Vì sao?
6. `switch` biểu thức với enum có lợi gì khi thêm hằng mới?
7. Enum được biên dịch thành gì? Vì sao không `extends` được class khác?
