# 5. Thực hành

## Mục lục

1. [Cấu trúc code gợi ý](#51-cấu-trúc-code-gợi-ý)
2. [Nội dung từng file](#52-nội-dung-từng-file)
3. [Lỗi thường gặp](#53-lỗi-thường-gặp)
4. [Thử nhanh với jshell](#54-thử-nhanh-với-jshell)
5. [Bài tập](#55-bài-tập)
6. [Tự kiểm tra](#56-tự-kiểm-tra)

---

## 5.1 Cấu trúc code gợi ý

Đặt code của phần này trong package `com.backend.javacore.polymorphism`, chia thành hai package con:

```text
src/main/java/com/backend/javacore/
├── ...
├── inheritance/
└── polymorphism/
    ├── theory/
    │   ├── shapes/
    │   │   ├── Shape.java
    │   │   ├── Circle.java
    │   │   └── Rectangle.java
    │   ├── PolymorphismBasics.java
    │   ├── CastingDemo.java
    │   ├── BindingDemo.java
    │   └── StrategyDemo.java
    └── exercises/
        ├── Ex01Shapes.java
        ├── Ex02Payroll.java
        ├── Ex03Notifications.java
        ├── Ex04SafeDowncast.java
        ├── Ex05PredictOutput.java
        ├── Ex06DiscountStrategy.java
        ├── Ex07RefactorSwitch.java
        ├── Ex08Zoo.java
        ├── Ex09ShapeFactory.java
        └── Ex10FindBug.java
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `shapes/*.java`, `PolymorphismBasics.java` | Ghi chú 1 | List `Shape` nhiều loại, tổng diện tích, method nhận tham số `Shape`, method trả về `Shape` |
| `CastingDemo.java` | Ghi chú 2 | Upcast, downcast đúng, downcast sai bắt `ClassCastException`, `instanceof` cũ và pattern matching, `getClass` |
| `BindingDemo.java` | Ghi chú 3 | `greet(Animal)` và `greet(Dog)`, field và method `static` bị che, ví dụ `meet` kết hợp overload và override |
| `StrategyDemo.java` | Ghi chú 4 | Ba chính sách giảm giá, `Checkout` nhận chính sách qua constructor |

---

## 5.3 Lỗi thường gặp

| Lỗi | Nguyên nhân | Cách sửa |
|---|---|---|
| `cannot find symbol` khi gọi method của class con | Kiểu khai báo là kiểu cha | Thêm method vào kiểu cha hoặc downcast sau khi kiểm tra |
| `ClassCastException` | Downcast sai kiểu thật | Kiểm tra `instanceof` trước |
| `incompatible types` khi ép kiểu | Hai kiểu không có quan hệ kế thừa | Xem lại thiết kế |
| Method của cha chạy thay vì của con | Sai chữ ký, không thật sự override | Thêm `@Override` |
| Đọc field ra giá trị của cha | Field không đa hình | Dùng getter |
| Gọi method `static` ra bản của cha | Method `static` không đa hình | Gọi qua tên class |
| Overload không chọn bản cụ thể | Overload chọn theo kiểu khai báo | Thiết kế lại bằng override |
| Biến pattern `cannot find symbol` | Dùng ở chỗ điều kiện chưa chắc đúng | Đặt sau `&&` hoặc sau khi `return` sớm |
| Thêm loại mới phải sửa nhiều chỗ | Dùng `switch` theo loại | Đưa hành vi vào class, dùng đa hình |
| `equals` không đối xứng | Dùng `instanceof` trong class có class con | Dùng `getClass()` hoặc class `final` |

---

## 5.4 Thử nhanh với jshell

Mở `jshell` rồi đoán kết quả trước khi chạy:

```text
jshell> class Animal { String name = "animal"; String sound() { return "..."; } static String kind() { return "A"; } }
jshell> class Dog extends Animal { String name = "dog"; String sound() { return "Gâu"; } static String kind() { return "D"; } String fetch() { return "bóng"; } }
jshell> class Cat extends Animal { String sound() { return "Meo"; } }
jshell> Animal a = new Dog()
jshell> a.sound()
jshell> a.name
jshell> a.fetch()
jshell> ((Dog) a).fetch()
jshell> a instanceof Dog d ? d.fetch() : "không phải chó"
jshell> Animal c = new Cat()
jshell> (Dog) c
jshell> a.getClass().getSimpleName()
jshell> java.util.List.of(new Dog(), new Cat(), new Animal()).forEach(x -> System.out.println(x.sound()))
```

`a.fetch()` báo lỗi biên dịch, còn `(Dog) c` báo `ClassCastException` lúc chạy.

---

## 5.5 Bài tập

1. **Hình học**: `Shape` với `area` và `perimeter`, ba class con. Tạo mảng mười hình ngẫu nhiên, in tổng diện tích và hình có chu vi lớn nhất.

2. **Bảng lương**: `Employee` với `calculatePay`, các class con `FullTime`, `PartTime` tính theo giờ, `Contractor` tính theo dự án. Viết method `totalPayroll(List<Employee>)` không dùng `instanceof`.

3. **Thông báo**: `Notifier` với `send(String message)`, các class con `EmailNotifier`, `SmsNotifier`, `SlackNotifier` in ra kênh tương ứng. Class `AlertService` nhận một danh sách `Notifier` và gửi qua tất cả.

4. **Downcast an toàn**: viết method nhận `Object` và in mô tả: chuỗi thì in độ dài, số nguyên thì in bình phương, mảng `int` thì in tổng, còn lại in tên class. Dùng pattern matching.

5. **Đoán kết quả**: viết lại ví dụ `meet` ở ghi chú 3, thêm ba tổ hợp kiểu khai báo khác nhau cho `a` và `b`. Dự đoán kết quả trước khi chạy và giải thích từng dòng.

6. **Chiến lược giảm giá**: cài đặt ba chính sách giảm giá và `Checkout`. Thêm chính sách thứ tư mà không sửa `Checkout`.

7. **Refactor switch**: cho đoạn code tính phí vận chuyển theo `String type` là `"standard"`, `"express"`, `"same-day"` với `switch` ở ba method khác nhau. Viết lại bằng đa hình.

8. **Sở thú**: `Animal` với `makeSound`, `move`, `eat`. Ít nhất năm loài. Một method `dailyRoutine(List<Animal>)` gọi cả ba method cho mỗi con.

9. **Factory**: method `Shape create(String spec)` đọc chuỗi như `"circle 2"`, `"rect 3 4"` và trả về đúng object. Đọc nhiều dòng từ một text block, tạo list hình và in tổng diện tích.

10. **Tìm bug**: đoạn code sau có năm chỗ sai hoặc thiết kế chưa tốt, hãy tìm và sửa:

```java
class Animal { String name = "animal"; void speak() { } }
class Dog extends Animal { String name = "dog"; void speak(String s) { System.out.println("Gâu"); } }
class Cat extends Animal { void speak() { System.out.println("Meo"); } }

Animal a = new Dog();
System.out.println(a.name);
a.speak();
Cat c = (Cat) a;
if (a instanceof Dog) a.fetch();
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Đa hình là gì, dựa trên kế thừa và override.
- Kiểu khai báo quyết định gọi được gì, kiểu thật quyết định chạy bản nào.
- Upcast, downcast, `ClassCastException`, `instanceof` và pattern matching.
- Đa hình lúc biên dịch và lúc chạy, những gì không đa hình.
- Hai bước chọn method khi có cả overload và override.
- vtable và dynamic dispatch.
- Lập trình theo kiểu cha, thay `switch` bằng đa hình, nguyên tắc mở đóng.
- Mẫu Strategy và cách Spring dùng đa hình.
