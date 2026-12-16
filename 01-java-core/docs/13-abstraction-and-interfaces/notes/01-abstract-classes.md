# 1. Abstract class

## Mục lục

1. [Trừu tượng hóa là gì](#11-trừu-tượng-hóa-là-gì)
2. [Abstract method](#12-abstract-method)
3. [Abstract class](#13-abstract-class)
4. [Quy tắc của abstract class](#14-quy-tắc-của-abstract-class)
5. [Constructor trong abstract class](#15-constructor-trong-abstract-class)
6. [Mẫu template method](#16-mẫu-template-method)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Trừu tượng hóa là gì

**Trừu tượng hóa**, tiếng Anh là abstraction, là **chỉ đưa ra những gì cần thiết và ẩn đi chi tiết**.

Ví dụ: lái ô tô chỉ cần biết vô lăng, chân ga, chân phanh. Không cần biết động cơ đốt nhiên liệu thế nào. Mỗi hãng xe cài đặt động cơ khác nhau, nhưng giao diện lái thì giống nhau.

Trong Java, trừu tượng hóa nghĩa là định nghĩa **cái gì** một object làm được, tách khỏi **làm thế nào**:

| Công cụ | Mức trừu tượng |
|---|---|
| Abstract class | Một phần: có thể có cả method trừu tượng lẫn method đã cài đặt, có field |
| Interface | Gần như hoàn toàn: chủ yếu khai báo hành vi |

Phân biệt với đóng gói: đóng gói **giấu dữ liệu** bên trong object, trừu tượng hóa **giấu cách cài đặt** sau một kiểu chung.

---

## 1.2 Abstract method

**Abstract method** chỉ có chữ ký, **không có thân**, kết thúc bằng dấu chấm phẩy:

```java
abstract double area();
```

Ý nghĩa: "mọi class con **bắt buộc** phải cài đặt method này, nhưng class cha chưa biết cài đặt thế nào".

Ở phần 12, `Shape` có method `area()` trả về `0`. Cách đó không tốt: hình nào quên ghi đè sẽ lặng lẽ trả về diện tích `0`. Abstract method biến lỗi đó thành **lỗi biên dịch**.

---

## 1.3 Abstract class

Class có từ khóa `abstract` là **abstract class**. Class chứa abstract method **bắt buộc** phải là abstract class:

```java
public abstract class Shape {
    private final String name;

    protected Shape(String name) { this.name = name; }

    public abstract double area();          // class con phải cài đặt
    public abstract double perimeter();

    public String describe() {              // method bình thường, dùng chung
        return String.format("%s: diện tích %.2f, chu vi %.2f", name, area(), perimeter());
    }
}

public class Circle extends Shape {
    private final double r;
    public Circle(double r) { super("Hình tròn"); this.r = r; }
    @Override public double area() { return Math.PI * r * r; }
    @Override public double perimeter() { return 2 * Math.PI * r; }
}
```

```java
Shape s = new Shape("x");       // lỗi: Shape is abstract; cannot be instantiated
Shape s = new Circle(1);        // đúng
System.out.println(s.describe());
```

Chú ý: `describe()` gọi `area()` dù `area()` chưa được cài đặt trong `Shape`. Lúc chạy, nhờ đa hình, bản của class con sẽ được gọi.

---

## 1.4 Quy tắc của abstract class

| Quy tắc | Chi tiết |
|---|---|
| Không tạo object trực tiếp | `new Shape()` là lỗi |
| Có thể có field, constructor, method thường, method `static` | Giống class bình thường |
| Có thể không có abstract method nào | Hợp lệ, dùng để cấm tạo object trực tiếp |
| Class con không abstract phải cài đặt **mọi** abstract method | Nếu không, class con cũng phải là `abstract` |
| Abstract method không được là `private` | Class con không thấy thì không cài đặt được |
| Abstract method không được là `static` hoặc `final` | Mâu thuẫn với việc bắt buộc ghi đè |
| Class không được vừa `abstract` vừa `final` | `abstract` cần kế thừa, `final` cấm kế thừa |

Thông báo lỗi khi class con thiếu cài đặt:

```text
Circle is not abstract and does not override abstract method perimeter() in Shape
```

Class con có thể **cài đặt một phần** và vẫn để abstract:

```java
abstract class Polygon extends Shape {
    protected abstract int sides();
    @Override public double perimeter() { ... }     // cài đặt chung cho đa giác
}
```

---

## 1.5 Constructor trong abstract class

Abstract class **có** constructor, dù không gọi `new` trực tiếp được. Constructor được class con gọi qua `super(...)` để khởi tạo phần chung:

```java
public abstract class Account {
    private final String id;
    protected double balance;

    protected Account(String id, double initial) {
        if (initial < 0) throw new IllegalArgumentException("Số dư âm");
        this.id = id;
        this.balance = initial;
    }
}

public class SavingsAccount extends Account {
    public SavingsAccount(String id, double initial) {
        super(id, initial);         // kiểm tra số dư chạy ở một chỗ
    }
}
```

Constructor của abstract class thường để `protected`, vì chỉ class con mới cần gọi.

---

## 1.6 Mẫu template method

**Template method** là mẫu thiết kế: class cha định nghĩa **khung các bước** trong một method `final`, class con điền chi tiết từng bước.

```java
public abstract class DataImporter {

    public final void importFile(String path) {     // khung cố định, không cho ghi đè
        String raw = read(path);
        List<String[]> rows = parse(raw);
        validate(rows);
        save(rows);
        System.out.println("Đã nhập " + rows.size() + " dòng");
    }

    protected String read(String path) { ... }       // bước chung, dùng lại được
    protected abstract List<String[]> parse(String raw);    // mỗi định dạng khác nhau
    protected void validate(List<String[]> rows) { }         // hook: mặc định không làm gì
    protected abstract void save(List<String[]> rows);
}

public class CsvImporter extends DataImporter {
    @Override protected List<String[]> parse(String raw) { ... split(",") ... }
    @Override protected void save(List<String[]> rows) { ... }
}
```

| Loại bước | Cách khai báo |
|---|---|
| Khung | `public final`, không cho class con đổi thứ tự |
| Bước bắt buộc khác nhau | `protected abstract` |
| Bước tùy chọn, gọi là hook | `protected` có thân rỗng hoặc mặc định |
| Bước chung | Method bình thường |

Spring dùng mẫu này rất nhiều: `JdbcTemplate`, `RestTemplate`, `AbstractController`.

---

## 1.7 Câu hỏi ôn tập

1. Trừu tượng hóa là gì? Khác đóng gói thế nào?
2. Abstract method là gì? Vì sao tốt hơn method trả về giá trị mặc định?
3. Có tạo được object từ abstract class không?
4. Abstract class có constructor không? Dùng để làm gì?
5. Class con không cài đặt hết abstract method thì sao?
6. Vì sao abstract method không được là `private`, `static`, `final`?
7. Abstract class có bắt buộc phải có abstract method không?
8. Mô tả mẫu template method. Vì sao method khung nên là `final`?
