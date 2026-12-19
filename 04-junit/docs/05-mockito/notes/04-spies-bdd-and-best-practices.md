# 4. Spy, BDD và thực hành tốt

## Mục lục

1. [Spy](#41-spy)
2. [when và doReturn với spy](#42-when-và-doreturn-với-spy)
3. [Mock phương thức static](#43-mock-phương-thức-static)
4. [Cú pháp BDD](#44-cú-pháp-bdd)
5. [Khi nào không nên mock](#45-khi-nào-không-nên-mock)
6. [Câu hỏi ôn tập](#46-câu-hỏi-ôn-tập)

---

## 4.1 Spy

Spy bọc một đối tượng **thật**. Phương thức chưa stub gọi code thật:

```java
List<String> list = spy(new ArrayList<>());
list.add("a");
doReturn(100).when(list).size();
System.out.println("spy get0=" + list.get(0) + " size=" + list.size());
verify(list).add("a");
```

Kết quả thật:

```text
spy get0=a size=100
```

`get(0)` chạy code thật trả `"a"`, `size()` bị ghi đè trả `100`.

| | Mock | Spy |
|---|---|---|
| Phương thức chưa stub | Trả giá trị mặc định | Gọi code thật |
| Tạo từ | Lớp hoặc interface | Đối tượng có sẵn |

Spy thường là dấu hiệu lớp quá lớn, cần ghi đè một phần. Dùng ít.

---

## 4.2 when và doReturn với spy

```java
List<String> list = spy(new ArrayList<>());
when(list.get(5)).thenReturn("x");
```

Kết quả thật:

```text
spyWhen() [X] Index 5 out of bounds for length 0
```

`when(list.get(5))` **gọi thật** `get(5)` trước khi stub, nên danh sách rỗng ném lỗi. Với spy, dùng `doReturn`:

```java
doReturn("x").when(list).get(5);
assertThat(list.get(5)).isEqualTo("x");   // qua
```

---

## 4.3 Mock phương thức static

```java
try (MockedStatic<TaxCalc> m = mockStatic(TaxCalc.class)) {
    m.when(TaxCalc::rate).thenReturn(5);
    assertEquals(5, TaxCalc.rate());
}
assertEquals(10, TaxCalc.rate());
```

Test qua. Mock static chỉ có hiệu lực **trong khối** try-with-resources.

Cần mock static thường vì code gọi thẳng `LocalDate.now()`, `UUID.randomUUID()`. Cách tốt hơn là truyền `Clock` hoặc một interface sinh id vào constructor, khi đó không cần mock static.

---

## 4.4 Cú pháp BDD

Phong cách **Given, When, Then** dùng `BDDMockito`:

```java
import static org.mockito.BDDMockito.*;

@Test void bdd() {
    given(pay.charge(anyString(), anyInt())).willReturn(true);
    given(repo.save(any())).willAnswer(inv -> inv.getArgument(0));

    service.place("an@mail.com", 100);

    then(mail).should().send(eq("an@mail.com"), anyString());
}
```

Test qua.

| Mockito | BDDMockito |
|---|---|
| `when(...).thenReturn(...)` | `given(...).willReturn(...)` |
| `verify(m).x()` | `then(m).should().x()` |
| `verify(m, never()).x()` | `then(m).should(never()).x()` |

Hai cách tương đương. Chọn một cách và dùng thống nhất trong dự án.

---

## 4.5 Khi nào không nên mock

| Không nên mock | Lý do | Thay bằng |
|---|---|---|
| Value object, record, DTO | Tạo đối tượng thật dễ hơn | `new Order(...)` |
| Lớp đang được test | Không còn test code thật | Test trực tiếp |
| `List`, `Map` | Đối tượng thật đã đủ | Collection thật |
| Thư viện bên ngoài không thuộc về bạn | Mock theo hiểu biết của bạn, có thể sai với thực tế | Bọc trong interface của bạn và mock interface đó, kèm test tích hợp |
| Mọi thứ | Test gắn chặt cài đặt, refactor là hỏng | Chỉ mock ranh giới: cơ sở dữ liệu, mạng, thời gian |

Dấu hiệu mock quá nhiều:

- Phần stub dài hơn phần kiểm tra.
- Test `verify` từng lời gọi nội bộ.
- Đổi cách cài đặt mà không đổi hành vi cũng làm test hỏng.

---

## 4.6 Câu hỏi ôn tập

1. Spy khác mock thế nào?
2. Vì sao `when(list.get(5))` trên spy rỗng ném lỗi? Sửa thế nào?
3. Mock static có hiệu lực trong phạm vi nào?
4. Cách thiết kế nào giúp không phải mock `LocalDate.now()`?
5. Viết lại một test bằng `given`, `then(...).should()`.
6. Kể bốn thứ không nên mock và lý do.
7. Dấu hiệu nào cho thấy test mock quá nhiều?
