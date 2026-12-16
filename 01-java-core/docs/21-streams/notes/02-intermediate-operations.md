# 2. Thao tác trung gian

## Mục lục

1. [filter](#21-filter)
2. [map](#22-map)
3. [flatMap](#23-flatmap)
4. [distinct và sorted](#24-distinct-và-sorted)
5. [limit, skip, takeWhile, dropWhile](#25-limit-skip-takewhile-dropwhile)
6. [peek](#26-peek)
7. [Bảng tổng hợp](#27-bảng-tổng-hợp)
8. [Câu hỏi ôn tập](#28-câu-hỏi-ôn-tập)

---

## 2.1 filter

`filter(Predicate<T>)` giữ lại phần tử thỏa điều kiện:

```java
users.stream().filter(User::isActive)
orders.stream().filter(o -> o.getTotal().compareTo(MIN) >= 0)
names.stream().filter(Predicate.not(String::isBlank))
```

Nhiều `filter` nối nhau tương đương một `filter` với `&&`. Chọn cách nào dễ đọc hơn, hiệu năng gần như không khác.

---

## 2.2 map

`map(Function<T, R>)` biến **mỗi** phần tử thành **một** phần tử khác, có thể khác kiểu:

```java
users.stream().map(User::getEmail)              // Stream<User> -> Stream<String>
names.stream().map(String::toUpperCase)         // Stream<String> -> Stream<String>
orders.stream().map(OrderMapper::toDto)         // entity -> DTO, rất hay gặp
```

Biến sang stream primitive để tính toán không boxing:

```java
orders.stream().mapToInt(Order::getQuantity).sum();
users.stream().mapToDouble(User::getScore).average();
```

---

## 2.3 flatMap

`flatMap(Function<T, Stream<R>>)` biến **mỗi** phần tử thành **một stream**, rồi **trải phẳng** tất cả thành một stream:

```text
map:      [ [1, 2], [3] ]  ->  Stream< List<Integer> >      2 phần tử
flatMap:  [ [1, 2], [3] ]  ->  Stream< Integer >  [1, 2, 3]  3 phần tử
```

```java
List<List<Integer>> nested = List.of(List.of(1, 2), List.of(3));
nested.stream().flatMap(List::stream).toList();         // [1, 2, 3]

// mọi sản phẩm trong mọi đơn hàng
List<Item> items = orders.stream()
        .flatMap(o -> o.getItems().stream())
        .toList();

// mọi từ trong các dòng
lines.stream()
     .flatMap(line -> Arrays.stream(line.split("\\s+")))
     .distinct()
     .toList();
```

Dấu hiệu cần `flatMap`: kết quả `map` là `Stream<List<X>>` hoặc `Stream<Stream<X>>` trong khi bạn muốn `Stream<X>`.

---

## 2.4 distinct và sorted

```java
Stream.of(5, 3, 5, 1).distinct()            // [5, 3, 1], dựa vào equals và hashCode
Stream.of("b", "a").sorted()                // [a, b], thứ tự tự nhiên
Stream.of("b", "a").sorted(Comparator.reverseOrder())
users.stream().sorted(Comparator.comparing(User::getAge).thenComparing(User::getName))
```

| Thao tác | Lưu ý |
|---|---|
| `distinct` | Cần `equals`, `hashCode` đúng như bài 19. Giữ phần tử xuất hiện đầu tiên |
| `sorted()` | Phần tử phải `Comparable`, nếu không ném `ClassCastException` |
| `sorted` | Thao tác **có trạng thái**: phải đọc hết dữ liệu, tốn bộ nhớ, không dùng với stream vô hạn |

---

## 2.5 limit, skip, takeWhile, dropWhile

```java
Stream.of(5, 3, 5, 1).distinct().sorted().skip(1)   // [3, 5]
users.stream().sorted(byScore.reversed()).limit(10)   // top 10

Stream.of(1, 2, 3, 4, 1).takeWhile(x -> x < 3)      // [1, 2]: lấy tới khi điều kiện sai
Stream.of(1, 2, 3, 4, 1).dropWhile(x -> x < 3)      // [3, 4, 1]: bỏ tới khi điều kiện sai
```

`takeWhile` khác `filter`: `takeWhile` **dừng hẳn** ở phần tử đầu tiên không thỏa, phần tử `1` cuối cùng không được lấy. Hữu ích với dữ liệu đã sắp xếp.

Phân trang trong bộ nhớ:

```java
int page = 2, size = 20;
list.stream().skip((long) (page - 1) * size).limit(size).toList();
```

Phân trang dữ liệu thật nên làm ở database bằng `LIMIT`, `OFFSET`, học ở phần Spring Data.

---

## 2.6 peek

`peek(Consumer<T>)` nhìn từng phần tử đi qua mà không đổi gì. Chủ yếu dùng để **debug**:

```java
orders.stream()
      .filter(Order::isPaid)
      .peek(o -> log.debug("sau filter: {}", o.getId()))
      .map(OrderMapper::toDto)
      .toList();
```

Không dùng `peek` để sửa dữ liệu hay làm logic nghiệp vụ: stream có thể bỏ qua `peek` khi tối ưu. Ví dụ từ Java 9, `list.stream().peek(...).count()` có thể không chạy `peek` vì `count` tính được ngay từ kích thước list.

---

## 2.7 Bảng tổng hợp

| Thao tác | Nhận | Ý nghĩa | Có trạng thái |
|---|---|---|---|
| `filter` | `Predicate` | Giữ phần tử thỏa | Không |
| `map` | `Function` | Một thành một | Không |
| `flatMap` | `Function` trả `Stream` | Một thành nhiều, trải phẳng | Không |
| `mapToInt`, `mapToObj` | Hàm tương ứng | Đổi giữa stream object và primitive | Không |
| `distinct` | | Bỏ trùng | Có |
| `sorted` | `Comparator` hoặc không | Sắp xếp | Có |
| `limit`, `skip` | `long` | Cắt | Có, nhẹ |
| `takeWhile`, `dropWhile` | `Predicate` | Cắt theo điều kiện | Không |
| `peek` | `Consumer` | Nhìn, để debug | Không |
| `boxed` | | `IntStream` thành `Stream<Integer>` | Không |

---

## 2.8 Câu hỏi ôn tập

1. `filter` và `map` nhận functional interface nào?
2. `map` và `flatMap` khác nhau thế nào? Lấy mọi `Item` từ `List<Order>` thế nào?
3. `distinct` dựa vào method nào của phần tử?
4. Vì sao `sorted` không dùng được với stream vô hạn?
5. `takeWhile` và `filter` khác nhau ra sao? Cho ví dụ.
6. Vì sao không nên đặt logic nghiệp vụ trong `peek`?
7. Viết pipeline lấy trang thứ 3, mỗi trang 10 phần tử.
