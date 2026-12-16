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

Đặt code của phần này trong package `com.backend.javacore.wrappers`, chia thành hai package con:

```text
src/main/java/com/backend/javacore/
├── ...
├── exceptions/
└── wrappers/
    ├── theory/
    │   ├── WrapperBasics.java
    │   ├── AutoboxingTraps.java
    │   ├── ComparingWrappers.java
    │   ├── ParsingAndRadix.java
    │   └── BigDecimalDemo.java
    └── exercises/
        ├── Ex01NullableAge.java
        ├── Ex02SafeParse.java
        ├── Ex03CacheExperiment.java
        ├── Ex04StockCounter.java
        ├── Ex05RemoveFromList.java
        ├── Ex06BoxingBenchmark.java
        ├── Ex07RadixConverter.java
        ├── Ex08PasswordChecker.java
        ├── Ex09ShoppingCart.java
        └── Ex10FindBug.java
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `WrapperBasics.java` | Ghi chú 1 | Tám wrapper, `valueOf`, `intValue`, tính bất biến với `count++`, field `Integer` mặc định `null` |
| `AutoboxingTraps.java` | Ghi chú 2 | NPE khi unboxing từ `Map.get`, bẫy toán tử ba ngôi, `remove(int)` và `remove(Object)` |
| `ComparingWrappers.java` | Ghi chú 3 | `==` với 127 và 128, `Long.equals(127)`, `Map<Long, ...>.get(1)`, NaN và `-0.0` |
| `ParsingAndRadix.java` | Ghi chú 4 | Các trường hợp `parseInt` lỗi, hệ cơ số, `Math.addExact`, method của `Character` |
| `BigDecimalDemo.java` | Ghi chú 4 | `0.1 + 0.2`, tạo từ chuỗi, `divide` với làm tròn, `equals` và `compareTo` |

---

## 5.3 Lỗi thường gặp

| Lỗi | Nguyên nhân | Cách sửa |
|---|---|---|
| `unexpected type; required: reference, found: int` | `List<int>` | `List<Integer>` |
| `NullPointerException` ở dòng gán `int x = ...` | Unboxing `null` | Kiểm tra `null`, `getOrDefault` |
| NPE ở `if (flag)` | `Boolean flag` là `null` | `Boolean.TRUE.equals(flag)` |
| NPE ở toán tử ba ngôi | Một nhánh primitive làm unboxing nhánh kia | Cho hai nhánh cùng kiểu |
| So sánh id đúng khi test, sai trên production | `Long == Long` ngoài cache | `equals` hoặc `Objects.equals` |
| `map.get(1)` trả `null` dù có khóa | Khóa `Long`, truyền `Integer` | `map.get(1L)` |
| Xóa sai phần tử list | `remove(int)` thay vì `remove(Object)` | `remove(Integer.valueOf(x))` |
| `NumberFormatException` | Chuỗi có khoảng trắng, rỗng, vượt phạm vi | `strip()`, bắt exception |
| Tiền tính ra `0.30000000000000004` | Dùng `double` | `BigDecimal` hoặc `long` |
| `ArithmeticException: Non-terminating decimal expansion` | `BigDecimal.divide` không làm tròn | Truyền scale và `RoundingMode` |

---

## 5.4 Thử nhanh với jshell

Mở `jshell` rồi đoán kết quả trước khi chạy:

```text
jshell> Integer a = 127, b = 127
jshell> a == b
jshell> Integer c = 128, d = 128
jshell> c == d
jshell> c.equals(d)
jshell> Long id = 127L
jshell> id.equals(127)
jshell> Integer x = null
jshell> Integer r = true ? x : 0
jshell> var list = new java.util.ArrayList<>(java.util.List.of(1, 2, 3))
jshell> list.remove(1)
jshell> list
jshell> Integer.parseInt("ff", 16)
jshell> Integer.MAX_VALUE + 1
jshell> 0.1 + 0.2
jshell> new java.math.BigDecimal("0.1").add(new java.math.BigDecimal("0.2"))
jshell> new java.math.BigDecimal("2.50").equals(new java.math.BigDecimal("2.5"))
```

---

## 5.5 Bài tập

1. **Tuổi có thể trống**: class `Person` với `Integer age`. Method `describeAge()` trả về "Chưa cập nhật" nếu `null`, ngược lại trả về nhóm tuổi.

2. **Parse an toàn**: method `tryParseInt(String s)` trả `OptionalInt`, xử lý `null`, chuỗi rỗng, khoảng trắng, số vượt phạm vi. Viết mười trường hợp thử.

3. **Thí nghiệm cache**: vòng lặp từ -200 tới 200, đếm bao nhiêu giá trị `Integer.valueOf(i) == Integer.valueOf(i)` cho `true`. Giải thích kết quả.

4. **Đếm tồn kho**: `Map<String, Integer>` đếm số lần mỗi sản phẩm xuất hiện trong danh sách đơn hàng. Làm bằng `getOrDefault`, rồi bằng `merge`.

5. **Xóa khỏi list**: cho `List<Integer>` gồm `[5, 1, 3, 1, 2]`, viết code xóa phần tử tại vị trí 1, rồi xóa mọi giá trị 1. In kết quả từng bước.

6. **Đo hiệu năng boxing**: tính tổng từ 0 tới 50 triệu với `long sum` và `Long sum`, đo thời gian bằng `System.nanoTime()`.

7. **Đổi hệ cơ số**: chương trình đọc một số và hệ nguồn, in số đó ở hệ 2, 8, 10, 16.

8. **Kiểm tra mật khẩu**: dùng các method của `Character` kiểm tra mật khẩu có ít nhất 8 ký tự, có chữ hoa, chữ thường, chữ số và ký tự đặc biệt.

9. **Giỏ hàng**: tính tổng tiền giỏ hàng với `BigDecimal`, áp dụng giảm giá 15 phần trăm và VAT 10 phần trăm, làm tròn tới đơn vị đồng.

10. **Tìm bug**: đoạn code sau có năm chỗ sai, hãy tìm và sửa:

```java
Map<Long, String> users = new HashMap<>();
users.put(1000L, "An");
System.out.println(users.get(1000));

Long a = 1000L, b = 1000L;
if (a == b) System.out.println("Cùng user");

Boolean vip = null;
if (vip) System.out.println("VIP");

double price = 0.1 + 0.2;
BigDecimal total = new BigDecimal(price);
total.add(BigDecimal.ONE);
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Tám wrapper class và lý do tồn tại.
- `valueOf` thay vì constructor, wrapper bất biến.
- Autoboxing, unboxing và các tình huống xảy ra.
- NPE khi unboxing, bẫy toán tử ba ngôi, bẫy `remove`.
- Chi phí hiệu năng của boxing.
- `==` và `equals`, cache từ -128 tới 127, `equals` giữa hai kiểu wrapper.
- `Integer.compare`, NaN và `-0.0`.
- Parse chuỗi, hệ cơ số, tràn số, class `Character`.
- `BigDecimal` cho tiền và các quy tắc của nó.
