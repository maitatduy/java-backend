# 3. Wildcard

## Mục lục

1. [Generics là bất biến](#31-generics-là-bất-biến)
2. [Wildcard không giới hạn](#32-wildcard-không-giới-hạn)
3. [Wildcard giới hạn trên](#33-wildcard-giới-hạn-trên)
4. [Wildcard giới hạn dưới](#34-wildcard-giới-hạn-dưới)
5. [Quy tắc PECS](#35-quy-tắc-pecs)
6. [So sánh với mảng](#36-so-sánh-với-mảng)
7. [Câu hỏi ôn tập](#37-câu-hỏi-ôn-tập)

---

## 3.1 Generics là bất biến

`Integer` là kiểu con của `Number`, nhưng `List<Integer>` **không phải** kiểu con của `List<Number>`:

```java
List<Integer> ints = new ArrayList<>();
List<Number> nums = ints;           // lỗi: incompatible types
```

Vì sao Java cấm? Nếu cho phép:

```java
List<Integer> ints = new ArrayList<>();
List<Number> nums = ints;           // giả sử được
nums.add(3.14);                     // hợp lệ với List<Number>
Integer x = ints.get(0);            // nhưng phần tử là Double: hỏng!
```

Tính chất này gọi là **bất biến**, invariance: `List<A>` và `List<B>` không có quan hệ kế thừa, dù `A` và `B` có.

Hệ quả khó chịu:

```java
static double sum(List<Number> list) { ... }

sum(List.of(1, 2, 3));      // lỗi: List<Integer> không phải List<Number>
```

**Wildcard** `?` giải quyết vấn đề này.

---

## 3.2 Wildcard không giới hạn

`List<?>` nghĩa là "list của **một kiểu nào đó** mà ta không biết":

```java
static void printAll(List<?> list) {
    for (Object o : list) {         // đọc ra là Object
        System.out.println(o);
    }
}

printAll(List.of(1, 2));
printAll(List.of("a", "b"));
```

Với `List<?>`:

| Thao tác | Được không |
|---|---|
| Đọc phần tử | Được, kiểu `Object` |
| Thêm phần tử | **Không**, trừ `null` |
| `size()`, `isEmpty()`, `clear()` | Được |

Dùng khi method không quan tâm kiểu phần tử.

`List<?>` khác `List<Object>`: `List<Object>` chỉ nhận đúng `List<Object>`, còn `List<?>` nhận list của bất kỳ kiểu nào.

---

## 3.3 Wildcard giới hạn trên

`List<? extends Number>` nghĩa là "list của `Number` **hoặc kiểu con** của `Number`":

```java
static double sum(List<? extends Number> list) {
    double s = 0;
    for (Number n : list) {         // đọc ra chắc chắn là Number
        s += n.doubleValue();
    }
    return s;
}

sum(List.of(1, 2, 3));              // List<Integer>: được
sum(List.of(1.5, 2.5));             // List<Double>: được
sum(List.of(1, 2.5, 3L));           // 6.5
```

Với `? extends Number`:

- **Đọc** được, kiểu `Number`.
- **Không thêm** được: list thật có thể là `List<Integer>` hoặc `List<Double>`, trình biên dịch không biết thêm gì là an toàn.

```java
static void bad(List<? extends Number> list) {
    list.add(1);        // lỗi biên dịch
}
```

---

## 3.4 Wildcard giới hạn dưới

`List<? super Integer>` nghĩa là "list của `Integer` **hoặc kiểu cha** của `Integer`", như `List<Integer>`, `List<Number>`, `List<Object>`:

```java
static void fillNumbers(List<? super Integer> list) {
    for (int i = 1; i <= 3; i++) {
        list.add(i);                // thêm Integer: luôn an toàn
    }
}

List<Number> nums = new ArrayList<>();
fillNumbers(nums);                  // [1, 2, 3]

List<Object> objs = new ArrayList<>();
fillNumbers(objs);                  // [1, 2, 3]
```

Với `? super Integer`:

- **Thêm** được `Integer`: list nào trong các khả năng cũng chứa được `Integer`.
- **Đọc** ra chỉ là `Object`: không biết list thật là `Number` hay `Object`.

---

## 3.5 Quy tắc PECS

**PECS**: **P**roducer **E**xtends, **C**onsumer **S**uper.

| Vai trò của tham số | Dùng | Ví dụ |
|---|---|---|
| **Cung cấp** dữ liệu cho method đọc | `? extends T` | Nguồn để sao chép, list để tính tổng |
| **Nhận** dữ liệu do method ghi vào | `? super T` | Đích để sao chép, nơi đổ kết quả |
| Vừa đọc vừa ghi | `T`, không wildcard | |
| Không quan tâm kiểu | `?` | |

Ví dụ kinh điển trong JDK, `Collections.copy`:

```java
public static <T> void copy(List<? super T> dest, List<? extends T> src)
```

- `src` **cung cấp** `T` nên là `? extends T`.
- `dest` **nhận** `T` nên là `? super T`.

```java
List<Integer> src = List.of(1, 2, 3);
List<Number> dest = new ArrayList<>(Arrays.asList(0, 0, 0));
Collections.copy(dest, src);        // được nhờ wildcard
```

`Comparator` là consumer, vì nó nhận `T` để so sánh:

```java
public static <T> void sort(List<T> list, Comparator<? super T> c)
```

Nhờ vậy `Comparator<Object>` hoặc `Comparator<Animal>` sắp xếp được `List<Dog>`.

Lưu ý: wildcard dùng cho **tham số method**. **Kiểu trả về** không nên dùng wildcard, vì bắt bên gọi phải xử lý kiểu khó dùng.

---

## 3.6 So sánh với mảng

Mảng trong Java là **hiệp biến**, covariant: `Integer[]` **là** kiểu con của `Object[]`. Điều này gây lỗi lúc chạy:

```java
Integer[] ints = {1, 2, 3};
Object[] objs = ints;               // biên dịch được
objs[0] = "hello";                  // ArrayStoreException lúc chạy
```

Generics chọn bất biến để bắt lỗi này **lúc biên dịch**:

```java
List<Integer> ints = new ArrayList<>();
List<Object> objs = ints;           // lỗi biên dịch ngay
```

| | Mảng | Generics |
|---|---|---|
| Quan hệ kiểu | Hiệp biến | Bất biến, trừ khi dùng wildcard |
| Lỗi sai kiểu phát hiện | Lúc chạy, `ArrayStoreException` | Lúc biên dịch |
| Biết kiểu phần tử lúc chạy | Có | Không, do type erasure |

Đây là lý do Effective Java khuyên **ưu tiên `List` hơn mảng**.

---

## 3.7 Câu hỏi ôn tập

1. `List<Integer>` có phải kiểu con của `List<Number>` không? Vì sao Java cấm?
2. `List<?>` khác `List<Object>` thế nào?
3. Với `List<? extends Number>`, đọc và thêm phần tử được không?
4. Với `List<? super Integer>`, đọc và thêm phần tử được không?
5. PECS là gì? Giải thích chữ ký của `Collections.copy`.
6. Vì sao tham số `Comparator` trong `sort` là `? super T`?
7. Mảng hiệp biến gây lỗi gì? Generics tránh lỗi đó thế nào?
