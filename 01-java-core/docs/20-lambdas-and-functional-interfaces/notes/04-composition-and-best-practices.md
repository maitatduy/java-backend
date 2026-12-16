# 4. Kết hợp hàm và thực hành tốt

## Mục lục

1. [Kết hợp Function](#41-kết-hợp-function)
2. [Kết hợp Predicate và Consumer](#42-kết-hợp-predicate-và-consumer)
3. [Comparator nối chuỗi](#43-comparator-nối-chuỗi)
4. [Hàm trả về hàm](#44-hàm-trả-về-hàm)
5. [Exception trong lambda](#45-exception-trong-lambda)
6. [Thực hành tốt](#46-thực-hành-tốt)
7. [Câu hỏi ôn tập](#47-câu-hỏi-ôn-tập)

---

## 4.1 Kết hợp Function

| Method | Ý nghĩa | Thứ tự chạy |
|---|---|---|
| `f.andThen(g)` | Chạy `f` rồi đưa kết quả cho `g` | `g(f(x))` |
| `f.compose(g)` | Chạy `g` trước rồi đưa cho `f` | `f(g(x))` |

```java
Function<Integer, Integer> dbl = n -> n * 2;
Function<Integer, Integer> inc = n -> n + 1;

dbl.andThen(inc).apply(5);      // (5 * 2) + 1 = 11
dbl.compose(inc).apply(5);      // (5 + 1) * 2 = 12
```

Ứng dụng: xây dựng pipeline xử lý dữ liệu từ các bước nhỏ.

```java
Function<String, String> normalize = String::strip;
Function<String, String> pipeline = normalize
        .andThen(String::toLowerCase)
        .andThen(s -> s.replaceAll("\\s+", "-"));

pipeline.apply("  Hello World  ");      // "hello-world"
```

---

## 4.2 Kết hợp Predicate và Consumer

```java
Predicate<User> active = User::isActive;
Predicate<User> adult = u -> u.getAge() >= 18;
Predicate<User> vip = u -> u.getTier() == Tier.GOLD;

Predicate<User> target = active.and(adult).and(vip.negate());
users.stream().filter(target)...

Predicate<String> isNullOrBlank = Objects::isNull;
isNullOrBlank = isNullOrBlank.or(String::isBlank);
```

`and`, `or` **ngắt mạch** như `&&`, `||`: vế sau không chạy nếu đã biết kết quả.

```java
Consumer<Order> save = repo::save;
Consumer<Order> notify = mail::send;
orders.forEach(save.andThen(notify));       // lưu rồi gửi mail cho từng đơn
```

---

## 4.3 Comparator nối chuỗi

`Comparator` là functional interface có nhiều default và static method nhất:

```java
Comparator<User> cmp = Comparator
        .comparing(User::getCity)                       // theo thành phố
        .thenComparing(User::getAge, Comparator.reverseOrder())  // rồi tuổi giảm dần
        .thenComparing(User::getName);                  // rồi tên

users.sort(cmp);
```

| Method | Ý nghĩa |
|---|---|
| `comparing(keyExtractor)` | So theo khóa trích ra |
| `comparingInt`, `comparingDouble` | Không boxing |
| `thenComparing(...)` | Tiêu chí phụ khi bằng nhau |
| `reversed()` | Đảo toàn bộ thứ tự |
| `naturalOrder()`, `reverseOrder()` | Thứ tự tự nhiên và ngược lại |
| `nullsFirst(c)`, `nullsLast(c)` | Xử lý `null` |

Bẫy với `reversed()`: nó đảo **toàn bộ** chuỗi phía trước, không chỉ tiêu chí cuối.

```java
comparing(User::getCity).thenComparing(User::getAge).reversed()
// đảo cả thành phố lẫn tuổi
comparing(User::getCity).thenComparing(User::getAge, reverseOrder())
// chỉ đảo tuổi
```

---

## 4.4 Hàm trả về hàm

Method có thể **trả về** lambda, tạo ra hàm theo cấu hình:

```java
static Predicate<Order> minTotal(BigDecimal min) {
    return o -> o.getTotal().compareTo(min) >= 0;
}

static Function<BigDecimal, BigDecimal> discount(int percent) {
    BigDecimal factor = BigDecimal.valueOf(100 - percent).movePointLeft(2);
    return price -> price.multiply(factor);
}

orders.stream().filter(minTotal(new BigDecimal("500000")))...
discount(10).apply(new BigDecimal("200000"));       // 180000.00
```

Lambda trả về **mang theo** giá trị `min`, `factor` đã bắt được. Cơ chế này gọi là **closure**.

Strategy học ở phần 12 giờ viết rất gọn:

```java
Map<String, UnaryOperator<BigDecimal>> policies = Map.of(
        "NONE", p -> p,
        "SALE10", discount(10),
        "VIP", p -> p.multiply(new BigDecimal("0.8"))
);
BigDecimal price = policies.get(code).apply(original);
```

---

## 4.5 Exception trong lambda

Functional interface có sẵn **không khai báo `throws`**, nên lambda bên trong không được ném checked exception:

```java
paths.forEach(p -> Files.readString(Path.of(p)));
// lỗi: unreported exception IOException; must be caught or declared to be thrown
```

Các cách xử lý:

```java
// 1. bắt bên trong và bọc thành unchecked
paths.forEach(p -> {
    try {
        process(Files.readString(Path.of(p)));
    } catch (IOException e) {
        throw new UncheckedIOException(e);
    }
});

// 2. tách thành method riêng cho gọn
paths.forEach(this::readAndProcess);

private void readAndProcess(String p) {
    try { ... } catch (IOException e) { throw new UncheckedIOException(e); }
}

// 3. tự viết functional interface có throws và hàm bọc
static <T, R> Function<T, R> unchecked(CheckedFunction<T, R> f) {
    return t -> {
        try { return f.apply(t); }
        catch (Exception e) { throw new RuntimeException(e); }
    };
}
paths.stream().map(unchecked(p -> Files.readString(Path.of(p))))...
```

Không nuốt exception trong lambda bằng `catch` rỗng, quy tắc của phần 15 vẫn áp dụng.

---

## 4.6 Thực hành tốt

| Nên | Tránh |
|---|---|
| Lambda ngắn, một biểu thức | Lambda dài nhiều dòng, nhiều nhánh |
| Method reference khi rõ hơn | Method reference khó đoán như `this::equals` lồng nhau |
| Lambda không có tác dụng phụ | Sửa biến hoặc collection bên ngoài trong lambda |
| Tách logic phức tạp ra method có tên | Logic nghiệp vụ quan trọng giấu trong lambda ẩn danh |
| Đặt tên biến tham số có nghĩa: `order -> ...` | `x -> ...` khi kiểu không hiển nhiên |
| Interface có sẵn | Tự tạo interface trùng chức năng `Function` |

Lambda khó debug hơn method thường: stack trace có tên như `lambda$main$0`. Logic quan trọng nên nằm trong method có tên để dễ đọc stack trace, đặt breakpoint và viết unit test.

Lambda trong Spring:

```java
@Bean
public CommandLineRunner seed(UserRepository repo) {
    return args -> repo.save(new User("admin"));        // CommandLineRunner là functional interface
}

http.authorizeHttpRequests(auth -> auth
        .requestMatchers("/api/public/**").permitAll()
        .anyRequest().authenticated());                 // cấu hình Security bằng lambda

transactionTemplate.execute(status -> orderService.place(cmd));
```

---

## 4.7 Câu hỏi ôn tập

1. `andThen` và `compose` khác nhau thế nào? Tính `dbl.compose(inc).apply(5)`.
2. Viết `Predicate<User>` chọn người dùng đang hoạt động, đủ 18 tuổi, không phải VIP.
3. Sắp xếp theo thành phố tăng dần, tuổi giảm dần thế nào? Bẫy của `reversed()` là gì?
4. Closure là gì? Cho ví dụ hàm trả về `Predicate`.
5. Vì sao lambda trong `forEach` không ném được `IOException`? Nêu hai cách xử lý.
6. Vì sao logic nghiệp vụ quan trọng nên nằm trong method có tên?
