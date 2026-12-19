# 2. Dữ liệu dạng CSV

## Mục lục

1. [@CsvSource](#21-csvsource)
2. [Tên hiển thị](#22-tên-hiển-thị)
3. [Dấu nháy, chuỗi rỗng và null](#23-dấu-nháy-chuỗi-rỗng-và-null)
4. [Text block](#24-text-block)
5. [@CsvFileSource](#25-csvfilesource)
6. [Câu hỏi ôn tập](#26-câu-hỏi-ôn-tập)

---

## 2.1 @CsvSource

Mỗi chuỗi là một dòng, các giá trị cách nhau bằng dấu phẩy, ứng với từng tham số:

```java
@ParameterizedTest(name = "{0} + {1} = {2}")
@CsvSource({"1, 2, 3", "10, -5, 5", "0, 0, 1"})
void add(int a, int b, int expected) {
    assertEquals(expected, a + b);
}
```

Kết quả thật:

```text
|   +-- add(int, int, int) [OK]
|   | +-- "1" + "2" = "3" [OK]
|   | +-- "10" + "-5" = "5" [OK]
|   | '-- "0" + "0" = "1" [X] expected: <1> but was: <0>
```

Mẫu hay dùng: đầu vào và **kết quả mong đợi** trên cùng một dòng, như một bảng dữ liệu.

---

## 2.2 Tên hiển thị

| Mẫu | Nghĩa |
|---|---|
| `{index}` | Số thứ tự lần chạy |
| `{0}`, `{1}` | Giá trị tham số thứ nhất, thứ hai |
| `{arguments}` | Tất cả giá trị |
| Mặc định | `[{index}] ` kèm tên và giá trị từng tham số, ví dụ `[1] a = "1", b = "2"` |

Ở JUnit 6, giá trị kiểu chuỗi được hiển thị **kèm dấu nháy**, như `"1" + "2" = "3"`, còn `null` thì không, như mục 2.3. Biên dịch với `-parameters` thì tên mặc định có tên tham số như `a = "1"`.

---

## 2.3 Dấu nháy, chuỗi rỗng và null

```java
@ParameterizedTest
@CsvSource(value = {"'Nguyen, An' | 20", "'' | 0", " | 0"}, delimiter = '|')
void quoting(String name, int age) {
    System.out.println("[" + name + "] " + age);
}
```

Kết quả thật:

```text
[Nguyen, An] 20
[] 0
[null] 0
```

| Viết trong CSV | Giá trị nhận được |
|---|---|
| `'Nguyen, An'` | Chuỗi có dấu phẩy, nhờ dấu nháy đơn |
| `''` | Chuỗi rỗng |
| Bỏ trống | `null` |

`delimiter = '|'` đổi ký tự phân cách, tiện khi dữ liệu có nhiều dấu phẩy.

---

## 2.4 Text block

Dữ liệu dài dễ đọc hơn với text block, dòng bắt đầu bằng `#` là chú thích:

```java
@ParameterizedTest(name = "[{index}] {0} -> {1}")
@CsvSource(textBlock = """
    # gia, ket qua
    100,  re
    5000, dat
    """)
void label(int price, String label) {
    assertEquals(label, price > 1000 ? "dat" : "re");
}
```

Kết quả thật:

```text
|   | +-- [1] "100" -> "re" [OK]
|   | '-- [2] "5000" -> "dat" [OK]
```

Dấu cách quanh giá trị bị bỏ, nên căn cột thoải mái.

---

## 2.5 @CsvFileSource

Dữ liệu nhiều để trong file `src/test/resources/emails.csv`:

```text
email,valid
an@mail.com,true
an@,false
binh.mail.com,false
```

```java
@ParameterizedTest
@CsvFileSource(resources = "/emails.csv", numLinesToSkip = 1)
void emailFile(String email, boolean valid) {
    assertEquals(valid, validEmail(email));
}
```

Kết quả thật:

```text
|   | +-- [1] email = "an@mail.com", valid = "true" [OK]
|   | +-- [2] email = "an@", valid = "false" [OK]
|   | '-- [3] email = "binh.mail.com", valid = "false" [OK]
```

- `resources` tìm trên classpath, bắt đầu bằng `/`.
- `numLinesToSkip = 1` bỏ dòng tiêu đề.
- Người làm nghiệp vụ có thể sửa file CSV mà không đụng code.

---

## 2.6 Câu hỏi ôn tập

1. Viết test cộng hai số với ba bộ dữ liệu bằng `@CsvSource`.
2. `{index}`, `{0}`, `{arguments}` nghĩa là gì?
3. JUnit 6 hiển thị giá trị chuỗi và `null` khác nhau thế nào?
4. Viết thế nào để có chuỗi chứa dấu phẩy, chuỗi rỗng, `null`?
5. Text block giúp gì? Viết chú thích trong text block thế nào?
6. `@CsvFileSource` đọc file ở đâu? Bỏ dòng tiêu đề thế nào?
