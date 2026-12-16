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

Đặt code của phần này trong package `com.backend.javacore.abstraction`, chia thành hai package con:

```text
src/main/java/com/backend/javacore/
├── ...
├── polymorphism/
└── abstraction/
    ├── theory/
    │   ├── AbstractClassDemo.java
    │   ├── TemplateMethodDemo.java
    │   ├── InterfaceDemo.java
    │   ├── DefaultMethodDemo.java
    │   └── RepositoryDemo.java
    └── exercises/
        ├── Ex01Shapes.java
        ├── Ex02Payables.java
        ├── Ex03ReportTemplate.java
        ├── Ex04SmartDevices.java
        ├── Ex05DefaultConflict.java
        ├── Ex06ComparableProduct.java
        ├── Ex07Validators.java
        ├── Ex08Repository.java
        ├── Ex09SplitInterface.java
        └── Ex10FindBug.java
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `AbstractClassDemo.java` | Ghi chú 1 | `Shape` abstract với `area`, `perimeter`, `describe`, lỗi khi `new Shape`, constructor `protected` |
| `TemplateMethodDemo.java` | Ghi chú 1 | `DataImporter` với method khung `final`, hai class con CSV và TSV |
| `InterfaceDemo.java` | Ghi chú 2 | `Payable` với hai class không liên quan, một class cài đặt nhiều interface, interface kế thừa interface |
| `DefaultMethodDemo.java` | Ghi chú 3 | Default method, xung đột và `A.super.hi()`, static method, private method |
| `RepositoryDemo.java` | Ghi chú 4 | `UserRepository` với cài đặt trong bộ nhớ, `UserService` nhận interface qua constructor |

---

## 5.3 Lỗi thường gặp

| Lỗi | Nguyên nhân | Cách sửa |
|---|---|---|
| `X is abstract; cannot be instantiated` | `new` abstract class hoặc interface | Tạo object class con cụ thể |
| `X is not abstract and does not override abstract method m()` | Thiếu cài đặt method | Cài đặt đủ hoặc đánh dấu class `abstract` |
| `missing method body, or declare abstract` | Method không thân trong class thường | Thêm thân hoặc thêm `abstract` |
| `abstract methods cannot have a body` | Abstract method có thân | Bỏ thân hoặc bỏ `abstract` |
| `attempting to assign weaker access privileges; was public` | Cài đặt method interface thiếu `public` | Thêm `public` |
| `inherits unrelated defaults` | Hai interface cùng default method | Ghi đè và gọi `A.super.m()` |
| `illegal combination of modifiers: abstract and final` | `abstract final` | Chọn một |
| `no interface expected here` | `extends` một interface trong class | Dùng `implements` |
| `interface expected here` | `implements` một class | Dùng `extends` |
| `Unexpected @FunctionalInterface annotation` | Interface có nhiều hơn một abstract method | Bỏ bớt hoặc bỏ annotation |

---

## 5.4 Thử nhanh với jshell

Mở `jshell` rồi đoán kết quả trước khi chạy:

```text
jshell> abstract class Shape { abstract double area(); String describe() { return "S=" + area(); } }
jshell> new Shape()
jshell> class Sq extends Shape { double s; Sq(double s) { this.s = s; } double area() { return s * s; } }
jshell> new Sq(3).describe()
jshell> interface A { default String hi() { return "A"; } }
jshell> interface B { default String hi() { return "B"; } }
jshell> class C implements A, B { }
jshell> class C implements A, B { public String hi() { return A.super.hi() + B.super.hi(); } }
jshell> new C().hi()
jshell> interface K { int MAX = 10; }
jshell> K.MAX
jshell> K.MAX = 20
```

`new Shape()` báo lỗi abstract, class `C` đầu tiên báo xung đột default, `K.MAX = 20` báo lỗi vì field interface là `final`.

---

## 5.5 Bài tập

1. **Hình học**: abstract class `Shape` với `area`, `perimeter` và `describe` dùng chung. Ba class con. Thêm class abstract `Polygon` nằm giữa.

2. **Payable**: interface `Payable` cho `Invoice`, `Salary`, `Subscription`. Tính tổng tiền phải trả của một danh sách.

3. **Báo cáo template**: abstract class `Report` với method `final generate()` gồm các bước header, body, footer. Hai class con xuất dạng văn bản và dạng Markdown.

4. **Thiết bị thông minh**: interface `Switchable`, `Dimmable`, `Connectable`. Class `SmartLight` cài đặt cả ba, `Fan` chỉ cài đặt `Switchable`. Duyệt danh sách và dùng `instanceof` để gọi đúng khả năng.

5. **Xung đột default**: tạo hai interface có default method `describe()` trùng chữ ký, cho một class cài đặt cả hai, giải quyết bằng `A.super.describe()`.

6. **Comparable**: `Product` cài đặt `Comparable<Product>` theo giá. Sắp xếp một danh sách bằng `Collections.sort`. Sau đó sắp xếp theo tên bằng một `Comparator`.

7. **Validator**: functional interface `Validator` với default method `and`, `or`, `negate`. Kết hợp các validator kiểm tra email.

8. **Repository**: interface `BookRepository` với `findById`, `findAll`, `save`, `delete`. Cài đặt bằng `HashMap`. `BookService` chỉ phụ thuộc interface.

9. **Tách interface**: cho interface `MultiFunctionDevice` với `print`, `scan`, `fax`. Class `SimplePrinter` phải ném lỗi ở `scan` và `fax`. Tách lại cho hợp lý.

10. **Tìm bug**: đoạn code sau có năm chỗ sai, hãy tìm và sửa:

```java
interface Animal {
    String name;
    void speak();
    void eat() { System.out.println("Ăn"); }
}

abstract final class Pet implements Animal { }

class Dog implements Animal {
    void speak() { System.out.println("Gâu"); }
}

Animal a = new Animal();
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Trừu tượng hóa là gì, khác đóng gói thế nào.
- Abstract class và abstract method, quy tắc và constructor.
- Mẫu template method.
- Interface, các modifier ngầm định, cài đặt nhiều interface.
- Default, static, private method trong interface và quy tắc xung đột.
- Functional interface.
- So sánh và cách chọn giữa abstract class và interface.
- `Comparable`, thiết kế repository theo interface, nguyên tắc tách interface.
