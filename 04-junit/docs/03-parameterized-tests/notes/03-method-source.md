# 3. Dữ liệu từ phương thức

## Mục lục

1. [@MethodSource](#31-methodsource)
2. [Nhiều tham số với Arguments](#32-nhiều-tham-số-với-arguments)
3. [Tên mặc định](#33-tên-mặc-định)
4. [Chọn nguồn nào](#34-chọn-nguồn-nào)
5. [Câu hỏi ôn tập](#35-câu-hỏi-ôn-tập)

---

## 3.1 @MethodSource

Khi dữ liệu là đối tượng phức tạp, hoặc cần tính toán, lấy dữ liệu từ một phương thức:

```java
static Stream<Arguments> discounts() {
    return Stream.of(
        Arguments.of(100, 0),
        Arguments.of(500, 25),
        Arguments.of(1000, 100));
}

@ParameterizedTest
@MethodSource("discounts")
void discount(int total, int expected) {
    assertEquals(expected, calc.discount(total));
}
```

Kết quả thật:

```text
|   +-- discount(int, int) [OK]
|   | +-- [1] total = 100, expected = 0 [OK]
|   | +-- [2] total = 500, expected = 25 [OK]
|   | '-- [3] total = 1000, expected = 100 [OK]
```

Phương thức nguồn:

- Phải `static`, trừ khi lớp dùng `@TestInstance(PER_CLASS)` ở phần 02. Quên `static`, kết quả thật:

```text
nonStatic(String) [X] Method 'java.util.stream.Stream<java.lang.String> DynTest.names()' must be static:
local factory methods must be static unless the PER_CLASS @TestInstance lifecycle mode is used;
external factory methods must always be static.
```

- Trả về `Stream`, `List`, `Iterable` hoặc mảng.
- Nằm ở lớp khác thì ghi đầy đủ: `@MethodSource("shop.TestData#discounts")`.

---

## 3.2 Nhiều tham số với Arguments

| Số tham số | Phần tử của Stream |
|---|---|
| Một | Giá trị trực tiếp, ví dụ `Stream<String>` |
| Nhiều | `Arguments.of(a, b, c)` |

Với `Arguments`, có thể truyền **bất kỳ đối tượng nào**, không cần chuyển từ chuỗi:

```java
static Stream<Arguments> orders() {
    return Stream.of(
        Arguments.of(new Order("A", List.of(item(10), item(20))), 30),
        Arguments.of(new Order("B", List.of()), 0));
}
```

---

## 3.3 Tên mặc định

Không ghi tên trong `@MethodSource`, JUnit tìm phương thức **cùng tên** với test:

```java
static Stream<String> palindrome() { return Stream.of("aba", "xyx"); }

@ParameterizedTest
@MethodSource
void palindrome(String s) {
    assertEquals(s, new StringBuilder(s).reverse().toString());
}
```

Kết quả thật:

```text
|   '-- palindrome(String) [OK]
|     +-- [1] s = "aba" [OK]
|     '-- [2] s = "xyx" [OK]
```

---

## 3.4 Chọn nguồn nào

| Dữ liệu | Nguồn |
|---|---|
| Một giá trị đơn giản mỗi lần | `@ValueSource` |
| Thêm null, rỗng | `@NullAndEmptySource` |
| Mọi hằng enum | `@EnumSource` |
| Vài cột giá trị đơn giản | `@CsvSource` |
| Bảng dữ liệu dài, người khác sửa | `@CsvFileSource` |
| Đối tượng phức tạp, cần tính toán | `@MethodSource` |
| Dùng lại giữa nhiều lớp | `@ArgumentsSource` với lớp `ArgumentsProvider` tự viết |

Có thể đặt nhiều nguồn trên một test. Mọi giá trị được gộp lại, như ví dụ `@NullAndEmptySource` cùng `@ValueSource`.

---

## 3.5 Câu hỏi ôn tập

1. Khi nào dùng `@MethodSource` thay cho `@CsvSource`?
2. Phương thức nguồn phải thỏa điều kiện gì? Khi nào không cần static?
3. Truyền nhiều tham số từ phương thức nguồn thế nào?
4. Không ghi tên trong `@MethodSource` thì JUnit tìm phương thức nào?
5. Dùng phương thức nguồn ở lớp khác thế nào?
6. Chọn nguồn dữ liệu cho bảy tình huống ở mục 3.4.
