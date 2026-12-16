# 3. Constructor

## Mục lục

1. [Constructor là gì](#31-constructor-là-gì)
2. [Constructor mặc định](#32-constructor-mặc-định)
3. [Constructor có tham số](#33-constructor-có-tham-số)
4. [Overload constructor](#34-overload-constructor)
5. [Gọi constructor khác bằng this](#35-gọi-constructor-khác-bằng-this)
6. [Kiểm tra dữ liệu trong constructor](#36-kiểm-tra-dữ-liệu-trong-constructor)
7. [Thứ tự khởi tạo object](#37-thứ-tự-khởi-tạo-object)
8. [Câu hỏi ôn tập](#38-câu-hỏi-ôn-tập)

---

## 3.1 Constructor là gì

**Constructor**, tiếng Việt là hàm khởi tạo, là khối code chạy **tự động khi tạo object bằng `new`**, dùng để đưa object về trạng thái ban đầu hợp lệ.

```java
class Student {
    String name;
    int age;

    Student(String name, int age) {     // constructor
        this.name = name;
        this.age = age;
    }
}

Student an = new Student("An", 20);
```

Constructor khác method ở chỗ:

| | Constructor | Method |
|---|---|---|
| Tên | **Trùng tên class** | Tùy ý |
| Kiểu trả về | **Không có**, kể cả `void` | Bắt buộc có |
| Gọi | Tự động bởi `new` | Gọi thủ công |
| Kế thừa | Không được kế thừa | Được kế thừa |

Bẫy thường gặp: thêm `void` vào constructor biến nó thành **method thường** cùng tên class. Code vẫn biên dịch nhưng constructor không chạy:

```java
void Student(String name) { this.name = name; }     // đây là method, không phải constructor
```

---

## 3.2 Constructor mặc định

Nếu class **không khai báo constructor nào**, trình biên dịch tự thêm một **constructor mặc định** không tham số, thân rỗng:

```java
class Point {
    int x, y;
    // trình biên dịch tự thêm: Point() { }
}
new Point();            // được
```

Ngay khi bạn khai báo **bất kỳ** constructor nào, constructor mặc định **không còn** được thêm:

```java
class Point {
    int x, y;
    Point(int x, int y) { this.x = x; this.y = y; }
}
new Point(1, 2);        // được
new Point();            // lỗi: constructor Point in class Point cannot be applied to given types
```

Muốn có cả hai, khai báo thêm constructor không tham số. Nhiều framework như JPA, Jackson cần constructor không tham số để tạo object, nên sẽ gặp lại điều này khi học Spring.

---

## 3.3 Constructor có tham số

Constructor có tham số buộc người tạo object **cung cấp đủ dữ liệu bắt buộc**:

```java
class BankAccount {
    String accountNumber;
    String owner;
    double balance;

    BankAccount(String accountNumber, String owner) {
        this.accountNumber = accountNumber;
        this.owner = owner;
        this.balance = 0;
    }
}
```

So với tạo object rỗng rồi gán từng field, cách này đảm bảo **không có object nào thiếu số tài khoản hoặc chủ tài khoản**.

---

## 3.4 Overload constructor

Một class có thể có nhiều constructor, khác danh sách tham số, theo đúng quy tắc overloading:

```java
class Product {
    String name;
    double price;
    int quantity;

    Product(String name, double price) { ... }
    Product(String name, double price, int quantity) { ... }
}

new Product("Bút", 5000);
new Product("Vở", 12000, 10);
```

---

## 3.5 Gọi constructor khác bằng this

Khi các constructor lặp code, cho constructor ngắn gọi constructor đầy đủ bằng `this(...)`:

```java
class Product {
    String name;
    double price;
    int quantity;

    Product(String name, double price) {
        this(name, price, 1);           // gọi constructor ba tham số
    }

    Product(String name, double price, int quantity) {
        this.name = name;
        this.price = price;
        this.quantity = quantity;
    }
}
```

Quy tắc:

- `this(...)` phải là **câu lệnh đầu tiên** trong constructor.
- Mỗi constructor chỉ gọi `this(...)` **một lần**.
- Không được gọi vòng tròn: A gọi B, B gọi lại A là lỗi biên dịch.
- Không gọi được constructor như method thường: `Product("a", 1)` không hợp lệ.

Mẫu này gọi là **constructor chaining**: mọi logic khởi tạo nằm ở một constructor, các constructor khác chỉ điền giá trị mặc định.

---

## 3.6 Kiểm tra dữ liệu trong constructor

Constructor là nơi tốt nhất để **từ chối dữ liệu sai**, vì nếu object tạo ra được thì nó luôn hợp lệ:

```java
class Student {
    String name;
    int age;

    Student(String name, int age) {
        if (name == null || name.isBlank()) {
            throw new IllegalArgumentException("Tên không được rỗng");
        }
        if (age < 0 || age > 150) {
            throw new IllegalArgumentException("Tuổi không hợp lệ: " + age);
        }
        this.name = name.strip();
        this.age = age;
    }
}
```

Khi constructor ném exception, object **không được tạo** và biến không được gán. Exception sẽ học ở phần 15-exceptions.

Khi class có quá nhiều tham số, khoảng năm trở lên, constructor khó đọc: `new User("an", "a@x", null, true, 3)`. Lúc đó nên dùng **Builder pattern**, Lombok `@Builder` trong Spring là một cách phổ biến.

---

## 3.7 Thứ tự khởi tạo object

Khi gọi `new Student("An", 20)`, Java thực hiện theo thứ tự:

```text
1. Cấp phát bộ nhớ trên heap, mọi field về giá trị mặc định 0, null, false
2. Gọi constructor của class cha, sẽ học ở phần kế thừa
3. Chạy các phép gán tại khai báo field và khối khởi tạo, theo thứ tự xuất hiện
4. Chạy phần thân constructor
5. Trả địa chỉ object cho biến
```

```java
class Demo {
    int a = 1;                  // bước 3
    { System.out.println("khối khởi tạo, a = " + a); }     // bước 3
    Demo() {
        System.out.println("constructor");                  // bước 4
    }
}
```

**Khối khởi tạo**, tiếng Anh là instance initializer block, là khối `{ }` đặt trực tiếp trong class. Nó chạy trước thân của mọi constructor. Thực tế hiếm dùng, thường đưa logic vào constructor cho dễ đọc.

---

## 3.8 Câu hỏi ôn tập

1. Constructor khác method ở những điểm nào?
2. Thêm `void` trước constructor thì chuyện gì xảy ra?
3. Khi nào trình biên dịch tự thêm constructor mặc định? Khi nào thì không?
4. Vì sao `new Point()` lỗi khi class chỉ có `Point(int x, int y)`?
5. `this(...)` dùng để làm gì? Có những quy tắc nào?
6. Vì sao nên kiểm tra dữ liệu trong constructor?
7. Liệt kê thứ tự các bước khi tạo object.
8. Khi class có nhiều tham số khởi tạo, nên dùng mẫu thiết kế nào?
