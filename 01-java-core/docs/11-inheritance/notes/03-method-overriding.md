# 3. Ghi đè method

## Mục lục

1. [Override là gì](#31-override-là-gì)
2. [Annotation @Override](#32-annotation-override)
3. [Quy tắc override](#33-quy-tắc-override)
4. [Kiểu trả về hiệp biến](#34-kiểu-trả-về-hiệp-biến)
5. [Override và overload](#35-override-và-overload)
6. [Method static không bị override](#36-method-static-không-bị-override)
7. [Field không bị override](#37-field-không-bị-override)
8. [Câu hỏi ôn tập](#38-câu-hỏi-ôn-tập)

---

## 3.1 Override là gì

**Override**, tiếng Việt là ghi đè, là khi class con viết lại method của class cha với **cùng chữ ký**, để thay đổi hành vi:

```java
class Animal {
    void makeSound() { System.out.println("..."); }
}

class Dog extends Animal {
    @Override
    void makeSound() { System.out.println("Gâu"); }
}

class Cat extends Animal {
    @Override
    void makeSound() { System.out.println("Meo"); }
}

Animal a = new Dog();
a.makeSound();          // Gâu, chạy bản của Dog dù biến kiểu Animal
```

Method nào chạy được quyết định **lúc chạy**, theo **kiểu thật của object**, không theo kiểu khai báo của biến. Cơ chế này gọi là **dynamic dispatch**, là cốt lõi của đa hình, học ở phần 12.

---

## 3.2 Annotation @Override

`@Override` báo cho trình biên dịch: "method này ghi đè method của class cha". Nếu không có method nào để ghi đè, trình biên dịch báo lỗi:

```java
class Dog extends Animal {
    @Override
    void makesound() { }    // lỗi: method does not override or implement a method from a supertype
}
```

Không có `@Override`, lỗi gõ sai tên như trên sẽ **lặng lẽ** tạo ra một method mới, và bản của cha vẫn được gọi. Lỗi này rất khó tìm.

```java
class Point {
    public boolean equals(Point other) { ... }   // overload, KHÔNG phải override
}
```

Ví dụ trên là lỗi kinh điển: `equals` của `Object` nhận `Object`, không phải `Point`. Có `@Override` thì trình biên dịch bắt được ngay.

Quy tắc: **luôn viết `@Override`** khi ghi đè.

---

## 3.3 Quy tắc override

| Quy tắc | Chi tiết |
|---|---|
| Cùng tên, cùng danh sách kiểu tham số | Khác tham số là overload, không phải override |
| Kiểu trả về giống hoặc là kiểu con | Gọi là kiểu trả về hiệp biến |
| Mức truy cập **không hẹp hơn** | Cha `protected` thì con được `protected` hoặc `public`, không được `private` |
| Checked exception **không rộng hơn** | Cha ném `IOException` thì con không được ném `Exception` |
| Không override được method `final` | Lỗi biên dịch |
| Không override được method `private` | Class con không thấy method đó, viết cùng tên là method mới |
| Không override được method `static` | Chỉ là che, xem mục 3.6 |
| Constructor không override được | Vì không kế thừa |

### Vì sao không được thu hẹp truy cập

```java
class Animal { public void eat() { } }
class Dog extends Animal { private void eat() { } }     // lỗi: attempting to assign weaker access privileges
```

Code dùng `Animal a = new Dog(); a.eat();` tin rằng `eat` là `public`. Nếu `Dog` thu hẹp thành `private`, lời hứa đó bị phá vỡ. Nguyên tắc chung: **class con phải dùng được ở mọi chỗ class cha được dùng**.

Exception sẽ học ở phần 15. Ý tưởng giống vậy: class con không được ném thêm loại lỗi mà code gọi qua class cha không chuẩn bị xử lý.

---

## 3.4 Kiểu trả về hiệp biến

Từ Java 5, method ghi đè được trả về **kiểu con** của kiểu trả về gốc:

```java
class Animal {
    Animal reproduce() { return new Animal(); }
}

class Dog extends Animal {
    @Override
    Dog reproduce() { return new Dog(); }       // Dog là kiểu con của Animal: hợp lệ
}

Dog puppy = new Dog().reproduce();              // không cần ép kiểu
```

Kiểu primitive không có hiệp biến: cha trả `int` thì con phải trả `int`, không được trả `long`.

---

## 3.5 Override và overload

| | Overload | Override |
|---|---|---|
| Ở đâu | Cùng class hoặc class con | Class con |
| Tham số | **Khác** | **Giống** |
| Kiểu trả về | Tùy ý | Giống hoặc hiệp biến |
| Quyết định lúc | Biên dịch, theo kiểu khai báo | Chạy, theo kiểu thật của object |
| Mục đích | Nhiều cách gọi cho một ý | Thay đổi hành vi ở class con |

```java
class Printer {
    void print(Object o) { System.out.println("Printer: " + o); }
}
class FancyPrinter extends Printer {
    @Override void print(Object o) { System.out.println("Fancy: " + o); }   // override
    void print(String s) { System.out.println("Fancy String: " + s); }      // overload
}

Printer p = new FancyPrinter();
p.print("hi");      // Fancy: hi
```

Kết quả là `Fancy: hi` vì:

1. Lúc biên dịch, kiểu khai báo là `Printer` chỉ có `print(Object)`, nên chọn chữ ký `print(Object)`.
2. Lúc chạy, object thật là `FancyPrinter`, nên chạy bản ghi đè của `print(Object)`.

---

## 3.6 Method static không bị override

Method `static` thuộc về class, nên class con khai báo method `static` cùng chữ ký chỉ **che**, tiếng Anh là hide, chứ không ghi đè:

```java
class Parent {
    static void hello() { System.out.println("Parent"); }
}
class Child extends Parent {
    static void hello() { System.out.println("Child"); }
}

Parent p = new Child();
p.hello();          // Parent: chọn theo kiểu khai báo, không theo object thật
Child.hello();      // Child
```

Không dùng được `@Override` với method `static`. Gọi method `static` qua biến object là thói quen xấu, IDE sẽ cảnh báo. Luôn gọi qua tên class.

---

## 3.7 Field không bị override

Field cũng chỉ bị **che**, truy cập field chọn theo **kiểu khai báo**:

```java
class Parent { String name = "parent"; }
class Child extends Parent { String name = "child"; }

Parent p = new Child();
System.out.println(p.name);             // parent
System.out.println(((Child) p).name);   // child
```

Object `Child` lúc này có **hai** field `name`. Đây là nguồn gây nhầm lẫn, nên **không bao giờ** khai báo field trùng tên với field của class cha. Field nên `private` và truy cập qua method, method thì override được.

---

## 3.8 Câu hỏi ôn tập

1. Override là gì? Method nào chạy được quyết định lúc nào?
2. Vì sao nên luôn viết `@Override`? Nêu một lỗi nó giúp phát hiện.
3. `public boolean equals(Point other)` có override `equals` của `Object` không?
4. Class con có được thu hẹp mức truy cập của method ghi đè không? Vì sao?
5. Kiểu trả về hiệp biến là gì?
6. Phân biệt overload và override theo bốn tiêu chí.
7. Method `static` cùng chữ ký trong class con gọi là gì? Chọn theo kiểu nào?
8. Vì sao không nên khai báo field trùng tên với field của class cha?
