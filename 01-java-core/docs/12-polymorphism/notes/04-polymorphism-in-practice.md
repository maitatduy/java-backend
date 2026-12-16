# 4. Đa hình trong thực tế

## Mục lục

1. [Lập trình theo kiểu cha](#41-lập-trình-theo-kiểu-cha)
2. [Thay if và switch bằng đa hình](#42-thay-if-và-switch-bằng-đa-hình)
3. [Nguyên tắc mở đóng](#43-nguyên-tắc-mở-đóng)
4. [Mẫu Strategy](#44-mẫu-strategy)
5. [Đa hình trong Spring](#45-đa-hình-trong-spring)
6. [Khi nào không cần đa hình](#46-khi-nào-không-cần-đa-hình)
7. [Câu hỏi ôn tập](#47-câu-hỏi-ôn-tập)

---

## 4.1 Lập trình theo kiểu cha

Nguyên tắc: **khai báo biến, tham số, kiểu trả về bằng kiểu tổng quát nhất đủ dùng**.

```java
ArrayList<String> names = new ArrayList<>();     // phụ thuộc cài đặt cụ thể
List<String> names = new ArrayList<>();          // tốt hơn: chỉ phụ thuộc List

static double total(ArrayList<Item> items)      // chỉ nhận ArrayList
static double total(List<Item> items)           // nhận ArrayList, LinkedList, List.of
static double total(Collection<Item> items)     // nhận cả Set
```

Lợi ích: đổi `ArrayList` sang `LinkedList` hay `CopyOnWriteArrayList` chỉ cần sửa **một dòng** tạo object.

Câu nói nổi tiếng trong sách Design Patterns: **program to an interface, not an implementation**, lập trình theo giao diện, không theo cài đặt. Interface sẽ học ở phần 13.

---

## 4.2 Thay if và switch bằng đa hình

Code dựa vào loại object để rẽ nhánh:

```java
class Shape {
    String type;
    double r, w, h;
}

static double area(Shape s) {
    switch (s.type) {
        case "circle": return Math.PI * s.r * s.r;
        case "rect": return s.w * s.h;
        default: throw new IllegalArgumentException();
    }
}

static double perimeter(Shape s) {
    switch (s.type) { ... }         // lại switch theo type
}
```

Vấn đề: thêm hình tam giác phải tìm và sửa **mọi** `switch` trong dự án, sót một chỗ là lỗi.

Thiết kế lại bằng đa hình:

```java
abstract class Shape {
    abstract double area();
    abstract double perimeter();
}

class Circle extends Shape {
    private final double r;
    Circle(double r) { this.r = r; }
    @Override double area() { return Math.PI * r * r; }
    @Override double perimeter() { return 2 * Math.PI * r; }
}

class Rectangle extends Shape {
    private final double w, h;
    Rectangle(double w, double h) { this.w = w; this.h = h; }
    @Override double area() { return w * h; }
    @Override double perimeter() { return 2 * (w + h); }
}
```

Thêm `Triangle` chỉ cần **thêm một class**. Trình biên dịch còn bắt buộc class mới cài đặt đủ `area` và `perimeter`. Class `abstract` sẽ học ở phần 13.

Quy tắc refactor: **thấy `switch` theo kiểu hoặc loại object lặp lại ở nhiều nơi, hãy nghĩ tới đa hình**.

---

## 4.3 Nguyên tắc mở đóng

**Open Closed Principle**, chữ O trong SOLID: phần mềm nên **mở để mở rộng**, nhưng **đóng để sửa đổi**.

- Mở rộng: thêm hành vi mới bằng cách **thêm class mới**.
- Đóng: **không phải sửa** code cũ đã chạy ổn định và đã được test.

```java
class AreaCalculator {
    double total(List<Shape> shapes) {
        double sum = 0;
        for (Shape s : shapes) sum += s.area();
        return sum;
    }
}
```

`AreaCalculator` không bao giờ phải sửa khi có hình mới. Đa hình chính là công cụ chính để đạt được nguyên tắc này.

---

## 4.4 Mẫu Strategy

**Strategy** là mẫu thiết kế: đóng gói mỗi thuật toán vào một class riêng, cùng kiểu cha, rồi **chọn thuật toán lúc chạy**.

```java
abstract class DiscountPolicy {
    abstract double apply(double amount);
}

class NoDiscount extends DiscountPolicy {
    @Override double apply(double amount) { return amount; }
}

class PercentDiscount extends DiscountPolicy {
    private final double percent;
    PercentDiscount(double percent) { this.percent = percent; }
    @Override double apply(double amount) { return amount * (1 - percent / 100); }
}

class VipDiscount extends DiscountPolicy {
    @Override double apply(double amount) { return amount > 1_000_000 ? amount * 0.8 : amount * 0.9; }
}

class Checkout {
    private final DiscountPolicy policy;
    Checkout(DiscountPolicy policy) { this.policy = policy; }
    double pay(double amount) { return policy.apply(amount); }
}

new Checkout(new PercentDiscount(10)).pay(500_000);     // 450000.0
new Checkout(new VipDiscount()).pay(2_000_000);          // 1600000.0
```

`Checkout` không biết và không cần biết đang dùng chính sách giảm giá nào. Thêm chính sách mới không phải sửa `Checkout`.

Khi học interface và lambda, Strategy còn viết ngắn hơn nữa.

---

## 4.5 Đa hình trong Spring

Spring dựa rất nhiều vào đa hình:

| Chỗ | Đa hình thế nào |
|---|---|
| Dependency injection | Service khai báo phụ thuộc vào interface, Spring tiêm vào cài đặt cụ thể |
| Repository | `UserRepository extends JpaRepository`, Spring tạo class cài đặt lúc chạy |
| Proxy cho `@Transactional` | Bean bạn nhận là một class con hoặc proxy, ghi đè method để mở và đóng transaction |
| Xử lý exception | `@ExceptionHandler(RuntimeException.class)` bắt mọi exception con |
| Test | Thay cài đặt thật bằng mock cùng kiểu |

```java
@Service
class OrderService {
    private final PaymentGateway gateway;           // kiểu cha
    OrderService(PaymentGateway gateway) {          // Spring tiêm VnPayGateway hoặc MomoGateway
        this.gateway = gateway;
    }
}
```

Hiểu đa hình giúp bạn hiểu vì sao `@Transactional` không chạy khi gọi method trong cùng class: lời gọi qua `this` không đi qua proxy.

---

## 4.6 Khi nào không cần đa hình

Đa hình không phải lúc nào cũng tốt:

- Chỉ có **một** cài đặt và không có lý do thực tế để có thêm: đừng tạo kiểu cha chỉ để "phòng xa".
- Logic đơn giản, một `if` duy nhất: tách thành ba class là phức tạp hóa.
- Dữ liệu thuần không có hành vi, như DTO: dùng `record` là đủ.
- Tập kiểu cố định và xử lý nằm ở ngoài, như chuyển object sang JSON: sealed class kết hợp `switch` có thể rõ ràng hơn.

Nguyên tắc YAGNI, You Aren't Gonna Need It: chỉ thêm đa hình khi có nhu cầu thật.

---

## 4.7 Câu hỏi ôn tập

1. Vì sao nên khai báo `List<String> names` thay vì `ArrayList<String> names`?
2. `switch` theo loại object lặp lại ở nhiều nơi gây ra vấn đề gì? Sửa bằng cách nào?
3. Nguyên tắc mở đóng là gì? Đa hình giúp đạt nó thế nào?
4. Mô tả mẫu Strategy với ví dụ giảm giá.
5. Nêu ba chỗ Spring dùng đa hình.
6. Khi nào không nên dùng đa hình?
