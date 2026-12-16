# 1. Cơ bản về đa hình

## Mục lục

1. [Đa hình là gì](#11-đa-hình-là-gì)
2. [Biến kiểu cha giữ object kiểu con](#12-biến-kiểu-cha-giữ-object-kiểu-con)
3. [Kiểu khai báo và kiểu thật](#13-kiểu-khai-báo-và-kiểu-thật)
4. [Dynamic dispatch](#14-dynamic-dispatch)
5. [Mảng và tham số đa hình](#15-mảng-và-tham-số-đa-hình)
6. [Lợi ích của đa hình](#16-lợi-ích-của-đa-hình)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Đa hình là gì

**Đa hình**, tiếng Anh là polymorphism, nghĩa là "nhiều hình dạng": **cùng một lời gọi method, nhưng mỗi object thực hiện theo cách riêng**.

```java
Animal[] animals = { new Dog(), new Cat(), new Cow() };
for (Animal a : animals) {
    a.makeSound();          // Gâu, Meo, Ò ò
}
```

Code gọi `a.makeSound()` **không biết** và **không cần biết** `a` là chó, mèo hay bò. Mỗi object tự biết cách kêu của mình.

Ví dụ đời thường: nút "In" trên máy tính. Bạn bấm cùng một nút, máy in laser, máy in phun, máy in PDF đều in được, mỗi loại theo cách riêng.

Đa hình trong Java dựa trên hai thứ đã học:

- **Kế thừa** hoặc **interface**: tạo quan hệ kiểu cha và kiểu con.
- **Override**: class con định nghĩa lại hành vi.

---

## 1.2 Biến kiểu cha giữ object kiểu con

Vì `Dog` **là một** `Animal`, biến kiểu `Animal` được phép trỏ tới object `Dog`:

```java
Animal a = new Dog();       // upcasting, tự động, luôn an toàn
Object o = new Dog();       // Dog cũng là Object
```

Chuyển từ kiểu con lên kiểu cha gọi là **upcasting**. Upcasting luôn **an toàn** và **tự động**, không cần viết ép kiểu, vì mọi thứ `Animal` làm được thì `Dog` đều làm được.

Chiều ngược lại không tự động:

```java
Dog d = new Animal();       // lỗi: Animal chưa chắc là Dog
```

---

## 1.3 Kiểu khai báo và kiểu thật

Mỗi biến tham chiếu có **hai** kiểu:

```java
Animal a = new Dog();
```

| Kiểu | Trong ví dụ | Biết khi nào | Quyết định điều gì |
|---|---|---|---|
| Kiểu khai báo, compile-time type | `Animal` | Lúc biên dịch | **Được gọi** những method nào |
| Kiểu thật, runtime type | `Dog` | Lúc chạy | **Bản nào** của method được chạy |

```java
class Animal {
    void makeSound() { System.out.println("..."); }
}
class Dog extends Animal {
    @Override void makeSound() { System.out.println("Gâu"); }
    void fetch() { System.out.println("Nhặt bóng"); }
}

Animal a = new Dog();
a.makeSound();          // được gọi vì Animal có makeSound, chạy bản của Dog: Gâu
a.fetch();              // lỗi biên dịch: Animal không có fetch
```

Hai câu hỏi cần trả lời cho mọi lời gọi method:

1. **Kiểu khai báo** có method này không? Không có thì lỗi biên dịch.
2. **Kiểu thật** có ghi đè method này không? Có thì chạy bản ghi đè, không thì chạy bản của cha.

---

## 1.4 Dynamic dispatch

**Dynamic dispatch**, còn gọi là liên kết động hoặc late binding, là cơ chế JVM **chọn method lúc chạy** dựa trên kiểu thật của object.

```java
static void play(Animal a) {
    a.makeSound();
}

play(new Dog());        // Gâu
play(new Cat());        // Meo
```

Method `play` chỉ được biên dịch **một lần**. Nhưng mỗi lần chạy, JVM nhìn vào object thật để chọn đúng `makeSound`.

Dynamic dispatch hoạt động qua **nhiều tầng**: nếu `Puppy extends Dog` mà không ghi đè `makeSound`, gọi trên `Puppy` sẽ chạy bản gần nhất trong cây kế thừa, tức bản của `Dog`.

```text
Puppy không có makeSound  ->  tìm ở Dog: có  ->  chạy Dog.makeSound
```

---

## 1.5 Mảng và tham số đa hình

### Mảng và list chứa nhiều kiểu con

```java
List<Shape> shapes = List.of(
    new Circle(1),
    new Rectangle(2, 3),
    new Triangle(3, 4, 5)
);

double total = 0;
for (Shape s : shapes) {
    total += s.area();          // mỗi hình tự tính diện tích
}
```

### Tham số kiểu cha nhận mọi kiểu con

```java
static void printArea(Shape s) {
    System.out.printf("%s: %.2f%n", s.getClass().getSimpleName(), s.area());
}

printArea(new Circle(2));
printArea(new Rectangle(2, 5));
```

### Kiểu trả về là kiểu cha

```java
static Shape create(String type) {
    return switch (type) {
        case "circle" -> new Circle(1);
        case "square" -> new Rectangle(1, 1);
        default -> throw new IllegalArgumentException(type);
    };
}
```

Bên gọi chỉ biết nhận về một `Shape`, không phụ thuộc vào class cụ thể. Đây là ý tưởng của mẫu **Factory**.

---

## 1.6 Lợi ích của đa hình

| Lợi ích | Giải thích |
|---|---|
| Code tổng quát | Một method `printArea(Shape)` dùng cho mọi hình |
| Dễ mở rộng | Thêm `Hexagon` không phải sửa code dùng `Shape` |
| Bớt `if` và `switch` | Không phải kiểm tra loại object để xử lý |
| Giảm phụ thuộc | Code chỉ biết kiểu cha, không biết class cụ thể |
| Dễ test | Thay object thật bằng object giả cùng kiểu cha |

So sánh hai cách:

```java
// không đa hình: thêm loại mới phải sửa ở đây
static double area(Object s) {
    if (s instanceof Circle c) return Math.PI * c.r * c.r;
    if (s instanceof Rectangle r) return r.w * r.h;
    throw new IllegalArgumentException();
}

// đa hình: thêm loại mới chỉ cần thêm class
static double area(Shape s) {
    return s.area();
}
```

---

## 1.7 Câu hỏi ôn tập

1. Đa hình là gì? Cho một ví dụ đời thường.
2. Đa hình trong Java dựa trên những cơ chế nào?
3. Upcasting là gì? Vì sao luôn an toàn?
4. Với `Animal a = new Dog();`, kiểu khai báo và kiểu thật là gì? Mỗi kiểu quyết định điều gì?
5. `a.fetch()` có biên dịch được không khi `fetch` chỉ có ở `Dog`?
6. Dynamic dispatch là gì?
7. `Puppy extends Dog` không ghi đè `makeSound`. Gọi trên `Puppy` chạy bản nào?
8. Nêu bốn lợi ích của đa hình.
