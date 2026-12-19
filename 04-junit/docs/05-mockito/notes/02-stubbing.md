# 2. Stubbing

## Mục lục

1. [when và thenReturn](#21-when-và-thenreturn)
2. [thenAnswer, thenThrow, nhiều lần gọi](#22-thenanswer-thenthrow-nhiều-lần-gọi)
3. [Phương thức void](#23-phương-thức-void)
4. [Argument matcher](#24-argument-matcher)
5. [Strict stubs](#25-strict-stubs)
6. [Câu hỏi ôn tập](#26-câu-hỏi-ôn-tập)

---

## 2.1 when và thenReturn

Stubbing là dạy mock **trả về gì** khi được gọi với tham số nào:

```java
@Test void placeSuccess() {
    when(pay.charge("an@mail.com", 100)).thenReturn(true);
    when(repo.save(any(Order.class))).thenAnswer(inv -> inv.getArgument(0));

    Order o = service.place("an@mail.com", 100);

    assertThat(o.email()).isEqualTo("an@mail.com");
}
```

Test qua. Cấu trúc **Arrange, Act, Assert**: stub, gọi code, kiểm tra.

---

## 2.2 thenAnswer, thenThrow, nhiều lần gọi

| Cách | Dùng khi |
|---|---|
| `thenReturn(v)` | Giá trị cố định |
| `thenAnswer(inv -> ...)` | Giá trị tính từ tham số, ví dụ trả lại chính đối tượng được lưu |
| `thenThrow(ex)` | Giả lập lỗi |
| `thenReturn(a, b)` | Lần gọi đầu trả `a`, các lần sau trả `b` |

```java
when(repo.findById("x")).thenThrow(new RuntimeException("db down"));
assertThatThrownBy(() -> service.totalOf("x")).hasMessage("db down");   // qua

when(pay.charge(anyString(), anyInt())).thenReturn(false, true);
```

Kết quả thật của ba lần gọi liên tiếp:

```text
lan1=false lan2=true lan3=true
```

Giá trị cuối được lặp lại cho mọi lần gọi tiếp theo.

---

## 2.3 Phương thức void

`when(mail.send(...))` không biên dịch được vì `send` trả về `void`. Dùng dạng `do...when`:

```java
doThrow(new RuntimeException("smtp loi")).when(mail).send(anyString(), anyString());
assertThatThrownBy(() -> service.place("an@mail.com", 100)).hasMessage("smtp loi");   // qua
```

| Dạng | Dùng cho |
|---|---|
| `doThrow(ex).when(mock).method(...)` | Void ném lỗi |
| `doNothing().when(mock).method(...)` | Void không làm gì, thường dùng với spy |
| `doReturn(v).when(mock).method(...)` | Spy, ghi chú 4 |
| `doAnswer(inv -> ...).when(mock).method(...)` | Void cần tác dụng phụ |

---

## 2.4 Argument matcher

| Matcher | Khớp |
|---|---|
| `any()`, `any(Order.class)` | Mọi giá trị, đúng kiểu |
| `anyString()`, `anyInt()` | Mọi chuỗi khác null, mọi số |
| `eq(v)` | Bằng `v` |
| `startsWith("Don hang ")` | Chuỗi bắt đầu bằng |
| `argThat(o -> o.total() > 0)` | Điều kiện tự viết |

Quy tắc: đã dùng matcher cho một tham số thì **mọi** tham số phải dùng matcher.

```java
when(pay.charge("an@mail.com", anyInt())).thenReturn(true);
```

Kết quả thật:

```text
Invalid use of argument matchers!
2 matchers expected, 1 recorded:
This exception may occur if matchers are combined with raw values:
    //incorrect:
    someMethod(any(), "raw String");
When using matchers, all arguments have to be provided by matchers.
```

Sửa: `when(pay.charge(eq("an@mail.com"), anyInt()))`.

---

## 2.5 Strict stubs

`MockitoExtension` bật chế độ **strict stubs** mặc định. Hai lỗi giúp phát hiện test viết sai.

**Stub không dùng tới**:

```java
@Test void unnecessaryStub() {
    when(pay.charge(anyString(), anyInt())).thenReturn(true);
    assertThatThrownBy(() -> service.place("an@mail.com", 0)).isInstanceOf(IllegalArgumentException.class);
}
```

Kết quả thật:

```text
Unnecessary stubbings detected.
Clean & maintainable test code requires zero unnecessary code.
Following stubbings are unnecessary (click to navigate to relevant line of code):
  1. -> at OrderServiceTest.unnecessaryStub(OrderServiceTest.java:40)
```

Với `total = 0`, code ném lỗi trước khi gọi `charge`, nên stub là thừa.

**Gọi với tham số khác stub**:

```java
when(pay.charge("an@mail.com", 100)).thenReturn(true);
service.place("binh@mail.com", 100);
```

Kết quả thật:

```text
PotentialStubbingProblem:
Strict stubbing argument mismatch. Please check:
 - this invocation of 'charge' method:
    pay.charge("binh@mail.com", 100);
 - has following stubbing(s) with different arguments:
    1. pay.charge("an@mail.com", 100); stubbed with: [Returns: true]
```

Không có strict stubs, `charge` âm thầm trả `false` và test hỏng với lỗi khó hiểu hơn.

Khi thật sự cần stub không bắt buộc dùng, ví dụ stub chung trong `@BeforeEach`, dùng `lenient()`:

```java
lenient().when(pay.charge(anyString(), anyInt())).thenReturn(true);
```

Test tương tự `unnecessaryStub` khi dùng `lenient()`, kết quả thật: `lenientStub() [OK]`.

---

## 2.6 Câu hỏi ôn tập

1. Stubbing là gì? Viết stub cho `pay.charge` trả về `true`.
2. Khi nào dùng `thenAnswer`? Trả lại chính tham số thế nào?
3. `thenReturn(false, true)` cho kết quả gì ở lần gọi thứ ba?
4. Stub phương thức `void` ném lỗi thế nào?
5. Vì sao `charge("an@mail.com", anyInt())` lỗi? Sửa thế nào?
6. Strict stubs phát hiện hai loại lỗi nào?
7. Khi nào dùng `lenient()`?
