# 1. Test tham số hóa cơ bản

## Mục lục

1. [Vấn đề test lặp code](#11-vấn-đề-test-lặp-code)
2. [@ParameterizedTest và @ValueSource](#12-parameterizedtest-và-valuesource)
3. [Null và rỗng](#13-null-và-rỗng)
4. [@EnumSource](#14-enumsource)
5. [Chuyển kiểu tự động](#15-chuyển-kiểu-tự-động)
6. [Lỗi cấu hình hay gặp](#16-lỗi-cấu-hình-hay-gặp)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Vấn đề test lặp code

```java
@Test void two()   { assertTrue(isEven(2)); }
@Test void four()  { assertTrue(isEven(4)); }
@Test void six()   { assertTrue(isEven(6)); }
```

Ba phương thức chỉ khác dữ liệu. Thêm trường hợp nghĩa là chép thêm phương thức. Test tham số hóa viết **một** phương thức, chạy với **nhiều** bộ dữ liệu.

Thư viện cần có: `junit-jupiter-params`, đã nằm sẵn trong `junit-jupiter`.

---

## 1.2 @ParameterizedTest và @ValueSource

```java
@ParameterizedTest
@ValueSource(ints = {2, 4, 7})
void even(int n) {
    assertTrue(isEven(n));
}
```

Kết quả thật:

```text
|   +-- even(int) [OK]
|   | +-- [1] n = 2 [OK]
|   | +-- [2] n = 4 [OK]
|   | '-- [3] n = 7 [X] expected: <true> but was: <false>
```

- Thay `@Test` bằng `@ParameterizedTest`.
- Mỗi giá trị là một lần chạy riêng, có tên riêng `[1] n = 2`.
- Một lần chạy hỏng không làm dừng các lần khác.

`@ValueSource` hỗ trợ `ints`, `longs`, `doubles`, `strings`, `booleans`, `chars`, `classes` và các kiểu nguyên thủy khác. Mỗi lần chạy chỉ nhận **một** tham số.

---

## 1.3 Null và rỗng

`@ValueSource` không nhận `null`. Dùng thêm:

```java
@ParameterizedTest
@NullAndEmptySource
@ValueSource(strings = {"  "})
void blankInvalid(String s) {
    assertFalse(validEmail(s));
}
```

Kết quả thật:

```text
|   +-- blankInvalid(String) [OK]
|   | +-- [1] s = null [OK]
|   | +-- [2] s = "" [OK]
|   | '-- [3] s = "  " [OK]
```

| Annotation | Thêm giá trị |
|---|---|
| `@NullSource` | `null` |
| `@EmptySource` | Chuỗi rỗng, collection rỗng, mảng rỗng |
| `@NullAndEmptySource` | Cả hai |

Null, rỗng, chỉ có dấu cách là ba trường hợp biên luôn nên thử với tham số kiểu chuỗi.

---

## 1.4 @EnumSource

```java
@ParameterizedTest
@EnumSource(value = DayOfWeek.class, names = {"SATURDAY", "SUNDAY"})
void weekend(DayOfWeek d) {
    assertTrue(d.getValue() >= 6);
}
```

Kết quả thật:

```text
|   | +-- [1] d = SATURDAY [OK]
|   | '-- [2] d = SUNDAY [OK]
```

Bỏ `names` thì chạy với **mọi** hằng của enum. Thêm `mode = EXCLUDE` để chạy mọi hằng trừ các tên đã liệt kê.

---

## 1.5 Chuyển kiểu tự động

Chuỗi được chuyển sang kiểu của tham số:

```java
@ParameterizedTest
@ValueSource(strings = {"2026-12-19"})
void implicitConversion(LocalDate d) {
    assertEquals(19, d.getDayOfMonth());
}
```

Kết quả thật: `[1] d = "2026-12-19" [OK]`.

Hỗ trợ sẵn: số, `boolean`, `char`, enum, `LocalDate`, `LocalDateTime`, `Duration`, `File`, `Path`, `UUID`, `BigDecimal`, và lớp có constructor hoặc phương thức static nhận một `String`.

Chuyển kiểu thất bại, kết quả thật:

```text
'-- [1] n = "abc" [X] Error converting parameter at index 0: Failed to convert String "abc" to type int
```

---

## 1.6 Lỗi cấu hình hay gặp

| Viết | Kết quả thật |
|---|---|
| `@ParameterizedTest` không có nguồn | `Configuration error: You must configure at least one arguments source for this @ParameterizedTest` |
| `@ValueSource(ints = {})` | `Exactly one type of input must be provided in the @ValueSource annotation, but there were 0` |
| Nguồn ít giá trị hơn số tham số | `No ParameterResolver registered for parameter [int c]` |

---

## 1.7 Câu hỏi ôn tập

1. Test tham số hóa giải quyết vấn đề gì?
2. Một lần chạy hỏng có làm dừng các lần khác không?
3. `@ValueSource` có nhận `null` không? Thêm null và chuỗi rỗng thế nào?
4. Chạy test với mọi hằng của enum trừ một hằng thế nào?
5. Chuỗi `"2026-12-19"` được chuyển sang `LocalDate` thế nào?
6. Kể ba lỗi cấu hình hay gặp và thông báo của chúng.
