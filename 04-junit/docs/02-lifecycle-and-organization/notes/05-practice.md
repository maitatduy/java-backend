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
└── 02-lifecycle-and-organization/
    ├── theory/
    │   ├── lifecycle-demo/          LifeTest in thứ tự constructor và vòng đời
    │   └── cart-nested/             CartTest với @Nested cho từng tình huống
    └── exercises/
        ├── ex01-print-lifecycle/
        ├── ex02-instance-per-test/
        ├── ex03-per-class/
        ├── ex04-before-all-static/
        ├── ex05-display-names/
        ├── ex06-nested-cart/
        ├── ex07-tags/
        ├── ex08-order/
        ├── ex09-surefire-naming/
        └── ex10-find-bug/
```

---

## 5.2 Nội dung từng dự án

| Dự án | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `lifecycle-demo` | Ghi chú 1, 2 | Thứ tự chạy, mỗi test một instance, so sánh với `PER_CLASS` |
| `cart-nested` | Ghi chú 3, 4 | `@Nested` cho giỏ rỗng, có hàng, đã thanh toán, `@DisplayName`, `@Tag` |

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `@BeforeAll method ... must be static`, không test nào chạy | `@BeforeAll` không static | Thêm `static` hoặc `PER_CLASS` |
| `Inner class ... will not be executed` | Lớp trong thiếu `@Nested` | Thêm `@Nested` |
| Test qua khi chạy riêng, hỏng khi chạy cùng | Dùng chung trường static | Khởi tạo lại mỗi test |
| Với `PER_CLASS`, test sau thấy dữ liệu của test trước | Trường instance được chia sẻ | Reset trong `@BeforeEach` |
| Maven không chạy lớp `PriceCheck` | Tên không khớp mẫu Surefire | Đặt tên kết thúc bằng `Test` |
| Test chạy không theo thứ tự viết | Thứ tự mặc định | Bỏ phụ thuộc thứ tự, hoặc `@TestMethodOrder` |
| `-Dgroups=slow` không chạy test nào | Sai tên tag, tag phân biệt hoa thường | Kiểm tra `@Tag` |

---

## 5.4 Thử nhanh với dòng lệnh

```text
mvn test -Dgroups=slow
mvn test -DexcludedGroups=db
java -jar junit-platform-console-standalone-6.1.3.jar execute -cp out --scan-classpath --include-tag slow --exclude-tag db
java -jar junit-platform-console-standalone-6.1.3.jar execute -cp out --select-class LifeTest
```

---

## 5.5 Bài tập

1. **In vòng đời**: thêm `println` vào constructor và bốn phương thức vòng đời. Chạy ba test, vẽ lại thứ tự.

2. **Mỗi test một instance**: tạo trường `List<String> items = new ArrayList<>()`. Hai test cùng thêm phần tử và kiểm tra kích thước là 1. Giải thích vì sao cả hai qua.

3. **PER_CLASS**: thêm `@TestInstance(PER_CLASS)` vào bài 2. Quan sát test nào hỏng, sửa bằng `@BeforeEach`.

4. **BeforeAll không static**: viết một lớp có `@BeforeAll` không static, chạy cùng một lớp test đúng. Ghi lại số test chạy được.

5. **Tên hiển thị**: viết lại năm test với `@DisplayName` tiếng Việt, rồi thử `ReplaceUnderscores`.

6. **Giỏ hàng lồng nhau**: viết `CartTest` với ba lớp `@Nested`: giỏ rỗng, có một món, đã áp mã giảm giá. Mỗi lớp có `@BeforeEach` riêng.

7. **Tag**: gắn `fast`, `slow`, `db` cho sáu test. Chạy từng nhóm bằng Maven và console launcher.

8. **Thứ tự**: viết ba test chạy theo `@Order`. Đổi sang `MethodOrderer.Random` và chạy vài lần.

9. **Quy tắc tên**: tạo năm lớp test với tên khác nhau như mục 4.5. Ghi lại lớp nào chạy với Maven, lớp nào chạy với Gradle.

10. **Tìm bug**: lớp test sau có năm vấn đề, hãy tìm và sửa:

```java
class AccountTests {
    static Account account = new Account(100);

    @BeforeAll
    void connect() { db = Database.connect(); }

    @Test
    void test1() {
        account.withdraw(30);
        assertEquals(70, account.balance());
    }

    @Test
    void test2() {
        account.deposit(50);
        assertEquals(150, account.balance());
    }

    class WhenLocked {
        @Test void cannotWithdraw() {
            account.lock();
            assertThrows(IllegalStateException.class, () -> account.withdraw(1));
        }
    }

    @Test @Disabled
    void transfer() { }
}
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Bốn annotation vòng đời, thứ tự chạy, mỗi test một instance.
- `PER_CLASS`, lỗi `@BeforeAll` không static làm dừng cả engine.
- Đặt tên test, `@DisplayName`, `ReplaceUnderscores`, `@Nested`, `TestInfo`.
- `@Disabled`, `@Tag` và chạy theo tag, `@TestMethodOrder`, quy tắc tên lớp của Surefire.
