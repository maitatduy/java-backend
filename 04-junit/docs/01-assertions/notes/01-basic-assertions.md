# 1. Assertion cơ bản

## Mục lục

1. [Lớp Assertions](#11-lớp-assertions)
2. [So sánh bằng](#12-so-sánh-bằng)
3. [Số thực](#13-số-thực)
4. [Mảng và danh sách](#14-mảng-và-danh-sách)
5. [Cùng đối tượng](#15-cùng-đối-tượng)
6. [Câu hỏi ôn tập](#16-câu-hỏi-ôn-tập)

---

## 1.1 Lớp Assertions

Mọi assertion của Jupiter là phương thức static trong `org.junit.jupiter.api.Assertions`:

```java
import static org.junit.jupiter.api.Assertions.*;
```

| Phương thức | Qua khi |
|---|---|
| `assertEquals(expected, actual)` | `expected.equals(actual)` |
| `assertNotEquals(a, b)` | Hai giá trị khác nhau |
| `assertTrue(cond)`, `assertFalse(cond)` | Điều kiện đúng, sai |
| `assertNull(x)`, `assertNotNull(x)` | Giá trị null, khác null |
| `assertSame(a, b)`, `assertNotSame(a, b)` | Cùng một đối tượng, so bằng `==` |
| `assertArrayEquals(a, b)` | Hai mảng cùng nội dung |
| `assertIterableEquals(a, b)` | Hai `Iterable` cùng phần tử, cùng thứ tự |

Assertion hỏng ném `AssertionFailedError`, test dừng ngay tại dòng đó. Các dòng phía sau **không chạy**.

---

## 1.2 So sánh bằng

`assertEquals` dùng `equals`. Với record, `equals` so từng thành phần nên test qua:

```java
record User(String name, int age) {}

@Test void recordEquals() {
    assertEquals(new User("An", 17), new User("An", 17));   // qua
}
```

Với lớp thường không ghi đè `equals`, hai đối tượng có cùng dữ liệu vẫn **không bằng nhau**, vì `equals` mặc định so địa chỉ. Kết quả thật với lớp `Money` chỉ có một trường `int`:

```text
plainClass() [X] expected: <Money@75f5fd58> but was: <Money@37b70343>
```
 Muốn so nội dung, ghi đè `equals` và `hashCode`, dùng record, hoặc dùng so sánh đệ quy của AssertJ ở ghi chú 4.

`assertTrue` cho thông báo lỗi kém hơn:

```text
assertTrue(u.age() >= 18)             expected: <true> but was: <false>
assertEquals(18, u.age())             expected: <18> but was: <17>
```

Chọn assertion **cụ thể nhất** để thông báo lỗi nói được nhiều nhất.

---

## 1.3 Số thực

```java
@Test void doubles()      { assertEquals(0.3, 0.1 + 0.2); }
@Test void doublesDelta() { assertEquals(0.3, 0.1 + 0.2, 1e-9); }
```

Kết quả thật:

```text
doubles() [X] expected: <0.3> but was: <0.30000000000000004>
doublesDelta() [OK]
```

Số thực có sai số làm tròn. Luôn so với **độ lệch cho phép**, tham số thứ ba. Với tiền, dùng `BigDecimal` hoặc số nguyên đơn vị nhỏ nhất.

---

## 1.4 Mảng và danh sách

Mảng **không** ghi đè `equals`. Dùng `assertEquals` với hai mảng cùng nội dung, kết quả thật:

```text
arraysWithEquals() [X] expected: [I@5f4d427e<[1, 2]> but was: [I@10c8f62<[1, 2]>
```

Nội dung giống hệt nhưng test hỏng, vì so địa chỉ. Dùng đúng assertion:

```java
assertArrayEquals(new int[]{1, 2, 3}, new int[]{1, 2, 4});
assertIterableEquals(List.of(1, 2), List.of(1, 3));
```

Kết quả thật, thông báo chỉ rõ vị trí khác nhau:

```text
arrays() [X] array contents differ at index [2], expected: <3> but was: <4>
lists()  [X] iterable contents differ at index [1], expected: <2> but was: <3>
```

`List` đã ghi đè `equals`, nên `assertEquals(List.of(1, 2), List.of(1, 2))` cũng qua. `assertIterableEquals` có lợi ở thông báo lỗi và dùng được với mọi `Iterable`.

---

## 1.5 Cùng đối tượng

```java
@Test void same() { assertSame(new String("a"), new String("a")); }
```

Kết quả thật:

```text
same() [X] expected: java.lang.String@61861a29<a> but was: java.lang.String@31024624<a>
```

`assertSame` so `==`. Dùng khi cần chứng minh trả về **đúng đối tượng đó**, ví dụ cache trả lại cùng một instance.

---

## 1.6 Câu hỏi ôn tập

1. `assertEquals` dùng phương thức nào để so sánh?
2. Vì sao hai record cùng dữ liệu bằng nhau còn hai đối tượng lớp thường thì không?
3. Vì sao nên chọn `assertEquals(18, age)` thay cho `assertTrue(age == 18)`?
4. Vì sao `assertEquals(0.3, 0.1 + 0.2)` hỏng? Sửa thế nào?
5. Vì sao `assertEquals` với hai mảng cùng nội dung lại hỏng?
6. `assertSame` khác `assertEquals` thế nào? Khi nào dùng?
7. Sau một assertion hỏng, các dòng phía sau có chạy không?
