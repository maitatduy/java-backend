# 3. Liên kết tĩnh và động

## Mục lục

1. [Hai loại đa hình](#31-hai-loại-đa-hình)
2. [Liên kết tĩnh](#32-liên-kết-tĩnh)
3. [Liên kết động](#33-liên-kết-động)
4. [Cái gì đa hình và cái gì không](#34-cái-gì-đa-hình-và-cái-gì-không)
5. [Overload kết hợp override](#35-overload-kết-hợp-override)
6. [JVM chọn method thế nào](#36-jvm-chọn-method-thế-nào)
7. [Câu hỏi ôn tập](#37-câu-hỏi-ôn-tập)

---

## 3.1 Hai loại đa hình

| | Đa hình lúc biên dịch | Đa hình lúc chạy |
|---|---|---|
| Tên khác | Static polymorphism, liên kết tĩnh, early binding | Dynamic polymorphism, liên kết động, late binding |
| Cơ chế | **Overloading** | **Overriding** |
| Ai quyết định | Trình biên dịch | JVM |
| Dựa vào | Kiểu khai báo của đối số | Kiểu thật của object |

Khi nói "đa hình" trong OOP, người ta thường muốn nói **đa hình lúc chạy**.

---

## 3.2 Liên kết tĩnh

Trình biên dịch chọn **chữ ký method** dựa trên kiểu **khai báo** của đối số:

```java
static void greet(Animal a) { System.out.println("Chào động vật"); }
static void greet(Dog d)    { System.out.println("Chào chó"); }

Animal a = new Dog();
greet(a);               // Chào động vật: kiểu khai báo là Animal
greet(new Dog());       // Chào chó
greet((Dog) a);         // Chào chó
```

Dù object thật là `Dog`, lời gọi `greet(a)` đã được "khóa" vào `greet(Animal)` từ lúc biên dịch.

Các lời gọi luôn liên kết tĩnh:

- Method `static`.
- Method `private`.
- Method `final`.
- Constructor.
- Lời gọi `super.method()`.

Với những method này JVM không cần tìm kiếm lúc chạy, vì không thể có bản ghi đè nào khác.

---

## 3.3 Liên kết động

Với method instance không `private`, không `final`, không `static`, JVM chọn **bản cài đặt** dựa trên **kiểu thật** của object lúc chạy:

```java
Animal a = new Dog();
a.makeSound();          // Dog.makeSound
a = new Cat();
a.makeSound();          // Cat.makeSound, cùng một dòng code nhưng chạy method khác
```

Trong Java, mọi method instance mặc định là **virtual**, tức có thể bị ghi đè và được chọn lúc chạy. Khác với C++ phải ghi `virtual` thì mới có liên kết động.

---

## 3.4 Cái gì đa hình và cái gì không

| Thành phần | Đa hình lúc chạy | Chọn theo |
|---|---|---|
| Method instance được override | **Có** | Kiểu thật |
| Method `static` | Không, chỉ bị che | Kiểu khai báo |
| Method `private` | Không, class con không thấy | Class khai báo |
| Method `final` | Không override được | Class khai báo |
| Field | Không, chỉ bị che | Kiểu khai báo |

```java
class Parent {
    String name = "parent";
    static String kind() { return "static parent"; }
    String who() { return "parent"; }
}
class Child extends Parent {
    String name = "child";
    static String kind() { return "static child"; }
    @Override String who() { return "child"; }
}

Parent p = new Child();
p.name          // parent
p.kind()        // static parent
p.who()         // child, chỉ method instance là đa hình
```

Ghi nhớ: **chỉ method instance là đa hình**. Đây là một lý do nữa để field luôn `private` và truy cập qua getter, vì getter thì ghi đè được.

---

## 3.5 Overload kết hợp override

Khi có cả overload và override, Java làm **hai bước**:

1. **Lúc biên dịch**: dựa vào kiểu khai báo của **object nhận lời gọi** và của **đối số**, chọn ra **một chữ ký**.
2. **Lúc chạy**: dựa vào kiểu thật của **object nhận lời gọi**, chọn **bản cài đặt** của chữ ký đó.

```java
class Animal {
    void meet(Animal other) { System.out.println("Animal gặp Animal"); }
}
class Dog extends Animal {
    @Override void meet(Animal other) { System.out.println("Dog gặp Animal"); }
    void meet(Dog other) { System.out.println("Dog gặp Dog"); }
}

Animal a = new Dog();
Animal b = new Dog();
a.meet(b);              // Dog gặp Animal
```

Phân tích:

1. Kiểu khai báo của `a` là `Animal`, chỉ có `meet(Animal)`. Kiểu khai báo của `b` là `Animal`. Chọn chữ ký `meet(Animal)`.
2. Object thật của `a` là `Dog`, có ghi đè `meet(Animal)`. Chạy `Dog.meet(Animal)`.

Bản `meet(Dog)` không bao giờ được xét, vì Java chỉ liên kết động theo object **nhận lời gọi**, không theo đối số. Gọi là **single dispatch**. Muốn chọn theo cả kiểu đối số phải dùng mẫu thiết kế Visitor.

---

## 3.6 JVM chọn method thế nào

Mỗi class có một **bảng method ảo**, tiếng Anh là virtual method table, viết tắt vtable. Mỗi ô của bảng trỏ tới bản cài đặt sẽ chạy cho method đó.

```text
vtable của Animal          vtable của Dog
makeSound -> Animal.makeSound    makeSound -> Dog.makeSound   (ghi đè)
eat       -> Animal.eat          eat       -> Animal.eat      (kế thừa)
toString  -> Object.toString     toString  -> Object.toString
```

Khi gọi `a.makeSound()`:

1. Lấy class thật của object mà `a` trỏ tới, ở đây là `Dog`.
2. Tra ô `makeSound` trong vtable của `Dog`.
3. Nhảy tới `Dog.makeSound` và chạy.

Việc tra bảng rất nhanh. Ngoài ra trình biên dịch JIT của JVM còn tối ưu tiếp: nếu một chỗ gọi luôn gặp cùng một class, JIT gọi thẳng hoặc chèn luôn code method vào chỗ gọi. Vì vậy **đừng lo đa hình làm chậm chương trình**.

---

## 3.7 Câu hỏi ôn tập

1. Phân biệt đa hình lúc biên dịch và đa hình lúc chạy.
2. Có `greet(Animal)` và `greet(Dog)`, `Animal a = new Dog(); greet(a);` chạy bản nào?
3. Những loại method nào luôn liên kết tĩnh?
4. Vì sao field không đa hình? Hệ quả với thiết kế là gì?
5. Giải thích hai bước Java dùng khi vừa có overload vừa có override.
6. Single dispatch là gì?
7. vtable là gì? JVM dùng nó thế nào khi gọi method?
8. Đa hình có làm chương trình chậm đáng kể không?
