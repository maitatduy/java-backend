# 3. Verification

## Mục lục

1. [verify](#31-verify)
2. [Số lần gọi](#32-số-lần-gọi)
3. [Không có tương tác](#33-không-có-tương-tác)
4. [ArgumentCaptor](#34-argumentcaptor)
5. [Thứ tự gọi](#35-thứ-tự-gọi)
6. [Verify hay assert](#36-verify-hay-assert)
7. [Câu hỏi ôn tập](#37-câu-hỏi-ôn-tập)

---

## 3.1 verify

Stubbing quyết định mock **trả về gì**. Verification kiểm tra code **đã gọi mock thế nào**. Cần thiết khi tác dụng của code là một lời gọi ra ngoài, như gửi email.

```java
verify(mail).send(eq("an@mail.com"), startsWith("Don hang "));
```

Gọi sai tham số, kết quả thật:

```text
Wanted but not invoked:
pay.charge("an@mail.com", 999);
-> at MoreMockTest.verifyArgs(MoreMockTest.java:41)

However, there was exactly 1 interaction with this mock:
pay.charge("an@mail.com", 100);
-> at OrderService.place(Shop.java:15)
```

Thông báo cho thấy cả lời gọi mong đợi và lời gọi thật.

---

## 3.2 Số lần gọi

| Cách viết | Nghĩa |
|---|---|
| `verify(m).x()` | Đúng một lần, tương đương `times(1)` |
| `verify(m, times(2)).x()` | Đúng hai lần |
| `verify(m, never()).x()` | Không lần nào |
| `verify(m, atLeastOnce()).x()` | Ít nhất một lần |
| `verify(m, atMost(3)).x()` | Nhiều nhất ba lần |

```java
verify(mail, times(2)).send(anyString(), anyString());
```

Kết quả thật khi chỉ gửi một lần:

```text
TooFewActualInvocations:
mail.send(<any string>, <any string>);
Wanted 2 times:
-> at OrderServiceTest.wrongVerify(OrderServiceTest.java:47)
But was 1 time:
-> at OrderService.place(Shop.java:17)
```

---

## 3.3 Không có tương tác

Thanh toán thất bại thì không được lưu đơn và không gửi email:

```java
@Test void paymentFails() {
    when(pay.charge(anyString(), anyInt())).thenReturn(false);
    assertThatThrownBy(() -> service.place("an@mail.com", 100)).isInstanceOf(IllegalStateException.class);
    verify(repo, never()).save(any());
    verifyNoInteractions(mail);
}
```

Test qua.

| Phương thức | Kiểm tra |
|---|---|
| `verifyNoInteractions(m)` | Mock không hề được gọi |
| `verifyNoMoreInteractions(m)` | Mọi lời gọi tới mock đã được `verify` hết |

Dùng `verifyNoMoreInteractions` ở mọi test làm test **giòn**: thêm một lời gọi log vô hại cũng làm test hỏng. Chỉ dùng khi lời gọi thừa thật sự là lỗi.

---

## 3.4 ArgumentCaptor

`OrderService` tạo `Order` bên trong với `id` ngẫu nhiên. Muốn kiểm tra đối tượng đó, **bắt** tham số lại:

```java
@Captor ArgumentCaptor<Order> orderCaptor;

@Test void placeSuccess() {
    when(pay.charge("an@mail.com", 100)).thenReturn(true);
    when(repo.save(any(Order.class))).thenAnswer(inv -> inv.getArgument(0));

    service.place("an@mail.com", 100);

    verify(repo).save(orderCaptor.capture());
    assertThat(orderCaptor.getValue().total()).isEqualTo(100);
}
```

Test qua. `getValue()` lấy lần gọi cuối, `getAllValues()` lấy mọi lần.

Không dùng captor trong `when(...)`. Captor dùng với `verify`.

---

## 3.5 Thứ tự gọi

Phải trừ tiền trước, rồi lưu, rồi mới gửi email:

```java
InOrder io = Mockito.inOrder(pay, repo, mail);
io.verify(pay).charge(anyString(), anyInt());
io.verify(repo).save(any());
io.verify(mail).send(anyString(), anyString());
```

Test qua. Chỉ dùng `InOrder` khi thứ tự là yêu cầu nghiệp vụ.

---

## 3.6 Verify hay assert

| Tình huống | Kiểm tra bằng |
|---|---|
| Code trả về giá trị | Assert giá trị trả về |
| Code thay đổi trạng thái đối tượng | Assert trạng thái |
| Tác dụng duy nhất là gọi ra ngoài: email, thông báo | `verify` |
| Code không được gọi ra ngoài | `never()`, `verifyNoInteractions` |

Không `verify` những lời gọi đã được stub và kết quả đã được assert. Ví dụ không cần `verify(pay).charge(...)` khi đã thấy đơn hàng được tạo, vì đơn chỉ được tạo khi `charge` trả `true`.

---

## 3.7 Câu hỏi ôn tập

1. Stubbing và verification khác nhau thế nào?
2. Đọc thông báo `Wanted but not invoked ... However, there was exactly 1 interaction`.
3. Kể năm cách chỉ định số lần gọi.
4. `verifyNoInteractions` khác `verifyNoMoreInteractions` thế nào? Rủi ro của cái thứ hai?
5. Khi nào cần `ArgumentCaptor`? `getValue` và `getAllValues` khác nhau thế nào?
6. Khi nào dùng `InOrder`?
7. Khi nào nên assert, khi nào nên verify?
