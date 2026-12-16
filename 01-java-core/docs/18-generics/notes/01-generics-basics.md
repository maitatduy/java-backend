# 1. Cơ bản về generics

## Mục lục

1. [Vì sao cần generics](#11-vì-sao-cần-generics)
2. [Class generic](#12-class-generic)
3. [Quy ước tên tham số kiểu](#13-quy-ước-tên-tham-số-kiểu)
4. [Diamond và var](#14-diamond-và-var)
5. [Nhiều tham số kiểu](#15-nhiều-tham-số-kiểu)
6. [Kế thừa class generic](#16-kế-thừa-class-generic)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Vì sao cần generics

Trước Java 5, collection chứa `Object`:

```java
List names = new ArrayList();
names.add("An");
names.add(42);                      // không ai ngăn

String first = (String) names.get(0);   // phải ép kiểu
String second = (String) names.get(1);  // ClassCastException lúc chạy
```

Vấn đề:

- Phải **ép kiểu** khắp nơi.
- Lỗi sai kiểu chỉ phát hiện **lúc chạy**, có khi rất lâu sau chỗ gây lỗi.

**Generics**, từ Java 5, cho phép **tham số hóa kiểu**:

```java
List<String> names = new ArrayList<>();
names.add("An");
names.add(42);                      // lỗi biên dịch: int cannot be converted to String
String first = names.get(0);        // không cần ép kiểu
```

| Lợi ích | Giải thích |
|---|---|
| An toàn kiểu lúc biên dịch | Lỗi phát hiện sớm, ngay khi gõ code |
| Không cần ép kiểu | Code gọn, dễ đọc |
| Dùng lại code | Một class `Box<T>` dùng cho mọi kiểu |
| Tài liệu tự thân | `Map<Long, User>` nói rõ chứa gì |

---

## 1.2 Class generic

Khai báo **tham số kiểu** trong dấu ngoặc nhọn sau tên class:

```java
public class Box<T> {
    private T value;

    public Box(T value) { this.value = value; }

    public T get() { return value; }
    public void set(T value) { this.value = value; }

    public boolean isEmpty() { return value == null; }
}

Box<String> s = new Box<>("Xin chào");
String text = s.get();              // không cần ép kiểu

Box<Integer> n = new Box<>(42);
int x = n.get();                    // unboxing tự động

s.set(10);                          // lỗi biên dịch
```

`T` là **biến kiểu**: khi tạo `Box<String>`, mọi chỗ ghi `T` được hiểu là `String`.

Tham số kiểu phải là **kiểu tham chiếu**: `Box<int>` là lỗi, dùng `Box<Integer>`.

Ví dụ thực tế: kết quả trả về của API

```java
public class ApiResponse<T> {
    private final boolean success;
    private final T data;
    private final String message;

    public static <T> ApiResponse<T> ok(T data) {
        return new ApiResponse<>(true, data, null);
    }
    public static <T> ApiResponse<T> error(String message) {
        return new ApiResponse<>(false, null, message);
    }
    ...
}

ApiResponse<UserDto> r1 = ApiResponse.ok(user);
ApiResponse<List<OrderDto>> r2 = ApiResponse.ok(orders);
```

---

## 1.3 Quy ước tên tham số kiểu

Tên tham số kiểu là **một chữ cái in hoa**:

| Tên | Ý nghĩa | Ví dụ |
|---|---|---|
| `T` | Type, kiểu chung | `Box<T>`, `Optional<T>` |
| `E` | Element, phần tử collection | `List<E>`, `Set<E>` |
| `K`, `V` | Key, Value | `Map<K, V>` |
| `R` | Return, kiểu trả về | `Function<T, R>` |
| `N` | Number | |
| `S`, `U` | Kiểu thứ hai, thứ ba | `BiFunction<T, U, R>` |

Dùng một chữ cái để phân biệt rõ với tên class thật. Đọc `List<E>` biết ngay `E` là biến kiểu, không phải class tên `E`.

---

## 1.4 Diamond và var

Từ Java 7, toán tử **diamond** `<>` để trình biên dịch tự suy ra kiểu ở vế phải:

```java
Map<String, List<Integer>> scores = new HashMap<String, List<Integer>>();   // Java 6
Map<String, List<Integer>> scores = new HashMap<>();                        // Java 7 trở đi
```

Kết hợp với `var`, phải ghi kiểu ở vế phải vì `var` không có gì để suy:

```java
var scores = new HashMap<String, List<Integer>>();      // đúng
var list = new ArrayList<>();                           // được, nhưng là ArrayList<Object>
```

Quên `<>` sẽ tạo **raw type**, mất an toàn kiểu:

```java
List<String> names = new ArrayList();       // cảnh báo unchecked, raw type
```

---

## 1.5 Nhiều tham số kiểu

```java
public class Pair<A, B> {
    private final A first;
    private final B second;

    public Pair(A first, B second) {
        this.first = first;
        this.second = second;
    }

    public A getFirst() { return first; }
    public B getSecond() { return second; }
}

Pair<String, Integer> p = new Pair<>("An", 20);
String name = p.getFirst();
int age = p.getSecond();
```

Với record, phần 17, viết gọn hơn:

```java
public record Pair<A, B>(A first, B second) { }
```

Tham số kiểu có thể lồng nhau:

```java
Map<String, List<Pair<LocalDate, BigDecimal>>> history;
```

Nếu kiểu lồng quá sâu, đó là dấu hiệu nên tạo class hoặc record có tên rõ nghĩa.

---

## 1.6 Kế thừa class generic

Class con có thể **cố định** hoặc **giữ** tham số kiểu:

```java
class Repository<T, ID> {
    T findById(ID id) { ... }
    void save(T entity) { ... }
}

class UserRepository extends Repository<User, Long> { }        // cố định kiểu

class CachedRepository<T, ID> extends Repository<T, ID> { }    // giữ tham số

UserRepository repo = new UserRepository();
User u = repo.findById(1L);         // trả về User, không phải T
```

Đây chính là cách Spring Data hoạt động:

```java
public interface UserRepository extends JpaRepository<User, Long> { }
```

`JpaRepository<T, ID>` đã định nghĩa `findById`, `save`, `findAll`. Khi bạn cố định `T = User`, `ID = Long`, mọi method đó tự có đúng kiểu cho `User`.

---

## 1.7 Câu hỏi ôn tập

1. Collection trước Java 5 có những vấn đề gì?
2. Nêu bốn lợi ích của generics.
3. Viết class `Box<T>` với `get` và `set`.
4. Vì sao `Box<int>` không hợp lệ?
5. `T`, `E`, `K`, `V`, `R` thường mang ý nghĩa gì?
6. Diamond là gì? Kết hợp với `var` thế nào?
7. `UserRepository extends JpaRepository<User, Long>` có nghĩa là gì?
