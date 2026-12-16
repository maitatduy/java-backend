# 3. Thao tác kết thúc và Collectors

## Mục lục

1. [Các thao tác kết thúc](#31-các-thao-tác-kết-thúc)
2. [Tìm kiếm và so khớp](#32-tìm-kiếm-và-so-khớp)
3. [reduce](#33-reduce)
4. [toList và collect](#34-tolist-và-collect)
5. [toMap](#35-tomap)
6. [groupingBy và partitioningBy](#36-groupingby-và-partitioningby)
7. [Collector phía sau](#37-collector-phía-sau)
8. [Câu hỏi ôn tập](#38-câu-hỏi-ôn-tập)

---

## 3.1 Các thao tác kết thúc

| Thao tác | Trả về | Ví dụ |
|---|---|---|
| `forEach(Consumer)` | `void` | `stream.forEach(System.out::println)` |
| `count()` | `long` | Số phần tử |
| `min(c)`, `max(c)` | `Optional<T>` | `max(Comparator.comparing(Order::getTotal))` |
| `findFirst()`, `findAny()` | `Optional<T>` | Phần tử đầu tiên |
| `anyMatch`, `allMatch`, `noneMatch` | `boolean` | Có, tất cả, không có phần tử nào thỏa |
| `reduce` | `T` hoặc `Optional<T>` | Gộp thành một giá trị |
| `toList()` | `List<T>` | Java 16 |
| `collect(Collector)` | Tùy collector | `toSet`, `toMap`, `groupingBy` |
| `toArray()` | Mảng | `toArray(String[]::new)` |

Các method có thể không có kết quả, như khi stream rỗng, trả `Optional`. Chi tiết `Optional` học ở phần 22.

---

## 3.2 Tìm kiếm và so khớp

```java
Optional<User> admin = users.stream().filter(User::isAdmin).findFirst();

boolean hasVip = users.stream().anyMatch(u -> u.getTier() == Tier.GOLD);
boolean allPaid = orders.stream().allMatch(Order::isPaid);
boolean noneBanned = users.stream().noneMatch(User::isBanned);

Optional<Order> biggest = orders.stream().max(Comparator.comparing(Order::getTotal));
```

Các thao tác này **ngắt mạch**: dừng ngay khi biết kết quả.

Trường hợp stream **rỗng**:

| Thao tác | Kết quả trên stream rỗng |
|---|---|
| `anyMatch` | `false` |
| `allMatch` | **`true`**, vì không có phần tử nào vi phạm |
| `noneMatch` | `true` |
| `findFirst`, `max` | `Optional.empty()` |

`allMatch` trả `true` trên stream rỗng là bẫy hay gặp: "mọi đơn đã thanh toán" đúng khi không có đơn nào. Kiểm tra rỗng riêng nếu nghiệp vụ cần.

`findAny` có thể trả phần tử bất kỳ, nhanh hơn `findFirst` khi chạy song song.

---

## 3.3 reduce

`reduce` gộp mọi phần tử thành **một** giá trị:

```java
int sum = Stream.of(1, 2, 3, 4).reduce(0, Integer::sum);       // 10
//                                   ^ giá trị khởi đầu, identity

Optional<Integer> s2 = Stream.<Integer>empty().reduce(Integer::sum);   // Optional.empty

BigDecimal total = orders.stream()
        .map(Order::getTotal)
        .reduce(BigDecimal.ZERO, BigDecimal::add);
```

```text
reduce(0, +) trên [1, 2, 3, 4]:
0 + 1 = 1 -> 1 + 2 = 3 -> 3 + 3 = 6 -> 6 + 4 = 10
```

Phép gộp phải có tính **kết hợp**, `(a + b) + c == a + (b + c)`, để chạy song song đúng. Phép trừ không kết hợp, đừng dùng.

Với số, ưu tiên method có sẵn: `mapToInt(...).sum()`, `count()`, `max()`. `reduce` hữu ích với `BigDecimal` hoặc kiểu tự định nghĩa.

---

## 3.4 toList và collect

```java
List<String> a = stream.toList();                           // Java 16, bất biến
List<String> b = stream.collect(Collectors.toList());       // ArrayList trong thực tế, sửa được
Set<String> c = stream.collect(Collectors.toSet());
TreeSet<String> d = stream.collect(Collectors.toCollection(TreeSet::new));
String e = stream.collect(Collectors.joining(", ", "[", "]"));   // "[a, b, c]"
```

| | `stream.toList()` | `Collectors.toList()` |
|---|---|---|
| Sửa được | **Không**, `add` ném `UnsupportedOperationException` | Có, nhưng Javadoc không đảm bảo |
| Chứa `null` | Được | Được |
| Phiên bản | Java 16 | Java 8 |

Khuyên dùng `toList()` cho code mới. Cần list sửa được thì ghi rõ: `collect(Collectors.toCollection(ArrayList::new))`.

---

## 3.5 toMap

```java
Map<Long, User> byId = users.stream()
        .collect(Collectors.toMap(User::getId, Function.identity()));

Map<String, Integer> nameLen = names.stream()
        .collect(Collectors.toMap(n -> n, String::length));
```

**Bẫy**: trùng khóa thì ném exception:

```java
orders.stream().collect(Collectors.toMap(O::customer, O::total));
// IllegalStateException: Duplicate key An (attempted merging values 100 and 30)
```

Truyền hàm gộp ở tham số thứ ba, và loại map ở tham số thứ tư:

```java
Map<String, Integer> totals = orders.stream()
        .collect(Collectors.toMap(O::customer, O::total, Integer::sum, TreeMap::new));
// {An=130, Binh=50, Chi=70}
```

Bẫy thứ hai: `toMap` ném `NullPointerException` nếu **giá trị** là `null`. Trường hợp đó dùng vòng lặp hoặc `groupingBy`.

---

## 3.6 groupingBy và partitioningBy

`groupingBy` chia phần tử thành nhóm theo khóa, giống `GROUP BY` trong SQL:

```java
Map<String, List<Order>> byCustomer = orders.stream()
        .collect(Collectors.groupingBy(Order::getCustomer));

Map<OrderStatus, Long> countByStatus = orders.stream()
        .collect(Collectors.groupingBy(Order::getStatus, Collectors.counting()));

Map<String, Integer> totalByCustomer = orders.stream()
        .collect(Collectors.groupingBy(Order::getCustomer, TreeMap::new,
                                       Collectors.summingInt(Order::getTotal)));
```

`partitioningBy` chia thành **đúng hai** nhóm `true` và `false`:

```java
Map<Boolean, List<Order>> bigOrSmall = orders.stream()
        .collect(Collectors.partitioningBy(o -> o.getTotal() > 60));

Map<Boolean, Long> counts = orders.stream()
        .collect(Collectors.partitioningBy(o -> o.getTotal() > 60, Collectors.counting()));
// {false=2, true=2}
```

`partitioningBy` luôn có đủ hai khóa, kể cả khi một nhóm rỗng. `groupingBy` chỉ có khóa nào xuất hiện.

---

## 3.7 Collector phía sau

Tham số cuối của `groupingBy`, `partitioningBy` là **downstream collector**: xử lý tiếp từng nhóm.

| Collector | Kết quả mỗi nhóm |
|---|---|
| `counting()` | Số phần tử, `Long` |
| `summingInt(f)`, `averagingDouble(f)` | Tổng, trung bình |
| `mapping(f, toSet())` | Biến đổi rồi gom |
| `maxBy(c)`, `minBy(c)` | `Optional` phần tử lớn, nhỏ nhất |
| `toSet()`, `toList()` | Tập hợp, danh sách |
| `joining(", ")` | Chuỗi nối |
| `summarizingInt(f)` | Đếm, tổng, nhỏ, lớn, trung bình |

```java
Map<String, Set<String>> customersByCity = orders.stream()
        .collect(Collectors.groupingBy(O::city, Collectors.mapping(O::customer, Collectors.toSet())));
// {HCM=[Chi, Binh], HN=[An]}

Map<String, Optional<Order>> biggestByCustomer = orders.stream()
        .collect(Collectors.groupingBy(Order::getCustomer,
                 Collectors.maxBy(Comparator.comparing(Order::getTotal))));
```

Pipeline lồng quá ba tầng collector thì khó đọc. Tách thành biến trung gian hoặc method có tên.

---

## 3.8 Câu hỏi ôn tập

1. Kể năm thao tác kết thúc và kiểu trả về.
2. `allMatch` trên stream rỗng trả gì? Vì sao đó là bẫy?
3. Tính tổng tiền `BigDecimal` của danh sách đơn hàng bằng `reduce`.
4. `stream.toList()` và `Collectors.toList()` khác nhau thế nào?
5. `toMap` ném lỗi gì khi trùng khóa? Sửa thế nào?
6. Đếm số đơn theo trạng thái bằng `groupingBy`.
7. `partitioningBy` khác `groupingBy` thế nào?
8. Downstream collector là gì? Cho ví dụ với `mapping`.
