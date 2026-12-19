# 4. AssertJ

## Mục lục

1. [Vì sao dùng AssertJ](#41-vì-sao-dùng-assertj)
2. [Cài đặt và cú pháp](#42-cài-đặt-và-cú-pháp)
3. [Chuỗi, số, Optional, Map](#43-chuỗi-số-optional-map)
4. [Collection](#44-collection)
5. [Ngoại lệ](#45-ngoại-lệ)
6. [Soft assertion, mô tả, so sánh đệ quy](#46-soft-assertion-mô-tả-so-sánh-đệ-quy)
7. [Bẫy: quên gọi phương thức kiểm tra](#47-bẫy-quên-gọi-phương-thức-kiểm-tra)
8. [Câu hỏi ôn tập](#48-câu-hỏi-ôn-tập)

---

## 4.1 Vì sao dùng AssertJ

| Jupiter | AssertJ |
|---|---|
| `assertEquals(expected, actual)`, dễ đảo thứ tự | `assertThat(actual).isEqualTo(expected)`, đọc như câu |
| Ít assertion cho collection | `contains`, `containsExactly`, `extracting`, `filteredOn` |
| Thông báo lỗi ngắn | Thông báo chỉ rõ phần tử thiếu, thừa, khác vị trí |
| IDE gợi ý ít | Gõ `.` sau `assertThat` thấy mọi kiểm tra hợp với kiểu |

Spring Boot đưa sẵn AssertJ vào `spring-boot-starter-test`, nên dự án Spring hay dùng AssertJ hơn.

---

## 4.2 Cài đặt và cú pháp

```xml
<dependency>
  <groupId>org.assertj</groupId>
  <artifactId>assertj-core</artifactId>
  <version>3.27.7</version>
  <scope>test</scope>
</dependency>
```

```java
import static org.assertj.core.api.Assertions.*;

assertThat("Hello JUnit").startsWith("Hello").contains("Unit").hasSize(12);
```

Kết quả thật, chuỗi dài 11 ký tự:

```text
stringChain() [X]
    Expected size: 12 but was: 11 in:
    "Hello JUnit"
```

Các kiểm tra nối thành chuỗi. Kiểm tra đầu tiên hỏng thì dừng.

---

## 4.3 Chuỗi, số, Optional, Map

```java
assertThat(0.1 + 0.2).isCloseTo(0.3, within(1e-9));
assertThat(Map.of("a", 1, "b", 2)).containsEntry("a", 1).containsKeys("a", "b").doesNotContainKey("c");
assertThat(Optional.of("x")).contains("y");
```

Hai dòng đầu qua. Kết quả thật dòng thứ ba:

```text
Expecting actual:
  Optional[x]
to contain:
  "y"
but did not.
```

---

## 4.4 Collection

```java
record Product(String name, int price, String category) {}

List<Product> products = List.of(
    new Product("Pen", 5, "office"), new Product("Book", 20, "office"), new Product("Tea", 8, "food"));

assertThat(products).extracting(Product::name).containsExactly("Pen", "Book", "Tea");   // qua
assertThat(List.of(1, 2, 3)).containsExactly(1, 3, 2);
assertThat(products).filteredOn(p -> p.price() > 6).extracting(Product::name).containsOnly("Book", "Coffee");
```

Kết quả thật:

```text
to contain exactly (and in same order):
  [1, 3, 2]
but there were differences at these indexes:
  - element at index 1: expected "3" but was "2"

Expecting ArrayList:
  ["Book", "Tea"]
to contain only:
  ["Book", "Coffee"]
element(s) not found:
  ["Coffee"]
and element(s) not expected:
  ["Tea"]
```

| Kiểm tra | Nghĩa |
|---|---|
| `contains(...)` | Có các phần tử này, có thể có thêm |
| `containsOnly(...)` | Chỉ có các phần tử này, thứ tự tùy ý |
| `containsExactly(...)` | Đúng các phần tử này, đúng thứ tự |
| `containsExactlyInAnyOrder(...)` | Đúng các phần tử, thứ tự tùy ý |
| `extracting(f)` | Lấy một thuộc tính từ mỗi phần tử |
| `filteredOn(p)` | Lọc trước khi kiểm tra |

---

## 4.5 Ngoại lệ

```java
assertThatThrownBy(() -> List.of().get(0))
    .isInstanceOf(IndexOutOfBoundsException.class)
    .hasMessageContaining("Index 0");

assertThatIllegalArgumentException()
    .isThrownBy(() -> { throw new IllegalArgumentException("gia am"); })
    .withMessage("gia am");
```

Cả hai test đều qua. Kiểm tra loại và thông báo trong một chuỗi.

---

## 4.6 Soft assertion, mô tả, so sánh đệ quy

**Soft assertion**, tương đương `assertAll`:

```java
SoftAssertions softly = new SoftAssertions();
softly.assertThat(p.name()).isEqualTo("Pencil");
softly.assertThat(p.price()).isPositive().isLessThan(3);
softly.assertAll();
```

Kết quả thật:

```text
Multiple Failures (2 failures)
-- failure 1 --
expected: "Pencil"
 but was: "Pen"
-- failure 2 --
Expecting actual:
  5
to be less than:
  3
```

Quên gọi `softly.assertAll()` thì mọi lỗi bị nuốt, test qua.

**Mô tả** bằng `as`, phải đặt **trước** kiểm tra:

```java
assertThat(17).as("tuoi cua %s", "An").isGreaterThanOrEqualTo(18);
```

```text
described() [X] [tuoi cua An]
    Expecting actual:
      17
    to be greater than or equal to:
```

**So sánh đệ quy**, so từng trường kể cả khi lớp không ghi đè `equals`:

```java
assertThat(new Product("Pen", 5, "office"))
    .usingRecursiveComparison()
    .ignoringFields("price")
    .isEqualTo(new Product("Pen", 9, "office"));   // qua
```

---

## 4.7 Bẫy: quên gọi phương thức kiểm tra

```java
@Test void forgotAssert() { assertThat(1 + 1 == 3); }
```

Kết quả thật: `forgotAssert() [OK]`.

`assertThat` chỉ **tạo** đối tượng kiểm tra. Không gọi `isTrue()`, `isEqualTo(...)` thì không có gì được kiểm tra. Viết đúng: `assertThat(1 + 1).isEqualTo(3)`.

---

## 4.8 Câu hỏi ôn tập

1. Kể ba lợi ích của AssertJ so với assertion của Jupiter.
2. `contains`, `containsOnly`, `containsExactly` khác nhau thế nào?
3. `extracting` và `filteredOn` dùng để làm gì?
4. Kiểm tra ngoại lệ và thông báo bằng AssertJ thế nào?
5. Soft assertion giống gì của Jupiter? Quên `assertAll()` thì sao?
6. `as` phải đặt ở đâu trong chuỗi?
7. Khi nào dùng `usingRecursiveComparison`?
8. Vì sao `assertThat(1 + 1 == 3)` vẫn qua?
