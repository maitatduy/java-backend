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

Đặt code của phần này trong package `com.backend.javacore.streams`, chia thành hai package con:

```text
src/main/java/com/backend/javacore/
├── ...
├── lambdas/
└── streams/
    ├── theory/
    │   ├── PipelineAndLaziness.java
    │   ├── CreatingStreams.java
    │   ├── IntermediateOps.java
    │   ├── TerminalOps.java
    │   ├── CollectorsDemo.java
    │   └── PrimitiveAndParallel.java
    └── exercises/
        ├── Ex01LoopToStream.java
        ├── Ex02Employees.java
        ├── Ex03WordFrequency.java
        ├── Ex04OrderReport.java
        ├── Ex05FlatMapItems.java
        ├── Ex06Statistics.java
        ├── Ex07Pagination.java
        ├── Ex08ToMapDuplicates.java
        ├── Ex09ParallelBenchmark.java
        └── Ex10FindBug.java
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `PipelineAndLaziness.java` | Ghi chú 1 | Không có thao tác kết thúc thì không chạy, thứ tự chạy dọc theo phần tử, dùng lại stream bị lỗi |
| `CreatingStreams.java` | Ghi chú 1 | Từ collection, mảng, `of`, `range`, `iterate`, `generate`, `chars` |
| `IntermediateOps.java` | Ghi chú 2 | `filter`, `map`, `flatMap`, `distinct`, `sorted`, `limit`, `skip`, `takeWhile` |
| `TerminalOps.java` | Ghi chú 3 | `count`, `findFirst`, `anyMatch`, `allMatch` trên stream rỗng, `reduce` với `BigDecimal` |
| `CollectorsDemo.java` | Ghi chú 3 | `toMap` trùng khóa, `groupingBy` với downstream, `partitioningBy`, `joining` |
| `PrimitiveAndParallel.java` | Ghi chú 4 | `IntStream` thống kê, `boxed`, `parallel`, lỗi khi sửa list bên ngoài trong stream song song |

---

## 5.3 Lỗi thường gặp

| Lỗi | Nguyên nhân | Cách sửa |
|---|---|---|
| `IllegalStateException: stream has already been operated upon or closed` | Dùng lại stream | Tạo stream mới từ nguồn |
| Pipeline không chạy, không in gì | Thiếu thao tác kết thúc | Thêm `toList`, `forEach`, `count` |
| `IllegalStateException: Duplicate key` | `toMap` gặp khóa trùng | Thêm hàm gộp ở tham số thứ ba |
| `NullPointerException` trong `toMap` | Giá trị là `null` | Lọc `null` trước hoặc dùng vòng lặp |
| `UnsupportedOperationException` | Sửa list từ `toList()` | `Collectors.toCollection(ArrayList::new)` |
| `ClassCastException` khi `sorted()` | Phần tử không `Comparable` | Truyền `Comparator` |
| `NoSuchElementException` | `get()` trên `Optional` rỗng của `findFirst`, `max` | `orElse`, `orElseThrow`, xem phần 22 |
| Chương trình không dừng | Stream vô hạn thiếu `limit` | Thêm `limit` hoặc `takeWhile` |
| Kết quả thiếu phần tử khi song song | Sửa collection bên ngoài | Dùng collector |
| `incompatible types: Stream<List<X>>` | Dùng `map` thay vì `flatMap` | Dùng `flatMap` |

---

## 5.4 Thử nhanh với jshell

Mở `jshell` rồi đoán kết quả trước khi chạy:

```text
jshell> import java.util.stream.*
jshell> Stream.of(1, 2).peek(System.out::println).map(x -> x)
jshell> var s = Stream.of("a", "b"); s.count(); s.count();
jshell> Stream.of(5, 3, 5, 1).distinct().sorted().skip(1).toList()
jshell> Stream.of(1, 2, 3, 4, 1).takeWhile(x -> x < 3).toList()
jshell> Stream.of(1, 2, 3, 4, 1).filter(x -> x < 3).toList()
jshell> Stream.of(java.util.List.of(1, 2), java.util.List.of(3)).flatMap(java.util.List::stream).toList()
jshell> Stream.<String>empty().allMatch(x -> false)
jshell> Stream.of("a", "b", "a").collect(Collectors.groupingBy(x -> x, Collectors.counting()))
jshell> Stream.of("a", "b", "a").collect(Collectors.toMap(x -> x, x -> 1))
jshell> IntStream.of(4, 9).summaryStatistics()
jshell> Stream.iterate(1, x -> x < 20, x -> x * 3).toList()
jshell> Stream.of(1, 2).toList().add(3)
```

---

## 5.5 Bài tập

1. **Vòng lặp sang stream**: cho năm đoạn code dùng vòng lặp để lọc, đếm, tính tổng, tìm lớn nhất, nối chuỗi. Viết lại bằng stream.

2. **Nhân viên**: cho `List<Employee>` gồm tên, phòng ban, lương, tuổi. Tìm: lương trung bình mỗi phòng ban, người lương cao nhất mỗi phòng ban, danh sách tên theo phòng ban nối bằng dấu phẩy, số người trên và dưới 30 tuổi.

3. **Tần suất từ**: đọc đoạn văn, tách từ, chuẩn hóa chữ thường, đếm bằng `groupingBy`, in mười từ phổ biến nhất theo thứ tự giảm dần.

4. **Báo cáo đơn hàng**: cho `List<Order>` có khách hàng, trạng thái, ngày, tổng tiền `BigDecimal`. Tính tổng doanh thu theo tháng, số đơn theo trạng thái, khách hàng chi tiêu nhiều nhất.

5. **flatMap**: mỗi `Order` có `List<Item>`. Lấy danh sách sản phẩm không trùng đã bán, sản phẩm bán chạy nhất theo số lượng.

6. **Thống kê**: tạo một triệu số ngẫu nhiên bằng `IntStream`, tính nhỏ nhất, lớn nhất, trung bình, đếm số chẵn, số nguyên tố.

7. **Phân trang**: method `page(List<T> list, int page, int size)` trả về trang tương ứng và tổng số trang.

8. **toMap trùng khóa**: tạo `Map<String, User>` theo email từ danh sách có email trùng. Viết ba phiên bản: giữ bản đầu, giữ bản sau, gom thành `List<User>`.

9. **Đo song song**: so sánh thời gian `stream()` và `parallelStream()` với 1 nghìn, 100 nghìn, 10 triệu phần tử cho phép tính nhẹ và nặng. Ghi nhận xét.

10. **Tìm bug**: đoạn code sau có năm chỗ sai, hãy tìm và sửa:

```java
Stream<String> names = users.stream().map(User::getName);
long n = names.count();
List<String> upper = names.map(String::toUpperCase).toList();

List<String> emails = new ArrayList<>();
users.parallelStream().forEach(u -> emails.add(u.getEmail()));

Map<String, User> byCity = users.stream()
        .collect(Collectors.toMap(User::getCity, u -> u));

List<Integer> ids = orders.stream().map(Order::getId).toList();
ids.add(99);

List<List<Item>> items = orders.stream().map(Order::getItems).toList();
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Ba phần của pipeline, tính lười, thứ tự xử lý, dùng một lần.
- Các cách tạo stream, stream vô hạn.
- `filter`, `map`, `flatMap`, `distinct`, `sorted`, `limit`, `skip`, `takeWhile`, `peek`.
- Thao tác kết thúc, `allMatch` trên stream rỗng, `reduce`.
- `toList` và `Collectors.toList`, `toMap` với khóa trùng.
- `groupingBy`, `partitioningBy`, downstream collector.
- `IntStream` và thống kê, chuyển đổi giữa các loại stream.
- Khi nào dùng stream song song, tránh tác dụng phụ, khi nào dùng vòng lặp.
