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
├── 05-mockito/
├── 06-build-tools-and-coverage/
└── 07-test-design-and-best-practices/
    ├── theory/
    │   ├── cart-fake-vs-mock/       CartService, InMemoryProductRepository, hai cách test
    │   ├── password-tdd/            từng vòng red, green, refactor trong lịch sử commit
    │   └── flaky-gallery/           SharedStateTest, OrderDependentTest, CouponTest
    └── exercises/
        ├── ex01-aaa-rewrite/
        ├── ex02-one-behaviour/
        ├── ex03-naming/
        ├── ex04-test-smells/
        ├── ex05-in-memory-fake/
        ├── ex06-brittle-test/
        ├── ex07-tdd-discount/
        ├── ex08-clock/
        ├── ex09-find-flaky/
        └── ex10-find-bug/
```

---

## 5.2 Nội dung từng dự án

| Dự án | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `cart-fake-vs-mock` | Ghi chú 2 | Refactor `CartService`, test mock hỏng, test fake vẫn qua |
| `password-tdd` | Ghi chú 3 | Mỗi bước red, green, refactor là một commit |
| `flaky-gallery` | Ghi chú 4 | Ba loại flaky, mỗi loại có bản hỏng và bản đã sửa |

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| Test hỏng nhưng không biết hành vi nào sai | Một test kiểm tra nhiều hành vi | Tách test |
| Báo cáo chỉ thấy `test1 [X]` | Tên test vô nghĩa | Đặt tên theo hành vi |
| Refactor xong hàng loạt test hỏng dù code đúng | Mock và `verify` chi tiết cài đặt | Fake, kiểm tra kết quả thay vì cách gọi |
| Test qua ngay khi vừa viết, trước khi có code | Test không kiểm tra gì | Thấy test hỏng trước, TDD |
| Đổi tên phương thức test thì test khác hỏng | Phụ thuộc thứ tự | Bỏ `static` thay đổi được, reset trong `@BeforeEach` |
| Test hỏng ngẫu nhiên khi chạy song song | Trạng thái dùng chung | Trường instance, `@ResourceLock` |
| Test tự hỏng sau một ngày nhất định | Dùng đồng hồ hệ thống | `Clock.fixed` |
| Test hỏng trên CI, qua trên máy | Múi giờ, ngôn ngữ, tốc độ máy | `ZoneId`, `Locale` rõ ràng, nới timeout |

---

## 5.4 Thử nhanh với dòng lệnh

```text
mvn test -Djunit.jupiter.testmethod.order.default='org.junit.jupiter.api.MethodOrderer$Random'
java -jar junit-platform-console-standalone-6.1.3.jar execute -cp out --scan-classpath --config junit.jupiter.execution.parallel.enabled=true
```

---

## 5.5 Bài tập

1. **Viết lại theo AAA**: lấy ba test cũ của bạn, tách rõ Arrange, Act, Assert bằng dòng trống.

2. **Một hành vi mỗi test**: tách `testShippingFee` đang kiểm tra năm vùng giao hàng thành các test riêng hoặc một test tham số hóa.

3. **Đặt tên**: đổi tên mười test kiểu `test1`, `testCalc` theo hành vi mong đợi.

4. **Test smell**: tìm trong một dự án test có `if`, vòng lặp, `catch` rỗng hoặc không có assertion. Sửa lại.

5. **Fake**: viết `InMemoryUserRepository` cho interface `UserRepository` có `save`, `findByEmail`, `existsByEmail`. Dùng nó để test `RegisterService`.

6. **Test giòn**: viết `ReportService` dùng `findById` trong vòng lặp, test bằng mock và bằng fake. Refactor sang `findAllById`, ghi lại test nào hỏng.

7. **TDD**: dùng TDD xây `DiscountCalculator`: dưới 100 không giảm, từ 100 giảm 5%, từ 1000 giảm 10%, thành viên giảm thêm 2%. Commit mỗi bước.

8. **Clock**: viết `SubscriptionService.daysLeft` nhận `Clock`. Test ngày cuối cùng, ngày hết hạn, và năm nhuận.

9. **Tìm flaky**: chạy bộ test của bạn năm lần với thứ tự ngẫu nhiên và chạy song song. Ghi lại test nào hỏng và nguyên nhân.

10. **Tìm bug**: lớp test sau có năm vấn đề, hãy tìm và sửa:

```java
class UserServiceTest {
    static UserService service = new UserService(new InMemoryUserRepository());

    @Test void test1() {
        service.register("an@mail.com");
        assertEquals(1, service.count());
        service.register("an@mail.com");
        assertEquals(1, service.count());
        assertTrue(service.isTrial("an@mail.com"));
    }

    @Test void test2() {
        assertEquals(0, service.count());
    }

    @Test void trialEndsAfter30Days() {
        User u = service.find("an@mail.com");
        assertEquals(LocalDate.now().plusDays(30), u.trialEnd());
    }
}
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Arrange Act Assert, một hành vi mỗi test, đặt tên, FIRST, test smell.
- Kim tự tháp test, trường phái cổ điển và mockist, fake hay mock, test giòn.
- Ba bước TDD, vì sao phải thấy test hỏng trước, lợi ích và giới hạn.
- Nguyên nhân test flaky: trạng thái dùng chung, thứ tự, thời gian, và cách sửa từng loại.
