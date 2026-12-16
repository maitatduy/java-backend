# 2. Functional interface có sẵn

## Mục lục

1. [Gói java.util.function](#21-gói-javautilfunction)
2. [Function](#22-function)
3. [Predicate](#23-predicate)
4. [Consumer và Supplier](#24-consumer-và-supplier)
5. [Biến thể Bi và Operator](#25-biến-thể-bi-và-operator)
6. [Bản cho kiểu primitive](#26-bản-cho-kiểu-primitive)
7. [Khi nào tự tạo functional interface](#27-khi-nào-tự-tạo-functional-interface)
8. [Câu hỏi ôn tập](#28-câu-hỏi-ôn-tập)

---

## 2.1 Gói java.util.function

Java có sẵn hơn 40 functional interface trong `java.util.function`. Bốn interface cốt lõi:

| Interface | Method | Nhận | Trả | Ý nghĩa |
|---|---|---|---|---|
| `Function<T, R>` | `R apply(T t)` | Một giá trị | Một giá trị | Biến đổi |
| `Predicate<T>` | `boolean test(T t)` | Một giá trị | `boolean` | Kiểm tra điều kiện |
| `Consumer<T>` | `void accept(T t)` | Một giá trị | Không | Làm gì đó với giá trị |
| `Supplier<T>` | `T get()` | Không | Một giá trị | Cung cấp giá trị |

Cộng thêm các interface cũ hơn cũng là functional interface: `Runnable`, `Callable<V>`, `Comparator<T>`.

Cách nhớ: nhìn vào **có nhận gì** và **có trả gì**.

```text
nhận T, trả R        -> Function<T, R>
nhận T, trả boolean  -> Predicate<T>
nhận T, không trả    -> Consumer<T>
không nhận, trả T    -> Supplier<T>
không nhận, không trả -> Runnable
```

---

## 2.2 Function

```java
Function<String, Integer> length = s -> s.length();
length.apply("hello");          // 5

Function<User, String> toEmail = u -> u.getEmail();
Function<Order, OrderDto> toDto = o -> new OrderDto(o.getId(), o.getTotal());
```

Dùng ở đâu:

```java
users.stream().map(u -> u.getEmail())          // map nhận Function
map.computeIfAbsent(key, k -> new ArrayList<>())
Comparator.comparing(u -> u.getName())          // comparing nhận Function trích khóa
optional.map(u -> u.getName())
```

`Function.identity()` trả về hàm giữ nguyên đầu vào, hay dùng với `Collectors.toMap`.

---

## 2.3 Predicate

```java
Predicate<String> isEmpty = s -> s.isEmpty();
Predicate<User> isAdult = u -> u.getAge() >= 18;
Predicate<Order> isPaid = o -> o.getStatus() == OrderStatus.PAID;

isAdult.test(user);
```

Dùng ở đâu:

```java
list.removeIf(s -> s.isBlank());
users.stream().filter(u -> u.isActive())
optional.filter(u -> u.isVerified())
```

Kết hợp điều kiện bằng default method:

```java
Predicate<User> canBuy = isAdult.and(User::isVerified);
Predicate<User> needReview = isAdult.negate().or(u -> u.getReports() > 3);
Predicate<String> notBlank = Predicate.not(String::isBlank);       // Java 11
```

---

## 2.4 Consumer và Supplier

**Consumer** nhận giá trị và **làm gì đó**, không trả về: in ra, lưu, gửi đi.

```java
Consumer<String> printer = s -> System.out.println(s);
Consumer<Order> sendMail = o -> mailService.sendConfirmation(o);

names.forEach(printer);
optional.ifPresent(u -> log.info("Tìm thấy {}", u.getName()));

Consumer<String> both = printer.andThen(s -> audit.log(s));
```

**Supplier** không nhận gì, **cung cấp** một giá trị khi được gọi. Hay dùng để **trì hoãn** việc tạo giá trị:

```java
Supplier<LocalDateTime> now = () -> LocalDateTime.now();
Supplier<List<String>> listFactory = () -> new ArrayList<>();

User u = optional.orElseGet(() -> userRepository.createGuest());   // chỉ tạo khi cần
Objects.requireNonNull(x, () -> "Thiếu x lúc " + LocalTime.now());  // chỉ tạo chuỗi khi lỗi
```

Lợi ích của Supplier: đoạn code tốn kém chỉ chạy **khi thật sự cần**, gọi là đánh giá lười, lazy evaluation.

---

## 2.5 Biến thể Bi và Operator

| Interface | Method | Ý nghĩa |
|---|---|---|
| `BiFunction<T, U, R>` | `R apply(T t, U u)` | Hai đầu vào, một kết quả |
| `BiPredicate<T, U>` | `boolean test(T t, U u)` | Điều kiện trên hai giá trị |
| `BiConsumer<T, U>` | `void accept(T t, U u)` | Làm gì đó với hai giá trị |
| `UnaryOperator<T>` | `T apply(T t)` | `Function<T, T>`: vào ra cùng kiểu |
| `BinaryOperator<T>` | `T apply(T a, T b)` | `BiFunction<T, T, T>`: gộp hai giá trị cùng kiểu |

```java
BiFunction<String, Integer, String> repeat = (s, n) -> s.repeat(n);
repeat.apply("ab", 3);                  // "ababab"

map.forEach((k, v) -> System.out.println(k + "=" + v));    // BiConsumer
map.replaceAll((k, v) -> v * 2);                           // BiFunction

UnaryOperator<String> upper = s -> s.toUpperCase();
names.replaceAll(upper);

BinaryOperator<Integer> add = (a, b) -> a + b;
numbers.stream().reduce(0, add);
map.merge(key, 1, Integer::sum);                           // BinaryOperator
```

Không có `TriFunction` sẵn. Cần ba tham số thì tự tạo functional interface, hoặc gom tham số vào một record.

---

## 2.6 Bản cho kiểu primitive

`Function<Integer, Integer>` phải boxing mỗi lần gọi. Java có các bản riêng cho `int`, `long`, `double` để tránh chi phí đó:

| Nhóm | Ví dụ |
|---|---|
| Nhận primitive | `IntFunction<R>`, `IntPredicate`, `IntConsumer` |
| Trả primitive | `ToIntFunction<T>`, `ToDoubleFunction<T>`, `IntSupplier`, `BooleanSupplier` |
| Primitive sang primitive | `IntUnaryOperator`, `IntBinaryOperator`, `IntToLongFunction` |
| Đối tượng và primitive | `ObjIntConsumer<T>` |

```java
IntPredicate even = n -> n % 2 == 0;
IntBinaryOperator max = (a, b) -> Math.max(a, b);
ToIntFunction<String> len = s -> s.length();

Comparator.comparingInt(User::getAge);          // nhận ToIntFunction, không boxing
users.stream().mapToInt(User::getAge).sum();    // trả IntStream
```

Tên method cũng khác: `applyAsInt`, `applyAsLong`, `getAsInt`, `test`.

---

## 2.7 Khi nào tự tạo functional interface

Ưu tiên interface có sẵn. Tự tạo khi:

- Tên có sẵn **không nói lên ý nghĩa** nghiệp vụ: `DiscountPolicy` rõ hơn `UnaryOperator<BigDecimal>`.
- Cần **ném checked exception**: các interface có sẵn không khai báo `throws`.
- Cần **nhiều hơn hai** tham số.
- Cần thêm default method riêng.

```java
@FunctionalInterface
public interface PriceRule {
    BigDecimal apply(BigDecimal price, Customer customer);

    default PriceRule then(PriceRule next) {
        return (p, c) -> next.apply(apply(p, c), c);
    }
}

@FunctionalInterface
public interface CheckedFunction<T, R> {
    R apply(T t) throws Exception;
}
```

Luôn đặt `@FunctionalInterface` để trình biên dịch bảo vệ quy tắc một abstract method.

---

## 2.8 Câu hỏi ôn tập

1. Nêu bốn functional interface cốt lõi, method của chúng, nhận gì và trả gì.
2. `removeIf` và `filter` nhận interface nào?
3. Supplier giúp đánh giá lười thế nào? Cho ví dụ với `orElseGet`.
4. `UnaryOperator<T>` và `Function<T, T>` liên hệ thế nào?
5. `Map.merge` nhận interface nào ở tham số thứ ba?
6. Vì sao có `IntPredicate`, `ToIntFunction`?
7. Khi nào nên tự tạo functional interface?
