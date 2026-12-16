# 1. Cơ bản về kế thừa

## Mục lục

1. [Kế thừa là gì](#11-kế-thừa-là-gì)
2. [Cú pháp extends](#12-cú-pháp-extends)
3. [Quan hệ is-a](#13-quan-hệ-is-a)
4. [Class con nhận được gì](#14-class-con-nhận-được-gì)
5. [Đơn kế thừa và cây kế thừa](#15-đơn-kế-thừa-và-cây-kế-thừa)
6. [Thêm và mở rộng trong class con](#16-thêm-và-mở-rộng-trong-class-con)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Kế thừa là gì

**Kế thừa**, tiếng Anh là inheritance, cho phép một class **dùng lại** field và method của class khác rồi **mở rộng** thêm.

Không có kế thừa, các class giống nhau phải lặp code:

```java
class Dog {
    String name;
    int age;
    void eat() { System.out.println(name + " ăn"); }
    void bark() { System.out.println("Gâu"); }
}

class Cat {
    String name;            // lặp
    int age;                // lặp
    void eat() { System.out.println(name + " ăn"); }   // lặp
    void meow() { System.out.println("Meo"); }
}
```

Có kế thừa, phần chung đưa lên một class cha:

```java
class Animal {
    String name;
    int age;
    void eat() { System.out.println(name + " ăn"); }
}

class Dog extends Animal {
    void bark() { System.out.println("Gâu"); }
}

class Cat extends Animal {
    void meow() { System.out.println("Meo"); }
}

Dog d = new Dog();
d.name = "Rex";
d.eat();            // Rex ăn, method của Animal
d.bark();           // Gâu, method riêng của Dog
```

---

## 1.2 Cú pháp extends

```java
class ClassCon extends ClassCha { }
```

| Thuật ngữ | Cách gọi khác |
|---|---|
| Class cha | Superclass, base class, parent class |
| Class con | Subclass, derived class, child class |

- Class con **có mọi thứ** class cha có, cộng thêm phần riêng.
- Class cha không biết gì về class con.
- Kế thừa nhiều tầng được: `Puppy extends Dog`, `Dog extends Animal`.

---

## 1.3 Quan hệ is-a

Kế thừa diễn tả quan hệ **is-a**, "là một":

- `Dog` **là một** `Animal`: hợp lý.
- `Manager` **là một** `Employee`: hợp lý.
- `Car` **là một** `Engine`: sai. Xe **có một** động cơ, đó là quan hệ has-a, dùng composition.

Phép thử: đọc câu "Mọi X đều là Y" thấy đúng thì mới dùng `X extends Y`.

Vì Dog là một Animal, biến kiểu `Animal` giữ được object `Dog`:

```java
Animal a = new Dog();       // hợp lệ
a.eat();                    // được
a.bark();                   // lỗi: kiểu Animal không có bark
```

Điều này là nền tảng của đa hình, học ở phần 12-polymorphism.

---

## 1.4 Class con nhận được gì

| Thành phần của class cha | Class con có không | Truy cập trực tiếp được không |
|---|---|---|
| Field, method `public` | Có | Có |
| Field, method `protected` | Có | Có |
| Field, method mặc định | Có | Chỉ khi cùng package |
| Field, method `private` | Có trong object | **Không**, phải qua getter hoặc method khác |
| Constructor | **Không** kế thừa | Gọi qua `super(...)` |
| Thành viên `static` | Dùng được qua tên class con | Không phải kế thừa thật, xem ghi chú 3 |

Field `private` của class cha vẫn **nằm trong object** của class con, chỉ là code trong class con không truy cập trực tiếp được:

```java
class Animal {
    private String name;
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
}

class Dog extends Animal {
    void introduce() {
        System.out.println(name);           // lỗi: name has private access in Animal
        System.out.println(getName());      // đúng
    }
}
```

---

## 1.5 Đơn kế thừa và cây kế thừa

Java chỉ cho **đơn kế thừa class**: mỗi class có **đúng một** class cha trực tiếp.

```java
class Bat extends Mammal, Bird { }     // lỗi: Java không hỗ trợ đa kế thừa class
```

Lý do là tránh **vấn đề kim cương**: nếu `Mammal` và `Bird` cùng có method `move()` khác nhau, `Bat` không biết dùng bản nào. Muốn một class mang nhiều vai trò, dùng **interface**, học ở phần 13.

Mọi class tạo thành một **cây kế thừa** với gốc là `java.lang.Object`:

```text
              Object
             /      \
        Animal      String
        /    \
      Dog    Cat
       |
     Puppy
```

Class không ghi `extends` thì ngầm `extends Object`. Vì thế mọi object đều có `toString`, `equals`, `hashCode`.

---

## 1.6 Thêm và mở rộng trong class con

Class con có thể:

| Việc | Ví dụ |
|---|---|
| Thêm field mới | `Dog` thêm `breed` |
| Thêm method mới | `Dog` thêm `bark()` |
| Ghi đè method của cha | `Dog` viết lại `makeSound()`, xem [ghi chú 3](03-method-overriding.md) |
| Gọi lại bản của cha | `super.makeSound()` |

Class con **không thể** xóa bớt thành viên của class cha. Nếu class con không cần một method của cha, đó là dấu hiệu thiết kế kế thừa sai.

Ví dụ thực tế trong backend:

```java
public abstract class BaseEntity {
    protected Long id;
    protected LocalDateTime createdAt;
    protected LocalDateTime updatedAt;
}

public class User extends BaseEntity {
    private String email;
}

public class Order extends BaseEntity {
    private double total;
}
```

Mọi entity có sẵn `id`, `createdAt`, `updatedAt` mà không phải khai báo lại.

---

## 1.7 Câu hỏi ôn tập

1. Kế thừa giải quyết vấn đề gì?
2. Quan hệ is-a là gì? Cho một ví dụ đúng và một ví dụ dùng sai kế thừa.
3. `Animal a = new Dog(); a.bark();` có biên dịch được không? Vì sao?
4. Class con có field `private` của class cha không? Truy cập thế nào?
5. Constructor có được kế thừa không?
6. Vì sao Java không cho kế thừa nhiều class?
7. Gốc của cây kế thừa là class nào?
8. Class con có thể làm những gì với class cha? Không thể làm gì?
