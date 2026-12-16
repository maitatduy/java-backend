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

Đặt code của phần này trong package `com.backend.javacore.lambdas`, chia thành hai package con:

```text
src/main/java/com/backend/javacore/
├── ...
├── collections/
└── lambdas/
    ├── theory/
    │   ├── LambdaSyntax.java
    │   ├── CaptureAndThis.java
    │   ├── BuiltInInterfaces.java
    │   ├── MethodReferences.java
    │   └── Composition.java
    └── exercises/
        ├── Ex01AnonymousToLambda.java
        ├── Ex02Calculator.java
        ├── Ex03Filters.java
        ├── Ex04LazySupplier.java
        ├── Ex05MethodRefKinds.java
        ├── Ex06TextPipeline.java
        ├── Ex07SortUsers.java
        ├── Ex08DiscountFactory.java
        ├── Ex09CheckedWrapper.java
        └── Ex10FindBug.java
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `LambdaSyntax.java` | Ghi chú 1 | Các dạng cú pháp, functional interface tự viết, anonymous class viết lại bằng lambda |
| `CaptureAndThis.java` | Ghi chú 1 | Lỗi effectively final, sửa field được, `this` trong lambda và anonymous class |
| `BuiltInInterfaces.java` | Ghi chú 2 | `Function`, `Predicate`, `Consumer`, `Supplier`, biến thể `Bi`, `Operator`, `IntPredicate` |
| `MethodReferences.java` | Ghi chú 3 | Bốn loại method reference, mỗi loại kèm lambda tương đương |
| `Composition.java` | Ghi chú 4 | `andThen`, `compose`, `Predicate.and`, `Comparator` nhiều tiêu chí, hàm trả về hàm |

---

## 5.3 Lỗi thường gặp

| Lỗi | Nguyên nhân | Cách sửa |
|---|---|---|
| `local variables referenced from a lambda expression must be final or effectively final` | Sửa biến local đã bắt | Dùng giá trị trả về, stream, `AtomicInteger` |
| `Object is not a functional interface` | Gán lambda cho kiểu không phải functional interface | Dùng đúng interface |
| `cannot infer type for local variable` | `var f = x -> ...` | Ghi rõ kiểu biến |
| `variable x is already defined` | Tham số lambda trùng tên biến local | Đổi tên tham số |
| `bad return type in lambda expression` | Kiểu trả về không khớp | Sửa biểu thức hoặc chọn interface khác |
| `missing return statement` | Thân khối thiếu `return` | Thêm `return` hoặc dùng dạng biểu thức |
| `unreported exception ... must be caught` | Ném checked exception trong lambda | Bắt và bọc, hoặc interface có `throws` |
| `invalid method reference` | Số tham số không khớp | Đếm lại tham số, xem ghi chú 3 |
| `reference to X is ambiguous` | Overload nhận hai functional interface khác nhau | Ép kiểu lambda hoặc ghi rõ kiểu tham số |
| Sắp xếp sai thứ tự | `reversed()` đảo cả chuỗi | Truyền `reverseOrder()` cho từng tiêu chí |

---

## 5.4 Thử nhanh với jshell

Mở `jshell` rồi đoán kết quả trước khi chạy:

```text
jshell> import java.util.function.*
jshell> Function<Integer, Integer> dbl = n -> n * 2, inc = n -> n + 1;
jshell> dbl.andThen(inc).apply(5)
jshell> dbl.compose(inc).apply(5)
jshell> Predicate<String> blank = String::isBlank
jshell> blank.negate().test("  ")
jshell> BiFunction<String, Integer, String> rep = String::repeat
jshell> rep.apply("ab", 3)
jshell> Supplier<java.util.List<String>> mk = java.util.ArrayList::new
jshell> mk.get()
jshell> var f = x -> x * 2
jshell> Function<Integer, Function<Integer, Integer>> add = a -> b -> a + b
jshell> add.apply(2).apply(3)
jshell> var names = new java.util.ArrayList<>(java.util.List.of("Chi", "An", "Bình"))
jshell> names.sort(java.util.Comparator.comparing(String::length).thenComparing(java.util.Comparator.naturalOrder())); names
```

---

## 5.5 Bài tập

1. **Anonymous sang lambda**: cho năm anonymous class cài đặt `Runnable`, `Comparator`, `Callable`, `Predicate`, `Function`. Viết lại bằng lambda, rồi bằng method reference nếu được.

2. **Máy tính**: `Map<String, BinaryOperator<Double>>` ánh xạ `+`, `-`, `*`, `/` sang lambda. Đọc biểu thức `a op b` và tính.

3. **Bộ lọc người dùng**: viết các `Predicate<User>` nhỏ rồi kết hợp bằng `and`, `or`, `negate` để lọc theo nhiều điều kiện khác nhau.

4. **Supplier lười**: method `log(Level level, Supplier<String> msg)` chỉ gọi `msg.get()` khi mức log được bật. Chứng minh bằng một Supplier có lệnh in.

5. **Bốn loại method reference**: mỗi loại viết ba ví dụ, kèm lambda tương đương và functional interface đích.

6. **Pipeline văn bản**: xây `Function<String, String>` từ các bước strip, lower case, bỏ dấu tiếng Việt, thay khoảng trắng bằng `-` để tạo slug URL.

7. **Sắp xếp người dùng**: sắp xếp theo thành phố tăng dần, tuổi giảm dần, tên tăng dần, người không có thành phố xếp cuối.

8. **Nhà máy giảm giá**: method `discount(int percent)`, `fixedOff(BigDecimal amount)`, `combine(UnaryOperator<BigDecimal>...)` trả về hàm. Áp dụng cho một giỏ hàng.

9. **Bọc checked exception**: viết `CheckedFunction<T, R>` và method `unchecked` biến nó thành `Function`. Dùng để đọc nhiều file trong một `map`.

10. **Tìm bug**: đoạn code sau có năm chỗ sai, hãy tìm và sửa:

```java
int total = 0;
List<Integer> nums = List.of(1, 2, 3);
nums.forEach(n -> total += n);

var square = x -> x * x;

Function<String, Integer> cmp = String::compareTo;

Runnable r = () -> { return 1; };

String s = "abc";
Function<String, String> up = s -> s.toUpperCase();
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Lambda giải quyết vấn đề gì, các dạng cú pháp.
- Lambda và functional interface, target typing.
- Bắt biến effectively final, `this` trong lambda.
- `Function`, `Predicate`, `Consumer`, `Supplier`, biến thể `Bi`, `Operator`, bản primitive.
- Bốn loại method reference và cách đếm tham số.
- `andThen`, `compose`, kết hợp `Predicate`, `Comparator` nối chuỗi.
- Hàm trả về hàm, closure.
- Xử lý checked exception trong lambda.
