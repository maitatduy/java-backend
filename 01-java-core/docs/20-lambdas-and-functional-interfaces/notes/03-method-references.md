# 3. Method reference

## Mục lục

1. [Method reference là gì](#31-method-reference-là-gì)
2. [Method static](#32-method-static)
3. [Method của một object cụ thể](#33-method-của-một-object-cụ-thể)
4. [Method instance của một kiểu bất kỳ](#34-method-instance-của-một-kiểu-bất-kỳ)
5. [Constructor reference](#35-constructor-reference)
6. [Ghép đúng với functional interface](#36-ghép-đúng-với-functional-interface)
7. [Khi nào dùng method reference](#37-khi-nào-dùng-method-reference)
8. [Câu hỏi ôn tập](#38-câu-hỏi-ôn-tập)

---

## 3.1 Method reference là gì

Khi lambda **chỉ gọi đúng một method có sẵn**, có thể viết gọn hơn bằng **method reference** với toán tử `::`:

```java
names.forEach(s -> System.out.println(s));
names.forEach(System.out::println);            // tương đương

users.stream().map(u -> u.getEmail());
users.stream().map(User::getEmail);            // tương đương
```

Có bốn loại:

| Loại | Cú pháp | Lambda tương đương |
|---|---|---|
| Method static | `Integer::parseInt` | `s -> Integer.parseInt(s)` |
| Method của object cụ thể | `System.out::println` | `x -> System.out.println(x)` |
| Method instance của kiểu bất kỳ | `String::length` | `s -> s.length()` |
| Constructor | `ArrayList::new` | `() -> new ArrayList<>()` |

---

## 3.2 Method static

```java
Function<String, Integer> parse = Integer::parseInt;
parse.apply("42");                  // 42

BinaryOperator<Integer> add = Integer::sum;
IntBinaryOperator max = Math::max;
Function<Order, OrderDto> toDto = OrderMapper::toDto;   // method static tự viết
```

Tham số của functional interface được truyền **nguyên vẹn** vào method static.

---

## 3.3 Method của một object cụ thể

Object đã có sẵn **trước** khi gọi:

```java
PrintStream out = System.out;
Consumer<String> print = out::println;

EmailService mail = ...;
orders.forEach(mail::sendConfirmation);         // mail.sendConfirmation(order)

String prefix = "ORD-";
Predicate<String> hasPrefix = prefix::equals;   // prefix.equals(s)

orders.forEach(this::process);                  // method của chính class hiện tại
```

---

## 3.4 Method instance của một kiểu bất kỳ

Đây là loại dễ nhầm nhất. **Tham số đầu tiên** của functional interface trở thành **object nhận lời gọi**:

```java
Function<String, Integer> len = String::length;
// len.apply("hello")  ==>  "hello".length()

Function<String, String> upper = String::toUpperCase;
// upper.apply("a")  ==>  "a".toUpperCase()

BiFunction<String, Integer, String> repeat = String::repeat;
// repeat.apply("ab", 3)  ==>  "ab".repeat(3)

Comparator<String> cmp = String::compareTo;
// cmp.compare(a, b)  ==>  a.compareTo(b)
```

```text
Kiểu::method  với interface (A, B, ...) -> R
    ==>   a.method(b, ...)
```

Hay gặp nhất với getter:

```java
Comparator.comparing(User::getName)
users.stream().map(User::getEmail)
users.stream().filter(User::isActive)
```

---

## 3.5 Constructor reference

```java
Supplier<List<String>> listMaker = ArrayList::new;          // new ArrayList<>()
Function<String, User> userMaker = User::new;               // new User(name)
BiFunction<String, Integer, User> maker2 = User::new;       // new User(name, age)

Function<Integer, int[]> arrMaker = int[]::new;             // new int[n]
String[] arr = list.toArray(String[]::new);
```

Constructor nào được chọn phụ thuộc vào functional interface: `Supplier` chọn constructor không tham số, `Function<String, User>` chọn constructor nhận `String`.

```java
Map<String, List<Order>> byCustomer = ...;
byCustomer.computeIfAbsent(name, k -> new ArrayList<>());
byCustomer.computeIfAbsent(name, ArrayList::new);
// lỗi: invalid constructor reference, không có new ArrayList<>(String)

Map<Integer, List<String>> byYear = ...;
byYear.computeIfAbsent(2024, ArrayList::new);
// biên dịch được nhưng gọi new ArrayList<>(2024): khóa thành dung lượng ban đầu
```

Bẫy thứ hai nguy hiểm hơn vì không báo lỗi. Với `computeIfAbsent`, luôn viết lambda `k -> new ArrayList<>()`.

---

## 3.6 Ghép đúng với functional interface

Một method reference có thể khớp nhiều interface, tùy số tham số:

```java
Supplier<String> s = String::new;                       // new String()
Function<char[], String> f = String::new;               // new String(char[])

Function<String, Integer> parse = Integer::valueOf;     // valueOf(String)
IntFunction<Integer> box = Integer::valueOf;            // valueOf(int)
```

Khi trình biên dịch báo `incompatible types: invalid method reference`, hãy đếm:

1. Functional interface nhận **bao nhiêu** tham số và trả kiểu gì.
2. Method được tham chiếu cần **bao nhiêu** tham số, có cần object nhận lời gọi không.
3. Với loại "kiểu bất kỳ", object nhận lời gọi chiếm **một** tham số.

```java
Function<String, Integer> bad = String::compareTo;
// lỗi: compareTo cần object và một tham số, tức hai đầu vào, Function chỉ có một
```

---

## 3.7 Khi nào dùng method reference

Dùng khi nó **rõ hơn** lambda:

```java
.map(User::getName)                     // rõ hơn u -> u.getName()
.forEach(System.out::println)
.toArray(String[]::new)
```

Giữ lambda khi:

```java
.map(u -> u.getAddress().getCity())     // gọi nhiều method nối nhau
.filter(o -> o.getTotal() > 1_000_000)  // có thêm phép so sánh
.map(s -> s.substring(0, 3))            // có tham số cố định
```

Lambda dài hơn ba dòng nên tách thành method có tên rồi tham chiếu:

```java
.filter(this::isEligibleForDiscount)
```

Tên method nói rõ ý định, và method đó test riêng được.

---

## 3.8 Câu hỏi ôn tập

1. Method reference là gì? Khi nào dùng được?
2. Kể bốn loại method reference, mỗi loại một ví dụ.
3. `String::length` gán cho `Function<String, Integer>`, khi gọi `apply("hi")` thực chất làm gì?
4. `String::compareTo` khớp với interface nào: `Function` hay `Comparator`? Vì sao?
5. `User::new` chọn constructor nào?
6. `computeIfAbsent(k, ArrayList::new)` sai thế nào với khóa `String` và với khóa `Integer`?
7. Khi nào nên giữ lambda thay vì method reference?
