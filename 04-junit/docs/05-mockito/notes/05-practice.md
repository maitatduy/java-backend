# 5. Thực hành

## Mục lục

1. [Cấu trúc thư mục gợi ý](#51-cấu-trúc-thư-mục-gợi-ý)
2. [Nội dung từng dự án](#52-nội-dung-từng-dự-án)
3. [Lỗi thường gặp](#53-lỗi-thường-gặp)
4. [Thử nhanh với dòng lệnh](#54-thử-nhanh-với-dòng-lệnh)
5. [Bài tập](#55-bài-tập)
6. [Tự kiểm tra](#56-tự-kiểm-tra)

---

## 5.1 Cấu trúc thư mục gợi ý

```text
04-junit/practice/
├── 00-introduction/
├── 01-assertions/
├── 02-lifecycle-and-organization/
├── 03-parameterized-tests/
├── 04-conditions-and-extensions/
└── 05-mockito/
    ├── theory/
    │   ├── order-service/           OrderService, ba interface, OrderServiceTest
    │   └── mockito-pitfalls/        test minh họa strict stubs, matcher, spy
    └── exercises/
        ├── ex01-first-mock/
        ├── ex02-default-values/
        ├── ex03-then-answer/
        ├── ex04-void-and-throw/
        ├── ex05-matchers/
        ├── ex06-verify-times/
        ├── ex07-captor/
        ├── ex08-in-order/
        ├── ex09-clock-instead-of-static/
        └── ex10-find-bug/
```

---

## 5.2 Nội dung từng dự án

| Dự án | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `order-service` | Ghi chú 1 đến 3 | `@Mock`, `@InjectMocks`, stub, verify, captor, `InOrder`, thanh toán thất bại |
| `mockito-pitfalls` | Ghi chú 2, 4 | `UnnecessaryStubbingException`, `PotentialStubbingProblem`, matcher trộn, spy với `when` |

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `Cannot invoke ... because "this.repo" is null` | Thiếu `@ExtendWith(MockitoExtension.class)` | Thêm extension |
| `Unnecessary stubbings detected` | Stub không được dùng | Xóa stub, hoặc `lenient()` nếu có lý do |
| `Strict stubbing argument mismatch` | Code gọi với tham số khác stub | Sửa tham số stub hoặc code |
| `Invalid use of argument matchers!` | Trộn matcher với giá trị thường | Bọc giá trị bằng `eq(...)` |
| `Wanted but not invoked` | Không gọi, hoặc gọi với tham số khác | Đọc phần `However, there was` |
| `TooFewActualInvocations` | Số lần gọi ít hơn `times(n)` | Kiểm tra lại số lần mong đợi |
| `Index 5 out of bounds` khi stub spy | `when` gọi code thật | `doReturn(...).when(spy).method()` |
| `Cannot mock/spy class java.lang.String` | Mock kiểu không cho phép | Dùng giá trị thật |
| `when(mock.voidMethod())` không biên dịch | Phương thức void | `doThrow`, `doNothing`, `doAnswer` |
| Mock trả `null` gây `NullPointerException` | Quên stub | Stub đủ, hoặc kiểm tra giá trị mặc định |

---

## 5.4 Thử nhanh với dòng lệnh

```text
mvn test -Dtest=OrderServiceTest
mvn test -Dtest='OrderServiceTest#payment*'
mvn dependency:tree -Dincludes=org.mockito
```

---

## 5.5 Bài tập

1. **Mock đầu tiên**: viết `WeatherService` dùng interface `WeatherApi`. Stub API trả 35 độ, kiểm tra service trả lời "nong".

2. **Giá trị mặc định**: gọi mọi phương thức của một mock chưa stub có kiểu trả về `int`, `boolean`, `List`, `Optional`, `String`. Ghi lại kết quả.

3. **thenAnswer**: stub `repo.save` trả lại đối tượng với `id` được gán, như cơ sở dữ liệu thật làm.

4. **Void và lỗi**: `EmailSender.send` ném lỗi. Quyết định đơn hàng vẫn được lưu hay không, viết test chứng minh.

5. **Matcher**: viết stub dùng `argThat` chỉ trả `true` khi số tiền nhỏ hơn 10 triệu. Cố tình trộn matcher với giá trị thường để đọc lỗi.

6. **Số lần gọi**: viết `NotificationService` gửi thông báo cho danh sách người dùng. Verify số lần gửi đúng bằng số người, và `never()` khi danh sách rỗng.

7. **Captor**: kiểm tra đơn hàng được lưu có đúng email, tổng tiền, và `id` không rỗng.

8. **InOrder**: kiểm tra thứ tự trừ kho, thanh toán, lưu đơn.

9. **Thay mock static**: viết `CouponService.isExpired` dùng `LocalDate.now()`. Viết test bằng `mockStatic`, rồi sửa thiết kế để nhận `Clock` và viết lại test không cần mock static.

10. **Tìm bug**: lớp test sau có năm vấn đề, hãy tìm và sửa:

```java
class OrderServiceTest {
    @Mock PaymentGateway pay;
    @Mock EmailSender mail;
    @Mock OrderRepository repo;
    @InjectMocks OrderService service;

    @Test void place() {
        when(pay.charge("an@mail.com", anyInt())).thenReturn(true);
        when(mail.send(anyString(), anyString())).thenReturn(null);
        service.place("an@mail.com", 100);
        verify(pay).charge("an@mail.com", 100);
    }

    @Test void negativeTotal() {
        when(pay.charge(anyString(), anyInt())).thenReturn(true);
        assertThrows(IllegalArgumentException.class, () -> service.place("an@mail.com", -1));
    }

    @Test void order() {
        Order o = mock(Order.class);
        when(o.total()).thenReturn(100);
        assertEquals(100, o.total());
    }
}
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Vì sao cần mock, năm loại test double, thiết kế dễ test.
- `@Mock`, `@InjectMocks`, `MockitoExtension`, giá trị mặc định, giới hạn.
- `thenReturn`, `thenAnswer`, `thenThrow`, `doThrow`, matcher, strict stubs, `lenient`.
- `verify`, số lần gọi, `verifyNoInteractions`, captor, `InOrder`, verify hay assert.
- Spy và `doReturn`, `mockStatic`, BDD, khi nào không nên mock.
