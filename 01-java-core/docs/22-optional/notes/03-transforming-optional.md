# 3. Biến đổi Optional

## Mục lục

1. [map](#31-map)
2. [flatMap](#32-flatmap)
3. [filter](#33-filter)
4. [Nối chuỗi thay cho if lồng nhau](#34-nối-chuỗi-thay-cho-if-lồng-nhau)
5. [Optional và Stream](#35-optional-và-stream)
6. [OptionalInt, OptionalLong, OptionalDouble](#36-optionalint-optionallong-optionaldouble)
7. [Câu hỏi ôn tập](#37-câu-hỏi-ôn-tập)

---

## 3.1 map

`map(Function<T, R>)` biến đổi giá trị **nếu có**, trả `Optional<R>`. Rỗng thì vẫn rỗng, hàm không được gọi:

```java
Optional<String> v = Optional.of("An");
Optional<String> e = Optional.empty();

v.map(String::length);      // Optional[2]
e.map(String::length);      // Optional.empty
```

Nếu hàm trả `null`, kết quả là `Optional.empty`, không phải lỗi:

```java
v.map(s -> (String) null);  // Optional.empty
```

Nhờ vậy `map` nối chuỗi qua các getter có thể trả `null` một cách an toàn.

---

## 3.2 flatMap

Khi hàm biến đổi **đã trả về Optional**, `map` tạo ra Optional lồng nhau:

```java
Optional<User> user = ...;
// User có method Optional<Address> getAddress()

user.map(User::getAddress);         // Optional<Optional<Address>>: khó dùng
user.flatMap(User::getAddress);     // Optional<Address>: đúng
```

```java
v.map(s -> Optional.of(s.length()));        // Optional[Optional[2]]
v.flatMap(s -> Optional.of(s.length()));    // Optional[2]
```

Quy tắc giống stream ở phần 21:

| Hàm trả về | Dùng |
|---|---|
| Giá trị thường hoặc có thể `null` | `map` |
| `Optional` | `flatMap` |

Ví dụ thực tế, các method trả Optional nối nhau:

```java
Optional<String> managerEmail = userRepo.findById(id)
        .flatMap(User::getDepartment)
        .flatMap(Department::getManager)
        .map(User::getEmail);
```

---

## 3.3 filter

`filter(Predicate<T>)` giữ giá trị nếu thỏa điều kiện, không thì trả rỗng:

```java
Optional.of("An").filter(s -> s.startsWith("B"));     // Optional.empty

Optional<User> activeAdmin = repo.findById(id)
        .filter(User::isActive)
        .filter(User::isAdmin);

String code = Optional.ofNullable(input)
        .map(String::strip)
        .filter(Predicate.not(String::isEmpty))
        .orElse("DEFAULT");
```

Ví dụ cuối thay thế cho kiểm tra `input != null && !input.strip().isEmpty()`.

---

## 3.4 Nối chuỗi thay cho if lồng nhau

```java
// trước
String discount = "0%";
User user = repo.findByEmail(email);
if (user != null && user.isActive()) {
    Membership m = user.getMembership();
    if (m != null && m.getTier() != null) {
        discount = m.getTier().getDiscountLabel();
    }
}

// sau
String discount = repo.findByEmail(email)          // Optional<User>
        .filter(User::isActive)
        .map(User::getMembership)                  // getter trả null được
        .map(Membership::getTier)
        .map(Tier::getDiscountLabel)
        .orElse("0%");
```

Đọc từ trên xuống: tìm user, nếu đang hoạt động thì lấy hạng thành viên, lấy nhãn giảm giá, không có ở bất kỳ bước nào thì là `0%`.

Không lạm dụng: chỉ có một bước kiểm tra `null` thì `if` hoặc toán tử ba ngôi có thể rõ hơn.

```java
String name = user != null ? user.getName() : "Khách";     // đơn giản, rõ
String name = Optional.ofNullable(user).map(User::getName).orElse("Khách");     // dài hơn, không cần
```

Tạo Optional chỉ để nối chuỗi rồi lấy giá trị ngay trong cùng một biểu thức là cách dùng gây tranh cãi. Chấp nhận được khi chuỗi dài, tránh khi chỉ có một bước.

---

## 3.5 Optional và Stream

`stream()`, Java 9, biến Optional thành stream 0 hoặc 1 phần tử. Hữu ích để lọc bỏ Optional rỗng trong danh sách:

```java
List<Optional<Integer>> list = List.of(Optional.of(1), Optional.empty(), Optional.of(3));
list.stream().flatMap(Optional::stream).toList();       // [1, 3]

List<User> found = ids.stream()
        .map(repo::findById)              // Stream<Optional<User>>
        .flatMap(Optional::stream)        // Stream<User>, bỏ id không tìm thấy
        .toList();
```

Ngược lại, kết quả `findFirst`, `max`, `reduce` của stream là Optional:

```java
String firstAdmin = users.stream()
        .filter(User::isAdmin)
        .map(User::getName)
        .findFirst()
        .orElse("Không có admin");
```

---

## 3.6 OptionalInt, OptionalLong, OptionalDouble

Bản cho primitive, tránh boxing, trả về từ `IntStream`, `LongStream`, `DoubleStream`:

```java
OptionalInt max = IntStream.of(3, 9, 4).max();
max.getAsInt();                     // 9
max.orElse(0);

OptionalDouble avg = users.stream().mapToInt(User::getAge).average();
double a = avg.orElse(0.0);
```

| | `Optional<T>` | `OptionalInt` |
|---|---|---|
| Lấy giá trị | `get`, `orElseThrow` | `getAsInt`, `orElseThrow` |
| `map`, `flatMap`, `filter` | Có | **Không** |
| Dùng khi | Hầu hết trường hợp | Kết quả từ `IntStream` |

Không có `map` nên `OptionalInt` chỉ dùng để lấy giá trị cuối cùng, không nối chuỗi được.

---

## 3.7 Câu hỏi ôn tập

1. `map` trên Optional rỗng làm gì? Hàm trong `map` trả `null` thì sao?
2. Khi nào dùng `flatMap` thay cho `map`?
3. Viết đoạn lấy email của quản lý phòng ban của user, mỗi getter trả Optional.
4. Chuẩn hóa chuỗi input: bỏ khoảng trắng, rỗng thì dùng `"DEFAULT"`, viết bằng Optional.
5. Khi nào `if` rõ hơn Optional?
6. Lọc bỏ Optional rỗng khỏi `Stream<Optional<T>>` thế nào?
7. `OptionalInt` thiếu những method nào so với `Optional<T>`?
