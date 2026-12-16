# 4. Type erasure và giới hạn

## Mục lục

1. [Type erasure là gì](#41-type-erasure-là-gì)
2. [Raw type](#42-raw-type)
3. [Những việc không làm được](#43-những-việc-không-làm-được)
4. [Cảnh báo unchecked](#44-cảnh-báo-unchecked)
5. [Lấy lại thông tin kiểu](#45-lấy-lại-thông-tin-kiểu)
6. [Thực hành tốt](#46-thực-hành-tốt)
7. [Câu hỏi ôn tập](#47-câu-hỏi-ôn-tập)

---

## 4.1 Type erasure là gì

Generics chỉ tồn tại **lúc biên dịch**. Sau khi kiểm tra kiểu xong, trình biên dịch **xóa** thông tin tham số kiểu, gọi là **type erasure**:

```java
// code bạn viết
List<String> names = new ArrayList<>();
names.add("An");
String s = names.get(0);

// bytecode thực chất tương đương
List names = new ArrayList();
names.add("An");
String s = (String) names.get(0);       // trình biên dịch tự chèn ép kiểu
```

Quy tắc xóa:

| Khai báo | Sau khi xóa |
|---|---|
| `T` | `Object` |
| `T extends Number` | `Number` |
| `T extends Comparable<T>` | `Comparable` |
| `List<String>` | `List` |

Hệ quả: lúc chạy, `List<String>` và `List<Integer>` là **cùng một class**:

```java
new ArrayList<String>().getClass() == new ArrayList<Integer>().getClass()   // true
```

Vì sao Java làm vậy: để code generics từ Java 5 **tương thích ngược** với code và thư viện cũ viết trước đó.

---

## 4.2 Raw type

**Raw type** là kiểu generic dùng **không có** tham số kiểu: `List` thay vì `List<String>`.

```java
List raw = new ArrayList<String>();
raw.add(5);                         // chỉ cảnh báo, không lỗi
List<String> strings = raw;         // chỉ cảnh báo
String s = strings.get(0);          // ClassCastException lúc chạy
```

Raw type **tắt** toàn bộ kiểm tra kiểu. Chỉ tồn tại để tương thích code cũ.

Quy tắc: **không bao giờ dùng raw type** trong code mới. Cần list kiểu bất kỳ thì dùng `List<?>`, cần chứa mọi object thì dùng `List<Object>`.

---

## 4.3 Những việc không làm được

Vì kiểu bị xóa lúc chạy, các thao tác sau bị cấm:

| Không được | Ví dụ lỗi | Cách khác |
|---|---|---|
| Dùng primitive | `List<int>` | `List<Integer>`, hoặc `IntStream`, `int[]` |
| Tạo object `T` | `new T()` | Truyền `Supplier<T>` hoặc `Class<T>` |
| Tạo mảng `T` | `new T[10]` | `List<T>`, hoặc `(T[]) new Object[10]` có cảnh báo |
| `instanceof` kiểu generic | `x instanceof List<String>` | `x instanceof List<?>` |
| Field `static` kiểu `T` | `static T cache;` | Không có cách, `T` gắn với object |
| Overload chỉ khác tham số kiểu | `f(List<String>)` và `f(List<Integer>)` | Đặt tên method khác |
| Class generic kế thừa `Throwable` | `class MyEx<T> extends Exception` | Không generic |

```java
public class Factory<T> {
    private final Supplier<T> creator;
    public Factory(Supplier<T> creator) { this.creator = creator; }
    public T create() { return creator.get(); }     // thay cho new T()
}

Factory<StringBuilder> f = new Factory<>(StringBuilder::new);
```

Overload bị cấm vì sau khi xóa, hai method có cùng chữ ký:

```text
name clash: f(List<Integer>) and f(List<String>) have the same erasure
```

---

## 4.4 Cảnh báo unchecked

Khi trình biên dịch không đảm bảo được an toàn kiểu, nó **cảnh báo** `unchecked`:

```java
List<String> list = new ArrayList();            // unchecked conversion
T[] arr = (T[]) new Object[size];               // unchecked cast
```

```text
Note: Main.java uses unchecked or unsafe operations.
Note: Recompile with -Xlint:unchecked for details.
```

Cách xử lý:

1. Sửa code để hết cảnh báo, thường là thêm tham số kiểu còn thiếu.
2. Nếu **chắc chắn** an toàn, dùng `@SuppressWarnings("unchecked")` ở **phạm vi nhỏ nhất** và ghi chú lý do:

```java
public class Stack<E> {
    private E[] elements;

    @SuppressWarnings("unchecked")      // an toàn: mảng chỉ chứa E do push đưa vào
    public Stack(int capacity) {
        elements = (E[]) new Object[capacity];
    }
}
```

Không bao giờ đặt `@SuppressWarnings` cho cả class để "cho sạch": nó sẽ che mất cảnh báo thật.

**Heap pollution**: biến kiểu `List<String>` thực chất trỏ tới list chứa phần tử không phải `String`. Lỗi chỉ lộ ra ở chỗ đọc, có khi rất xa chỗ gây ra.

---

## 4.5 Lấy lại thông tin kiểu

Khi cần biết kiểu lúc chạy, truyền `Class<T>`, gọi là **type token**:

```java
public <T> T fromJson(String json, Class<T> type) {
    return objectMapper.readValue(json, type);
}

User u = fromJson(text, User.class);
```

Với kiểu lồng như `List<User>`, `List<User>.class` không tồn tại. Jackson và Spring dùng mẹo **super type token**, tạo class con ẩn danh để giữ thông tin kiểu:

```java
List<User> users = mapper.readValue(json, new TypeReference<List<User>>() { });

ResponseEntity<List<User>> r = restTemplate.exchange(
        url, HttpMethod.GET, null, new ParameterizedTypeReference<List<User>>() { });
```

Dấu `{ }` cuối cùng tạo class con ẩn danh. Thông tin kiểu của **class cha** được lưu lại trong bytecode, nên đọc lại được lúc chạy dù đã bị xóa ở các chỗ khác.

---

## 4.6 Thực hành tốt

| Nên | Tránh |
|---|---|
| Luôn ghi tham số kiểu hoặc dùng `<>` | Raw type |
| Ưu tiên `List<T>` hơn `T[]` | Mảng generic |
| Wildcard cho tham số method theo PECS | Wildcard ở kiểu trả về |
| Method generic thay cho ép kiểu | Ép kiểu thủ công từ `Object` |
| `@SuppressWarnings` phạm vi nhỏ, có lý do | Tắt cảnh báo cả class |
| Kiểu lồng sâu thì tạo record có tên | `Map<String, List<Map<Long, Pair<...>>>>` |

Generics trong code backend hằng ngày:

```java
ResponseEntity<ApiResponse<Page<OrderDto>>>
JpaRepository<Order, Long>
Optional<User>
Map<String, List<String>>
CompletableFuture<PaymentResult>
```

Hiểu generics giúp đọc được chữ ký method của Spring và thư viện mà không bị rối.

---

## 4.7 Câu hỏi ôn tập

1. Type erasure là gì? Vì sao Java chọn cách này?
2. `new ArrayList<String>().getClass() == new ArrayList<Integer>().getClass()` trả về gì?
3. Raw type là gì? Vì sao nguy hiểm?
4. Kể năm việc không làm được với generics do type erasure.
5. Thay `new T()` bằng cách nào?
6. Vì sao không overload được `f(List<String>)` và `f(List<Integer>)`?
7. Dùng `@SuppressWarnings("unchecked")` thế nào cho đúng?
8. `new TypeReference<List<User>>() { }` giải quyết vấn đề gì?
