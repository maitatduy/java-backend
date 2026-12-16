# 5. Thực hành

## Mục lục

1. [Cấu trúc code gợi ý](#51-cấu-trúc-code-gợi-ý)
2. [Nội dung từng file](#52-nội-dung-từng-file)
3. [Lỗi thường gặp](#53-lỗi-thường-gặp)
4. [Thử nhanh với jshell](#54-thử-nhanh-với-jshell)
5. [Bài tập](#55-bài-tập)
6. [Tự kiểm tra](#56-tự-kiểm-tra)

---

## 5.1 Cấu trúc code gợi ý

Đặt code của phần này trong package `com.backend.javacore.generics`, chia thành hai package con:

```text
src/main/java/com/backend/javacore/
├── ...
├── enumsrecords/
└── generics/
    ├── theory/
    │   ├── GenericClasses.java
    │   ├── GenericMethods.java
    │   ├── BoundedTypes.java
    │   ├── Wildcards.java
    │   └── TypeErasure.java
    └── exercises/
        ├── Ex01Box.java
        ├── Ex02Pair.java
        ├── Ex03GenericStack.java
        ├── Ex04ArrayUtils.java
        ├── Ex05MinMax.java
        ├── Ex06SumNumbers.java
        ├── Ex07CopyPecs.java
        ├── Ex08Repository.java
        ├── Ex09Cache.java
        └── Ex10FindBug.java
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `GenericClasses.java` | Ghi chú 1 | `Box<T>`, `Pair<A, B>`, diamond, lỗi khi thêm sai kiểu, `ApiResponse<T>` |
| `GenericMethods.java` | Ghi chú 2 | `swap`, `firstOrDefault`, `invert`, suy luận kiểu và type witness |
| `BoundedTypes.java` | Ghi chú 2 | `max` với `T extends Comparable<T>`, `sum` với `N extends Number`, nhiều giới hạn |
| `Wildcards.java` | Ghi chú 3 | Lỗi `List<Number> = List<Integer>`, `printAll(List<?>)`, `? extends`, `? super`, `ArrayStoreException` của mảng |
| `TypeErasure.java` | Ghi chú 4 | `getClass` bằng nhau, raw type gây `ClassCastException`, `Supplier<T>` thay `new T()` |

---

## 5.3 Lỗi thường gặp

| Lỗi | Nguyên nhân | Cách sửa |
|---|---|---|
| `unexpected type; required: reference, found: int` | `List<int>` | `List<Integer>` |
| `incompatible types: List<Integer> cannot be converted to List<Number>` | Generics bất biến | `List<? extends Number>` |
| `cannot find symbol: method compareTo` trên `T` | `T` không có giới hạn | `T extends Comparable<T>` |
| `incompatible types: int cannot be converted to CAP#1` | Thêm vào list `? extends`, là producer | Dùng `? super` hoặc `T` |
| `unexpected type` khi `new T()` | Type erasure | Truyền `Supplier<T>` |
| `generic array creation` | `new T[n]` hoặc `new List<String>[n]` | Dùng `List` |
| `Object cannot be safely cast to List<String>` | `x instanceof List<String>` | `x instanceof List<?>` |
| `non-static type variable T cannot be referenced from a static context` | Dùng `T` của class trong method `static` | Khai báo `<T>` riêng cho method |
| `name clash: ... have the same erasure` | Overload chỉ khác tham số kiểu | Đổi tên method |
| `uses unchecked or unsafe operations` | Raw type, ép kiểu generic | Thêm tham số kiểu, `@SuppressWarnings` phạm vi nhỏ |

---

## 5.4 Thử nhanh với jshell

Mở `jshell` rồi đoán kết quả trước khi chạy:

```text
jshell> class Box<T> { T v; Box(T v) { this.v = v; } T get() { return v; } }
jshell> var b = new Box<>("hi")
jshell> b.get().length()
jshell> <T extends Comparable<T>> T max(java.util.List<T> l) { T m = l.get(0); for (T x : l) if (x.compareTo(m) > 0) m = x; return m; }
jshell> max(java.util.List.of(3, 9, 2))
jshell> max(java.util.List.of("b", "a"))
jshell> double sum(java.util.List<? extends Number> l) { double s = 0; for (Number n : l) s += n.doubleValue(); return s; }
jshell> sum(java.util.List.of(1, 2.5, 3L))
jshell> java.util.List<Number> nums = new java.util.ArrayList<Integer>()
jshell> new java.util.ArrayList<String>().getClass() == new java.util.ArrayList<Integer>().getClass()
jshell> Object[] arr = new Integer[1]
jshell> arr[0] = "s"
```

`List<Number> nums = new ArrayList<Integer>()` báo lỗi biên dịch, còn `arr[0] = "s"` báo `ArrayStoreException` lúc chạy.

---

## 5.5 Bài tập

1. **Box**: class `Box<T>` với `get`, `set`, `isEmpty`, `map(Function<T, R>)` trả về `Box<R>`.

2. **Pair**: record `Pair<A, B>` với method `swap()` trả về `Pair<B, A>`. Method `static` tạo `Pair` từ `Map.Entry`.

3. **Stack generic**: `GenericStack<E>` dùng `ArrayList` bên trong, có `push`, `pop`, `peek`, `isEmpty`. `pop` trên stack rỗng ném exception.

4. **Tiện ích mảng**: method generic `swap`, `reverse`, `contains`, `indexOf` cho mảng `T[]`.

5. **Min và max**: method `minMax(List<T>)` trả về `Pair<T, T>` với `T extends Comparable<? super T>`. Thử với `Integer`, `String`, `LocalDate`.

6. **Tổng số**: method `sum(Collection<? extends Number>)` dùng cho `List<Integer>`, `Set<Double>`, `List<BigDecimal>`. Giải thích vì sao `BigDecimal` có thể mất độ chính xác qua `doubleValue`.

7. **Sao chép PECS**: tự viết `copy(List<? super T> dest, List<? extends T> src)`. Thử sao chép `List<Integer>` vào `List<Number>` và `List<Object>`.

8. **Repository generic**: interface `Repository<T, ID>` và `InMemoryRepository<T, ID>`. Dùng cho `User` với id `Long` và `Product` với id `String`.

9. **Cache có hạn**: `LruCache<K, V>` giữ tối đa `n` phần tử, xóa phần tử ít dùng nhất. Gợi ý: kế thừa `LinkedHashMap` với `accessOrder` là `true`.

10. **Tìm bug**: đoạn code sau có năm chỗ sai, hãy tìm và sửa:

```java
public class Container<T> {
    private T[] items = new T[10];
    private static T last;

    public T create() { return new T(); }

    public static double total(List<Number> nums) { ... }

    public void addAll(List<? extends T> src) {
        src.add(items[0]);
    }
}

List raw = new ArrayList();
total(List.of(1, 2, 3));
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Vì sao cần generics, class generic, quy ước tên tham số kiểu.
- Diamond, nhiều tham số kiểu, kế thừa class generic.
- Method generic, suy luận kiểu, method `static` generic.
- Giới hạn trên `extends`, nhiều giới hạn với `&`.
- Generics bất biến, wildcard `?`, `? extends`, `? super`.
- Quy tắc PECS và chữ ký `Collections.copy`.
- Mảng hiệp biến khác generics thế nào.
- Type erasure, raw type, những việc không làm được.
- Cảnh báo unchecked và type token.
