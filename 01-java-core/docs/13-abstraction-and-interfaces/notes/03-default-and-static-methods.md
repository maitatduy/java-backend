# 3. default, static và private trong interface

## Mục lục

1. [Vì sao cần default method](#31-vì-sao-cần-default-method)
2. [Default method](#32-default-method)
3. [Xung đột default method](#33-xung-đột-default-method)
4. [Static method trong interface](#34-static-method-trong-interface)
5. [Private method trong interface](#35-private-method-trong-interface)
6. [Functional interface](#36-functional-interface)
7. [Câu hỏi ôn tập](#37-câu-hỏi-ôn-tập)

---

## 3.1 Vì sao cần default method

Trước Java 8, thêm một method vào interface sẽ **làm hỏng mọi class** đã cài đặt interface đó, vì chúng chưa cài đặt method mới.

Java 8 muốn thêm `forEach`, `stream`, `removeIf` vào `Collection` và `List`. Có hàng triệu class trên thế giới cài đặt các interface này. Giải pháp là **default method**: method trong interface **có sẵn thân**, class cài đặt không bắt buộc ghi đè.

---

## 3.2 Default method

```java
public interface Greeter {
    String name();

    default String greet() {                // có thân, có từ khóa default
        return "Xin chào, " + name();
    }
}

class Vietnamese implements Greeter {
    @Override public String name() { return "An"; }
    // không ghi đè greet, dùng bản mặc định
}

class English implements Greeter {
    @Override public String name() { return "Bob"; }
    @Override public String greet() { return "Hello, " + name(); }   // ghi đè
}
```

Ví dụ thật trong thư viện Java:

```java
List<Integer> list = new ArrayList<>(List.of(3, 1, 2));
list.sort(Comparator.reverseOrder());       // default method của List
list.forEach(System.out::println);          // default method của Iterable
list.removeIf(x -> x > 2);                  // default method của Collection
```

Default method **không** truy cập được field instance, vì interface không có field instance. Nó chỉ gọi được các method khác của interface.

---

## 3.3 Xung đột default method

Khi một class cài đặt hai interface có default method **cùng chữ ký**:

```java
interface A { default String hi() { return "A"; } }
interface B { default String hi() { return "B"; } }

class C implements A, B { }
```

```text
types A and B are incompatible;
  class C inherits unrelated defaults for hi() from types A and B
```

Class phải tự ghi đè và có thể chọn gọi bản nào bằng cú pháp `TênInterface.super.method()`:

```java
class C implements A, B {
    @Override
    public String hi() {
        return A.super.hi() + B.super.hi();     // "AB"
    }
}
```

Ba quy tắc giải quyết xung đột, theo thứ tự ưu tiên:

1. **Class thắng**: method trong class hoặc class cha luôn được ưu tiên hơn default method của interface.
2. **Interface cụ thể hơn thắng**: nếu `B extends A` và cả hai có default `hi()`, bản của `B` được dùng.
3. **Còn lại**: class phải tự ghi đè, nếu không thì lỗi biên dịch.

---

## 3.4 Static method trong interface

Từ Java 8, interface có **static method**, thường là method tiện ích hoặc method tạo object:

```java
public interface Shape {
    double area();

    static Shape square(double side) {
        return () -> side * side;           // lambda, học ở phần 20
    }
}

Shape s = Shape.square(3);
```

Quy tắc:

- Gọi qua **tên interface**: `Shape.square(3)`.
- **Không** được kế thừa: class cài đặt `Shape` không gọi được `square` qua tên class của mình.

Ví dụ thật: `List.of(...)`, `Map.of(...)`, `Comparator.comparing(...)`, `Path.of(...)`.

---

## 3.5 Private method trong interface

Từ Java 9, interface có **private method** để chia sẻ code giữa các default method mà không lộ ra ngoài:

```java
public interface Logger {
    void write(String line);

    default void info(String msg)  { write(format("INFO", msg)); }
    default void error(String msg) { write(format("ERROR", msg)); }

    private String format(String level, String msg) {
        return "[" + level + "] " + LocalTime.now() + " " + msg;
    }
}
```

Tóm tắt các loại method trong interface:

| Loại | Từ phiên bản | Có thân | Class cài đặt có thấy không |
|---|---|---|---|
| Abstract | Java 1 | Không | Có, bắt buộc cài đặt |
| `default` | Java 8 | Có | Có, ghi đè được |
| `static` | Java 8 | Có | Không, gọi qua tên interface |
| `private` | Java 9 | Có | Không |

---

## 3.6 Functional interface

**Functional interface** là interface có **đúng một** abstract method. Default, static và private method không tính:

```java
@FunctionalInterface
public interface Validator {
    boolean validate(String input);

    default Validator and(Validator other) {
        return s -> validate(s) && other.validate(s);
    }
}
```

Annotation `@FunctionalInterface` không bắt buộc nhưng nên dùng: trình biên dịch báo lỗi nếu interface có nhiều hơn một abstract method.

Functional interface là kiểu của **lambda**:

```java
Validator notEmpty = s -> !s.isEmpty();
Validator shortText = s -> s.length() < 10;
notEmpty.and(shortText).validate("hello");      // true
```

Ví dụ thật: `Runnable`, `Comparator`, `Predicate`, `Function`. Lambda và functional interface được học kỹ ở phần 20.

---

## 3.7 Câu hỏi ôn tập

1. Default method ra đời để giải quyết vấn đề gì?
2. Default method có truy cập field instance được không?
3. Class cài đặt hai interface có default method trùng chữ ký thì sao? Sửa thế nào?
4. Nêu ba quy tắc giải quyết xung đột default method.
5. Static method trong interface được gọi thế nào? Class cài đặt có kế thừa không?
6. Private method trong interface dùng để làm gì? Có từ phiên bản nào?
7. Functional interface là gì? Default method có tính không?
8. Vì sao nên viết `@FunctionalInterface`?
