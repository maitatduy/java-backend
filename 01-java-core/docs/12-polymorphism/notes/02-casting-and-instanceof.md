# 2. Ép kiểu và instanceof

## Mục lục

1. [Upcast và downcast](#21-upcast-và-downcast)
2. [ClassCastException](#22-classcastexception)
3. [Toán tử instanceof](#23-toán-tử-instanceof)
4. [Pattern matching cho instanceof](#24-pattern-matching-cho-instanceof)
5. [instanceof và getClass](#25-instanceof-và-getclass)
6. [Khi nào cần downcast](#26-khi-nào-cần-downcast)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 Upcast và downcast

| | Upcast | Downcast |
|---|---|---|
| Hướng | Con lên cha | Cha xuống con |
| Cú pháp | Tự động | Phải ghi `(KiểuCon)` |
| An toàn | Luôn an toàn | Có thể ném `ClassCastException` |
| Ví dụ | `Animal a = dog;` | `Dog d = (Dog) a;` |

```java
Animal a = new Dog();       // upcast
Dog d = (Dog) a;            // downcast: object thật là Dog nên thành công
d.fetch();                  // gọi được method riêng của Dog
```

Ép kiểu **không thay đổi object**. Object vẫn là `Dog` từ đầu tới cuối. Ép kiểu chỉ đổi **kiểu khai báo** của biến, tức đổi những method được phép gọi.

```text
                heap
a (Animal) --+
             +--->  Dog object
d (Dog)    --+
```

---

## 2.2 ClassCastException

Downcast sai kiểu thật biên dịch được nhưng **lỗi lúc chạy**:

```java
Animal a = new Cat();
Dog d = (Dog) a;            // ClassCastException: class Cat cannot be cast to class Dog
```

Trình biên dịch cho qua vì `Animal` **có thể** là `Dog`. Chỉ lúc chạy JVM mới biết object thật là `Cat`.

Ép giữa hai kiểu **không liên quan** thì trình biên dịch chặn luôn:

```java
String s = "hi";
Integer i = (Integer) s;    // lỗi biên dịch: incompatible types
```

---

## 2.3 Toán tử instanceof

`instanceof` kiểm tra object có phải là một kiểu nào đó không, **bao gồm cả kiểu con**:

```java
Animal a = new Dog();
a instanceof Dog        // true
a instanceof Animal     // true
a instanceof Object     // true
a instanceof Cat        // false

Animal n = null;
n instanceof Animal     // false, null không là instance của kiểu nào
```

Kiểm tra trước khi downcast để tránh `ClassCastException`:

```java
if (a instanceof Dog) {
    Dog d = (Dog) a;
    d.fetch();
}
```

`instanceof` với kiểu không liên quan bị chặn lúc biên dịch: `"hi" instanceof Integer` là lỗi.

---

## 2.4 Pattern matching cho instanceof

Từ Java 16, `instanceof` vừa kiểm tra vừa khai báo biến đã ép kiểu, gọi là **pattern matching**:

```java
if (a instanceof Dog d) {       // nếu đúng, d là a đã ép sang Dog
    d.fetch();
}
```

Biến pattern chỉ dùng được ở nơi trình biên dịch **chắc chắn** điều kiện đúng:

```java
if (a instanceof Dog d && d.isTrained()) {     // dùng được sau &&
    d.fetch();
}

if (!(a instanceof Dog d)) {
    return;
}
d.fetch();                                      // dùng được: tới đây chắc chắn là Dog

if (a instanceof Dog d || d.isTrained()) { }    // lỗi: d chưa chắc có ở vế phải
```

Viết `equals` gọn hơn:

```java
@Override
public boolean equals(Object o) {
    return o instanceof Point p && x == p.x && y == p.y;
}
```

Từ Java 21, pattern matching còn dùng được trong `switch`:

```java
String describe(Shape s) {
    return switch (s) {
        case Circle c -> "Tròn bán kính " + c.radius();
        case Rectangle r -> "Chữ nhật " + r.w() + "x" + r.h();
        default -> "Hình khác";
    };
}
```

Repo này dùng Java 17 nên pattern matching cho `switch` chưa dùng được, chỉ dùng được với `instanceof`.

---

## 2.5 instanceof và getClass

| | `instanceof` | `getClass() ==` |
|---|---|---|
| Kiểu con có khớp không | Có | Không |
| `null` | Trả `false` | Gọi trên `null` ném NPE |

```java
Animal a = new Puppy();         // Puppy extends Dog
a instanceof Dog                // true
a.getClass() == Dog.class       // false, kiểu thật là Puppy
a.getClass().getSimpleName()    // "Puppy"
```

Trong `equals`, hai cách cho kết quả khác nhau khi có class con:

- `getClass() != o.getClass()`: object class con **không bao giờ** bằng object class cha. Cách IntelliJ sinh mặc định, an toàn khi class có thể bị kế thừa.
- `instanceof`: class con có thể bằng class cha, dễ phá vỡ tính đối xứng của `equals`. Chỉ nên dùng khi class là `final`.

---

## 2.6 Khi nào cần downcast

Downcast và `instanceof` thường là **dấu hiệu thiết kế chưa tốt**: code đang hỏi "mày là loại gì" thay vì để đa hình làm việc.

```java
// mùi code: phải sửa mỗi khi thêm loại nhân viên
for (Employee e : staff) {
    if (e instanceof Manager m) pay += m.getSalary() + m.getBonus();
    else if (e instanceof Intern i) pay += i.getStipend();
    else pay += e.getSalary();
}

// đa hình: mỗi class tự biết cách tính lương
for (Employee e : staff) {
    pay += e.calculatePay();
}
```

Các trường hợp downcast là hợp lý:

- Cài đặt `equals(Object o)`.
- Xử lý dữ liệu từ nguồn không có kiểu như `Object` đọc từ JSON hay từ collection cũ không dùng generics.
- Xử lý tập kiểu đóng như sealed class, mỗi kiểu cần xử lý khác hẳn nhau và không hợp để đưa logic vào class.

---

## 2.7 Câu hỏi ôn tập

1. Upcast và downcast khác nhau thế nào? Cái nào cần ghi ép kiểu?
2. Ép kiểu có thay đổi object không?
3. Khi nào downcast ném `ClassCastException`? Lỗi xảy ra lúc biên dịch hay lúc chạy?
4. `null instanceof Animal` trả về gì?
5. Viết lại `if (a instanceof Dog) { Dog d = (Dog) a; }` bằng pattern matching.
6. Vì sao `if (a instanceof Dog d || d.isTrained())` lỗi biên dịch?
7. `instanceof` và `getClass() ==` khác nhau thế nào với class con?
8. Vì sao chuỗi `if instanceof` dài là mùi code? Sửa thế nào?
