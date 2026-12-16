# 2. Method generic và giới hạn kiểu

## Mục lục

1. [Method generic](#21-method-generic)
2. [Suy luận kiểu](#22-suy-luận-kiểu)
3. [Giới hạn trên với extends](#23-giới-hạn-trên-với-extends)
4. [Nhiều giới hạn](#24-nhiều-giới-hạn)
5. [Interface generic](#25-interface-generic)
6. [Static factory generic](#26-static-factory-generic)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 Method generic

Method có thể có **tham số kiểu riêng**, khai báo **trước kiểu trả về**:

```java
public static <T> T firstOrDefault(List<T> list, T defaultValue) {
    return list.isEmpty() ? defaultValue : list.get(0);
}

String s = firstOrDefault(List.of("a", "b"), "x");      // T là String
Integer n = firstOrDefault(List.of(), 0);               // T là Integer
```

```java
public static <T> void swap(T[] arr, int i, int j) {
    T tmp = arr[i];
    arr[i] = arr[j];
    arr[j] = tmp;
}

public static <K, V> Map<V, K> invert(Map<K, V> map) {
    Map<V, K> result = new HashMap<>();
    map.forEach((k, v) -> result.put(v, k));
    return result;
}
```

Method generic dùng được trong class **không** generic. Tham số kiểu của method độc lập với tham số kiểu của class.

---

## 2.2 Suy luận kiểu

Trình biên dịch **tự suy ra** tham số kiểu từ đối số và từ kiểu mà kết quả được gán vào:

```java
List<String> empty = Collections.emptyList();       // suy ra T là String từ vế trái
var names = List.of("An", "Bình");                  // suy ra List<String> từ đối số
```

Khi cần, ghi rõ tham số kiểu, gọi là **type witness**:

```java
List<String> e = Collections.<String>emptyList();
```

Hiếm khi cần, thường gặp khi suy luận ra kiểu quá chung:

```java
var list = List.of(1, 2.5);         // List<Number & Comparable<...>>, kiểu phức tạp
List<Number> nums = List.<Number>of(1, 2.5);
```

---

## 2.3 Giới hạn trên với extends

Không có giới hạn, `T` chỉ dùng được method của `Object`:

```java
public static <T> T max(List<T> list) {
    T m = list.get(0);
    for (T x : list) {
        if (x.compareTo(m) > 0) m = x;      // lỗi: T không chắc có compareTo
    }
    return m;
}
```

**Giới hạn trên**, bounded type, buộc `T` phải là kiểu con của một kiểu nào đó:

```java
public static <T extends Comparable<T>> T max(List<T> list) {
    T m = list.get(0);
    for (T x : list) {
        if (x.compareTo(m) > 0) m = x;      // được: T chắc chắn có compareTo
    }
    return m;
}

max(List.of(3, 9, 2));          // 9
max(List.of("b", "a"));         // "b"
max(List.of(new Object()));     // lỗi biên dịch: Object không Comparable
```

Trong generics, từ khóa `extends` dùng cho **cả class lẫn interface**, không có `implements`.

```java
public static <N extends Number> double sum(List<N> list) {
    double s = 0;
    for (N n : list) s += n.doubleValue();      // được: N có doubleValue
    return s;
}
```

Giới hạn cũng dùng được cho class:

```java
public class NumberBox<N extends Number> {
    private final N value;
    public double doubled() { return value.doubleValue() * 2; }
}

NumberBox<Integer> a;       // được
NumberBox<String> b;        // lỗi
```

---

## 2.4 Nhiều giới hạn

Dùng dấu `&` để yêu cầu nhiều giới hạn. Nếu có class, class phải đứng **đầu tiên**:

```java
public static <T extends Number & Comparable<T>> T clamp(T value, T min, T max) {
    if (value.compareTo(min) < 0) return min;
    if (value.compareTo(max) > 0) return max;
    return value;
}

clamp(15, 0, 10);       // 10
```

```java
<T extends Comparable<T> & Number>      // lỗi: class Number phải đứng đầu
```

Chữ ký thật của `Collections.max` trong JDK:

```java
public static <T extends Object & Comparable<? super T>> T max(Collection<? extends T> coll)
```

Trông phức tạp nhưng sau khi học wildcard ở ghi chú 3 sẽ đọc được.

---

## 2.5 Interface generic

```java
public interface Repository<T, ID> {
    Optional<T> findById(ID id);
    List<T> findAll();
    T save(T entity);
    void deleteById(ID id);
}

public class InMemoryRepository<T, ID> implements Repository<T, ID> {
    private final Map<ID, T> store = new HashMap<>();
    private final Function<T, ID> idGetter;

    public InMemoryRepository(Function<T, ID> idGetter) { this.idGetter = idGetter; }

    @Override public Optional<T> findById(ID id) { return Optional.ofNullable(store.get(id)); }
    @Override public List<T> findAll() { return new ArrayList<>(store.values()); }
    @Override public T save(T e) { store.put(idGetter.apply(e), e); return e; }
    @Override public void deleteById(ID id) { store.remove(id); }
}

Repository<User, Long> users = new InMemoryRepository<>(User::getId);
```

Interface generic quen thuộc:

| Interface | Ý nghĩa |
|---|---|
| `Comparable<T>` | So sánh được với một `T` |
| `Comparator<T>` | So sánh hai `T` |
| `Iterable<T>`, `Iterator<T>` | Duyệt các `T` |
| `Function<T, R>` | Nhận `T`, trả `R` |
| `Supplier<T>` | Không nhận gì, trả `T` |

---

## 2.6 Static factory generic

Method `static` không dùng được tham số kiểu của **class**, vì tham số kiểu gắn với từng object. Phải tự khai báo:

```java
public class Box<T> {
    private T value;

    public static T empty() { ... }                 // lỗi: non-static type variable T cannot be referenced from a static context

    public static <T> Box<T> of(T value) {          // đúng: T riêng của method
        return new Box<>(value);
    }

    public static <T> Box<T> empty() {
        return new Box<>(null);
    }
}

Box<String> b = Box.of("hi");
Box<Integer> e = Box.empty();
```

Ví dụ trong JDK: `List.of`, `Optional.of`, `Map.entry`, `Collections.emptyList`, `Comparator.comparing`.

---

## 2.7 Câu hỏi ôn tập

1. Khai báo tham số kiểu của method generic ở đâu?
2. Viết method generic `swap` cho mảng.
3. Type witness là gì? Khi nào cần?
4. Vì sao `<T> T max(List<T>)` không gọi được `compareTo`? Sửa thế nào?
5. Trong generics, giới hạn bằng interface dùng từ khóa gì?
6. Viết khai báo `T` vừa là `Number` vừa `Comparable`. Thứ tự có quan trọng không?
7. Vì sao method `static` không dùng được `T` của class?
