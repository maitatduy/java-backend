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

Đặt code của phần này trong package `com.backend.javacore.classes`, chia thành hai package con. Từ phần này, một ví dụ thường gồm nhiều class, nên mỗi class nằm trong một file riêng:

```text
src/main/java/com/backend/javacore/
├── ...
├── methods/
└── classes/
    ├── theory/
    │   ├── Student.java
    │   ├── StudentDemo.java
    │   ├── BankAccount.java
    │   ├── Product.java
    │   ├── ConstructorDemo.java
    │   └── ObjectMethodsDemo.java
    └── exercises/
        ├── Ex01Rectangle.java
        ├── Ex02BankAccount.java
        ├── Ex03Book.java
        ├── Ex04Counter.java
        ├── Ex05Point.java
        ├── Ex06Fraction.java
        ├── Ex07ShoppingCart.java
        ├── Ex08StudentManager.java
        ├── Ex09CopyConstructor.java
        └── Ex10FindBug.java
```

Với bài tập có nhiều class nhỏ, có thể đặt class phụ trong cùng file với class chính, không có `public`, để mỗi bài vẫn là một file. Chỉ class chứa `main` là `public`.

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `Student.java`, `StudentDemo.java` | Ghi chú 1, 2 | Field, method, `this`, hai object độc lập, field mặc định `null` và `0` |
| `BankAccount.java`, `Product.java` | Ghi chú 3 | Constructor có tham số, overload constructor, `this(...)`, kiểm tra dữ liệu và ném `IllegalArgumentException` |
| `ConstructorDemo.java` | Ghi chú 3 | In thứ tự chạy của gán field, khối khởi tạo và constructor |
| `ObjectMethodsDemo.java` | Ghi chú 4 | Gán tham chiếu, NPE, `toString`, `equals` và `hashCode` trước và sau khi ghi đè, `HashSet.contains` |

---

## 5.3 Lỗi thường gặp

| Lỗi | Nguyên nhân | Cách sửa |
|---|---|---|
| `NullPointerException` | Field tham chiếu chưa khởi tạo, biến là `null` | Khởi tạo trong constructor, kiểm tra `null` |
| Constructor không chạy | Thêm `void` trước tên constructor | Bỏ `void` |
| `constructor ... cannot be applied to given types` | Gọi `new X()` khi chỉ có constructor có tham số | Thêm constructor không tham số hoặc truyền đủ đối số |
| Field không được gán trong setter | Viết `name = name;` thiếu `this.` | `this.name = name;` |
| `call to this must be first statement` | `this(...)` không ở dòng đầu | Đưa lên dòng đầu |
| `non-static variable cannot be referenced from a static context` | Dùng field trong `main` | Tạo object rồi truy cập qua object |
| `class X is public, should be declared in a file named X.java` | Tên file khác tên class `public` | Đổi tên file hoặc tên class |
| In ra `Student@1b6d3586` | Chưa ghi đè `toString` | Ghi đè `toString` |
| `equals` trả về `false` với dữ liệu giống nhau | Chưa ghi đè `equals` | Ghi đè `equals` và `hashCode` |
| `HashSet` chứa trùng | Ghi đè `equals` nhưng quên `hashCode` | Ghi đè cả hai |

---

## 5.4 Thử nhanh với jshell

Mở `jshell` rồi đoán kết quả trước khi chạy:

```text
jshell> class P { int x; P(int x) { this.x = x; } }
jshell> P a = new P(1)
jshell> P b = a
jshell> b.x = 5
jshell> a.x
jshell> P c = new P(5)
jshell> a == c
jshell> a.equals(c)
jshell> a
jshell> new P()
jshell> record Q(int x) { }
jshell> new Q(5).equals(new Q(5))
jshell> new Q(5)
```

`new P()` báo lỗi vì class đã có constructor có tham số. Dòng `record Q` cho thấy record tự có `equals` và `toString`.

---

## 5.5 Bài tập

1. **Hình chữ nhật**: class `Rectangle` có `width`, `height`, constructor kiểm tra hai cạnh dương, method `area`, `perimeter`, `isSquare`, `toString`.

2. **Tài khoản ngân hàng**: class `BankAccount` có số tài khoản, chủ tài khoản, số dư. Method `deposit` và `withdraw` từ chối số tiền âm, `withdraw` từ chối khi không đủ số dư và trả về `boolean`. Method `transferTo(BankAccount other, double amount)`.

3. **Sách**: class `Book` có ba constructor: chỉ có tên, có tên và tác giả, có đủ tên, tác giả, năm. Dùng `this(...)` để không lặp code.

4. **Bộ đếm**: tạo ba object `Counter`, tăng mỗi object số lần khác nhau, in giá trị để thấy mỗi object có trạng thái riêng. Viết `increase` trả về `this` để gọi nối tiếp `c.increase().increase()`.

5. **Điểm**: class `Point` với `x`, `y`, method `distanceTo(Point other)`, ghi đè `equals`, `hashCode`, `toString`. Kiểm tra `HashSet` không chứa hai điểm trùng tọa độ.

6. **Phân số**: class `Fraction` với tử và mẫu, constructor từ chối mẫu bằng 0 và tự rút gọn bằng ước chung lớn nhất. Method `add`, `multiply` trả về `Fraction` mới, không sửa object hiện tại.

7. **Giỏ hàng**: class `Product` và `CartItem` gồm sản phẩm và số lượng, class `ShoppingCart` có danh sách `CartItem`, method `add`, `remove`, `total`, `printReceipt`.

8. **Quản lý sinh viên**: class `Student` và `StudentManager` có mảng hoặc `ArrayList` sinh viên, method thêm, tìm theo tên, sinh viên có GPA cao nhất, xếp loại.

9. **Copy constructor**: class `Team` có tên và `List<String> members`. Viết copy constructor sao chép sâu danh sách. Chứng minh sửa đội bản sao không ảnh hưởng đội gốc, rồi thử sao chép nông để thấy sự khác biệt.

10. **Tìm bug**: đoạn code sau có năm chỗ sai, hãy tìm và sửa:

```java
public class Item {
    String name;
    double price;

    public void Item(String name, double price) {
        name = name;
        this.price = price;
    }

    public boolean equals(Item other) {
        return name == other.name;
    }

    public static void main(String[] args) {
        Item a = new Item("Bút", 5000);
        System.out.println(name);
    }
}
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Class và object khác nhau thế nào, bốn trụ cột của OOP.
- Field, method, `this`, giá trị mặc định của field.
- `new` làm những gì, object nằm ở đâu trong bộ nhớ.
- Constructor mặc định, constructor có tham số, `this(...)`.
- Thứ tự khởi tạo object.
- Gán object là chia sẻ tham chiếu, copy constructor.
- Cách phòng tránh `NullPointerException`.
- Ghi đè `toString`, `equals`, `hashCode` và hợp đồng giữa `equals` và `hashCode`.
- Khi nào object bị garbage collector thu gom.
