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

Đặt code của phần này trong package `com.backend.javacore.inheritance`, chia thành hai package con:

```text
src/main/java/com/backend/javacore/
├── ...
├── encapsulation/
└── inheritance/
    ├── theory/
    │   ├── animals/
    │   │   ├── Animal.java
    │   │   ├── Dog.java
    │   │   └── Cat.java
    │   ├── InheritanceBasics.java
    │   ├── ConstructorChain.java
    │   ├── OverridingDemo.java
    │   └── CompositionDemo.java
    └── exercises/
        ├── Ex01Employees.java
        ├── Ex02Vehicles.java
        ├── Ex03ConstructorOrder.java
        ├── Ex04BankAccounts.java
        ├── Ex05ShapesSealed.java
        ├── Ex06ToStringChain.java
        ├── Ex07OverloadVsOverride.java
        ├── Ex08CountingSet.java
        ├── Ex09RectangleSquare.java
        └── Ex10FindBug.java
```

Với bài tập có nhiều class nhỏ, đặt class cha và class con trong cùng file, không có `public`, chỉ class chứa `main` là `public`.

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `animals/*.java`, `InheritanceBasics.java` | Ghi chú 1 | Field chung ở `Animal`, method riêng ở `Dog` và `Cat`, `Animal a = new Dog()` không gọi được `bark`, field `private` truy cập qua getter |
| `ConstructorChain.java` | Ghi chú 2 | Ba tầng A, B, C in thứ tự constructor, lỗi khi class cha thiếu constructor không tham số, bẫy gọi method ghi đè trong constructor |
| `OverridingDemo.java` | Ghi chú 3 | `@Override` bắt lỗi gõ sai, kiểu trả về hiệp biến, method `static` bị che, field bị che |
| `CompositionDemo.java` | Ghi chú 4 | `CountingSet` bằng kế thừa cho kết quả 6, bằng composition cho kết quả 3 |

---

## 5.3 Lỗi thường gặp

| Lỗi | Nguyên nhân | Cách sửa |
|---|---|---|
| `constructor X in class X cannot be applied to given types` | Class cha không có constructor không tham số | Gọi `super(...)` với đối số đúng |
| `call to super must be first statement` | `super(...)` không ở dòng đầu | Đưa lên dòng đầu |
| `x has private access in Parent` | Truy cập field `private` của cha | Dùng getter hoặc `protected` |
| `cannot inherit from final` | `extends` class `final` | Dùng composition |
| `method does not override or implement a method from a supertype` | Sai tên hoặc sai tham số khi có `@Override` | Sửa chữ ký cho khớp class cha |
| `attempting to assign weaker access privileges` | Thu hẹp mức truy cập khi override | Giữ nguyên hoặc mở rộng mức truy cập |
| `overridden method is final` | Ghi đè method `final` | Không ghi đè, hoặc bỏ `final` ở cha nếu có lý do |
| `cannot find symbol` khi gọi method của con qua biến kiểu cha | Kiểu khai báo không có method đó | Ép kiểu sau khi kiểm tra `instanceof`, hoặc thiết kế lại |
| Method của cha vẫn chạy dù đã viết lại | Thiếu `@Override` và sai chữ ký | Thêm `@Override` |
| `NullPointerException` khi tạo object | Constructor của cha gọi method bị ghi đè | Không gọi method có thể ghi đè trong constructor |

---

## 5.4 Thử nhanh với jshell

Mở `jshell` rồi đoán kết quả trước khi chạy:

```text
jshell> class A { A() { System.out.println("A"); } String who() { return "A"; } static String s() { return "sA"; } String f = "fA"; }
jshell> class B extends A { B() { System.out.println("B"); } @Override String who() { return "B"; } static String s() { return "sB"; } String f = "fB"; }
jshell> A x = new B()
jshell> x.who()
jshell> x.f
jshell> ((B) x).f
jshell> A.s()
jshell> B.s()
jshell> class C extends A { @Override String whoo() { return "C"; } }
```

Dòng cuối báo lỗi `method does not override or implement a method from a supertype`, đúng như mục đích của `@Override`.

---

## 5.5 Bài tập

1. **Nhân viên**: `Employee` có tên, lương cơ bản, method `calculatePay`. `Manager` thêm thưởng, `Intern` nhận 70 phần trăm lương cơ bản. Tạo mảng `Employee[]` chứa cả ba loại, in tổng lương phải trả.

2. **Phương tiện**: `Vehicle` có hãng, năm sản xuất, `describe()`. `Car` thêm số chỗ, `Motorbike` thêm dung tích. Ghi đè `describe()` và gọi `super.describe()` bên trong.

3. **Thứ tự constructor**: tạo ba tầng class, mỗi tầng có field gán tại khai báo bằng một method in ra, khối khởi tạo và constructor đều in ra. Dự đoán thứ tự trước khi chạy.

4. **Tài khoản**: `BankAccount` có `withdraw`. `SavingsAccount` không cho rút quá 3 lần mỗi tháng. `CheckingAccount` cho thấu chi tới một hạn mức. Dùng `super.withdraw` khi có thể.

5. **Hình học sealed**: `sealed` class `Shape permits Circle, Rectangle, Triangle` với method `area()`. Tính tổng diện tích một mảng `Shape`.

6. **toString nhiều tầng**: `Person`, `Student extends Person`, `GraduateStudent extends Student`. Mỗi tầng ghi đè `toString` và gọi `super.toString()`. In ra một `GraduateStudent`.

7. **Overload hay override**: viết lại ví dụ `Printer` và `FancyPrinter` ở ghi chú 3, thêm các lời gọi với biến kiểu `Printer` và kiểu `FancyPrinter`, đối số kiểu `Object` và `String`. Dự đoán từng kết quả rồi kiểm tra.

8. **CountingSet**: viết cả hai bản kế thừa và composition, giải thích vì sao bản kế thừa đếm sai.

9. **Hình chữ nhật và hình vuông**: viết `Square extends Rectangle`, viết method `resize` chứng minh vi phạm Liskov. Sau đó thiết kế lại bằng interface `Shape` chung.

10. **Tìm bug**: đoạn code sau có năm chỗ sai, hãy tìm và sửa:

```java
class Animal {
    private String name;
    Animal(String name) { this.name = name; }
    public void speak() { System.out.println("..."); }
}

class Dog extends Animal {
    Dog(String name) {
        System.out.println("Tạo chó");
        super(name);
    }
    @Override
    void speak() { System.out.println(name + ": Gâu"); }
    @Override
    public void speek() { }
}

final class Puppy extends Dog { }
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Cú pháp `extends`, quan hệ is-a, class con nhận được gì từ class cha.
- Đơn kế thừa, cây kế thừa với gốc là `Object`.
- `super(...)`, `super.method()` và `super()` ngầm định.
- Thứ tự chạy constructor qua nhiều tầng.
- Quy tắc override và vai trò của `@Override`.
- Override khác overload thế nào, chọn lúc biên dịch hay lúc chạy.
- Method `static` và field chỉ bị che, không bị override.
- `final` class, `final` method, sealed class.
- Vì sao ưu tiên composition, nguyên tắc Liskov.
