# 2. super và constructor

## Mục lục

1. [Từ khóa super](#21-từ-khóa-super)
2. [Constructor của class con](#22-constructor-của-class-con)
3. [super ngầm định](#23-super-ngầm-định)
4. [Lỗi khi class cha không có constructor không tham số](#24-lỗi-khi-class-cha-không-có-constructor-không-tham-số)
5. [Thứ tự khởi tạo qua nhiều tầng](#25-thứ-tự-khởi-tạo-qua-nhiều-tầng)
6. [Gọi method của class cha](#26-gọi-method-của-class-cha)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 Từ khóa super

`super` trỏ tới **phần class cha** của object hiện tại. Có hai cách dùng:

| Cách dùng | Ý nghĩa |
|---|---|
| `super(...)` | Gọi constructor của class cha |
| `super.method()`, `super.field` | Dùng method hoặc field của class cha |

So sánh với `this`:

| | `this` | `super` |
|---|---|---|
| Trỏ tới | Object hiện tại | Phần class cha của object hiện tại |
| Gọi constructor | `this(...)`, cùng class | `super(...)`, class cha |
| Dùng trong `static` | Không | Không |

---

## 2.2 Constructor của class con

Constructor **không được kế thừa**. Class con phải tự khai báo constructor, và dùng `super(...)` để class cha khởi tạo phần của nó:

```java
class Employee {
    private final String name;
    private final double salary;

    Employee(String name, double salary) {
        this.name = name;
        this.salary = salary;
    }
}

class Manager extends Employee {
    private final double bonus;

    Manager(String name, double salary, double bonus) {
        super(name, salary);        // class cha lo name, salary
        this.bonus = bonus;         // class con lo phần riêng
    }
}
```

Quy tắc:

- `super(...)` phải là **câu lệnh đầu tiên** trong constructor.
- Một constructor chỉ gọi **hoặc** `this(...)` **hoặc** `super(...)`, không gọi cả hai.
- Class con không gán trực tiếp được field `private` của class cha, nên bắt buộc phải qua `super(...)`.

---

## 2.3 super ngầm định

Nếu constructor không gọi `this(...)` hay `super(...)`, trình biên dịch **tự chèn** `super();` vào dòng đầu:

```java
class Dog extends Animal {
    Dog() {
        // trình biên dịch tự thêm: super();
        System.out.println("Dog");
    }
}
```

Vì vậy constructor của class cha **luôn chạy trước** constructor của class con. Không có cách nào tạo object class con mà bỏ qua constructor của class cha.

---

## 2.4 Lỗi khi class cha không có constructor không tham số

```java
class Animal {
    Animal(String name) { }     // chỉ có constructor có tham số
}

class Dog extends Animal {
    Dog() { }                   // lỗi
}
```

Thông báo lỗi:

```text
constructor Animal in class Animal cannot be applied to given types;
  required: String
  found:    no arguments
```

Lý do: trình biên dịch chèn `super();` nhưng `Animal` không có constructor không tham số. Lỗi này xảy ra **kể cả khi** `Dog` không viết constructor nào, vì constructor mặc định của `Dog` cũng gọi `super()`.

Hai cách sửa:

```java
class Dog extends Animal {
    Dog() { super("Chưa đặt tên"); }        // cách 1: gọi đúng constructor của cha
}

class Animal {
    Animal() { this("Chưa đặt tên"); }      // cách 2: thêm constructor không tham số vào cha
    Animal(String name) { }
}
```

---

## 2.5 Thứ tự khởi tạo qua nhiều tầng

```java
class A {
    A() { System.out.println("A"); }
}
class B extends A {
    B() { System.out.println("B"); }
}
class C extends B {
    C() { System.out.println("C"); }
}

new C();
```

```text
A
B
C
```

Khi gọi `new C()`:

```text
C() gọi super()  ->  B() gọi super()  ->  A() gọi super()  ->  Object()
Object xong  ->  A in "A"  ->  B in "B"  ->  C in "C"
```

Constructor được **gọi** từ dưới lên, nhưng **thân** chạy từ trên xuống: class cha luôn được khởi tạo xong trước khi class con dùng tới.

Thứ tự đầy đủ với field và khối khởi tạo:

```text
1. Cấp phát bộ nhớ, mọi field của mọi tầng về mặc định
2. Với từng tầng từ Object xuống class hiện tại:
   a. Gán tại khai báo field và khối khởi tạo của tầng đó
   b. Thân constructor của tầng đó
```

### Bẫy: gọi method bị ghi đè trong constructor của cha

```java
class Parent {
    Parent() { init(); }
    void init() { }
}
class Child extends Parent {
    private String name = "child";
    @Override void init() { System.out.println(name.length()); }
}
new Child();        // NullPointerException
```

Khi constructor `Parent` chạy, `Child.init()` được gọi nhưng `name` của `Child` **chưa được gán**, vẫn là `null`. Quy tắc: **không gọi method có thể bị ghi đè trong constructor**.

---

## 2.6 Gọi method của class cha

Khi class con ghi đè method, vẫn gọi được bản của cha bằng `super.`:

```java
class Employee {
    double calculatePay() { return baseSalary; }
}

class Manager extends Employee {
    @Override
    double calculatePay() {
        return super.calculatePay() + bonus;    // dùng lại logic của cha
    }
}
```

Tương tự với `toString`:

```java
@Override
public String toString() {
    return super.toString() + ", bonus=" + bonus;
}
```

`super` chỉ đi lên **một tầng**. Không có cú pháp `super.super.method()`.

---

## 2.7 Câu hỏi ôn tập

1. `this` và `super` khác nhau thế nào?
2. Vì sao class con phải gọi `super(...)` để gán field của cha?
3. Trình biên dịch tự chèn gì khi constructor không gọi `this` hay `super`?
4. Class cha chỉ có `Animal(String name)`, class con không viết constructor nào. Có lỗi không? Vì sao?
5. `new C()` với `C extends B extends A`, constructor nào in trước?
6. Vì sao không nên gọi method có thể bị ghi đè trong constructor?
7. Dùng `super.calculatePay()` để làm gì?
8. Có gọi được `super.super.method()` không?
