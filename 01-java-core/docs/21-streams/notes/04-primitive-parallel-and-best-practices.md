# 4. Stream primitive, song song và thực hành tốt

## Mục lục

1. [IntStream, LongStream, DoubleStream](#41-intstream-longstream-doublestream)
2. [Chuyển đổi giữa các loại stream](#42-chuyển-đổi-giữa-các-loại-stream)
3. [Stream song song](#43-stream-song-song)
4. [Tác dụng phụ](#44-tác-dụng-phụ)
5. [Khi nào không nên dùng stream](#45-khi-nào-không-nên-dùng-stream)
6. [Đọc và debug pipeline](#46-đọc-và-debug-pipeline)
7. [Câu hỏi ôn tập](#47-câu-hỏi-ôn-tập)

---

## 4.1 IntStream, LongStream, DoubleStream

`Stream<Integer>` phải boxing mỗi phần tử. Ba loại stream primitive tránh chi phí này và có thêm method thống kê:

```java
IntStream.rangeClosed(1, 5).sum();                  // 15
IntStream.of(3, 1, 2).average();                    // OptionalDouble[2.0]
IntStream.of(3, 1, 2).max();                        // OptionalInt[3]
IntStream.of(4, 9).summaryStatistics();
// IntSummaryStatistics{count=2, sum=13, min=4, average=6.500000, max=9}

int totalQty = orders.stream().mapToInt(Order::getQuantity).sum();
double avgAge = users.stream().mapToInt(User::getAge).average().orElse(0);
```

| Method | `Stream<T>` | `IntStream` |
|---|---|---|
| `sum()` | Không có | Có |
| `average()` | Không có | `OptionalDouble` |
| `max()` | Cần `Comparator`, trả `Optional<T>` | Không cần, trả `OptionalInt` |
| `range`, `rangeClosed` | Không có | Có |

`sum()` của stream rỗng là `0`. `average()` của stream rỗng là `OptionalDouble.empty`, nhớ `orElse`.

---

## 4.2 Chuyển đổi giữa các loại stream

```text
Stream<T>  --mapToInt(f)-->  IntStream  --boxed()--------->  Stream<Integer>
                             IntStream  --mapToObj(f)------>  Stream<R>
                             IntStream  --asLongStream()--->  LongStream
```

```java
Arrays.stream(new int[]{1, 2, 3}).map(x -> x * x).boxed().toList();     // [1, 4, 9]
IntStream.range(0, 3).mapToObj(i -> "Item " + i).toList();
"hello".chars().filter(Character::isLetter).count();
```

Dùng `IntStream.range` thay vòng `for` khi cần chỉ số:

```java
IntStream.range(0, names.size())
         .mapToObj(i -> (i + 1) + ". " + names.get(i))
         .forEach(System.out::println);
```

---

## 4.3 Stream song song

```java
long count = bigList.parallelStream().filter(this::isValid).count();
IntStream.range(0, 4).parallel().map(x -> x * 2).sum();     // 12
```

Stream song song chia dữ liệu thành nhiều phần, chạy trên **common ForkJoinPool** với số thread bằng số nhân CPU trừ một, rồi gộp kết quả.

Không phải lúc nào cũng nhanh hơn:

| Nên dùng song song | Không nên |
|---|---|
| Dữ liệu rất lớn, hàng trăm nghìn phần tử trở lên | Dữ liệu nhỏ: chi phí chia và gộp lớn hơn lợi ích |
| Mỗi phần tử tốn nhiều CPU | Thao tác nhẹ như cộng số |
| Nguồn chia tốt: `ArrayList`, mảng, `IntStream.range` | `LinkedList`, `Stream.iterate`, I/O |
| Không có trạng thái dùng chung | Có `sorted`, `limit`, `findFirst` cần giữ thứ tự |
| Không chờ I/O | Gọi database, gọi HTTP trong stream |

Trong ứng dụng web, **thận trọng**: common pool dùng chung cho cả ứng dụng, một request chạy stream song song nặng làm chậm các request khác. Đo trước khi dùng. Song song hóa thật sự học ở phần 25.

`forEach` trên stream song song **không giữ thứ tự**. Cần thứ tự thì dùng `forEachOrdered`.

---

## 4.4 Tác dụng phụ

Lambda trong stream nên là **hàm thuần**: chỉ dựa vào đầu vào, không sửa gì bên ngoài.

```java
// sai: sửa list bên ngoài
List<String> result = new ArrayList<>();
users.stream().filter(User::isActive).forEach(u -> result.add(u.getEmail()));
// với parallelStream: ArrayList không an toàn, có thể mất phần tử hoặc lỗi

// đúng: để collector gom kết quả
List<String> result = users.stream()
        .filter(User::isActive)
        .map(User::getEmail)
        .toList();
```

```java
// sai: sửa nguồn khi đang chạy stream
list.stream().forEach(x -> list.remove(x));     // ConcurrentModificationException
```

Tác dụng phụ chấp nhận được: `forEach` cuối pipeline để in, ghi log, gửi từng phần tử đi.

---

## 4.5 Khi nào không nên dùng stream

Stream không thay thế mọi vòng lặp:

| Trường hợp | Nên dùng |
|---|---|
| Cần `break`, `continue` phức tạp | Vòng lặp |
| Cần ném checked exception | Vòng lặp, xem phần 20 |
| Cần sửa biến local bên ngoài | Vòng lặp |
| Duyệt hai list song song theo chỉ số | Vòng lặp hoặc `IntStream.range` |
| Logic nhiều nhánh `if`, `else` | Vòng lặp, hoặc tách method |
| Lọc, biến đổi, gom nhóm | **Stream** |
| Đoạn code nóng cần tối ưu tối đa | Đo rồi quyết định |

Nguyên tắc: chọn cách **dễ đọc hơn** cho người đọc sau. Pipeline năm dòng rõ ràng tốt hơn vòng lặp hai mươi dòng, nhưng pipeline lồng ba tầng `groupingBy` khó hiểu hơn vòng lặp đơn giản.

Trong backend thực tế, stream dùng nhiều nhất cho:

```java
List<OrderDto> dtos = orders.stream().map(mapper::toDto).toList();      // entity sang DTO
Set<Long> ids = orders.stream().map(Order::getId).collect(Collectors.toSet());
Map<Long, Product> byId = products.stream().collect(Collectors.toMap(Product::getId, p -> p));
BigDecimal total = items.stream().map(Item::subtotal).reduce(BigDecimal.ZERO, BigDecimal::add);
```

---

## 4.6 Đọc và debug pipeline

- Mỗi thao tác **một dòng**, căn thẳng dấu chấm.
- Dùng method reference khi rõ, tách lambda dài ra method có tên.
- Dùng `peek` hoặc breakpoint trong lambda để xem dữ liệu giữa các bước.
- IntelliJ có **Stream Trace**, nút trong cửa sổ debug, hiển thị dữ liệu qua từng bước.
- Stack trace lỗi trong stream dài và có nhiều dòng `java.util.stream`, tìm dòng thuộc code của bạn.

```java
return orders.stream()
        .filter(this::isEligible)
        .map(this::applyDiscount)
        .sorted(BY_TOTAL_DESC)
        .limit(10)
        .toList();
```

---

## 4.7 Câu hỏi ôn tập

1. Vì sao có `IntStream`? Nêu ba method chỉ `IntStream` có.
2. `average()` trả kiểu gì? Stream rỗng thì sao?
3. Đổi `IntStream` sang `Stream<Integer>` thế nào?
4. Stream song song chạy trên pool nào? Khi nào không nên dùng?
5. Vì sao `forEach(u -> result.add(...))` là cách làm sai?
6. Nêu ba trường hợp nên dùng vòng lặp thay vì stream.
7. Debug một pipeline dài thế nào?
