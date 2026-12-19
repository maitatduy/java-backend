# 4. Test flaky

## Mục lục

1. [Test flaky là gì](#41-test-flaky-là-gì)
2. [Trạng thái dùng chung khi chạy song song](#42-trạng-thái-dùng-chung-khi-chạy-song-song)
3. [Phụ thuộc thứ tự](#43-phụ-thuộc-thứ-tự)
4. [Phụ thuộc thời gian](#44-phụ-thuộc-thời-gian)
5. [Các nguyên nhân khác](#45-các-nguyên-nhân-khác)
6. [Xử lý test flaky](#46-xử-lý-test-flaky)
7. [Câu hỏi ôn tập](#47-câu-hỏi-ôn-tập)

---

## 4.1 Test flaky là gì

Test flaky là test **lúc qua lúc hỏng** mà code không đổi. Nó nguy hiểm vì:

- Mọi người quen bấm chạy lại, rồi bỏ qua cả lỗi thật.
- Pipeline CI đỏ ngẫu nhiên, chặn người khác.
- Khó tái hiện trên máy cá nhân.

Nguyên nhân gần như luôn là test vi phạm chữ **I** hoặc **R** của FIRST.

---

## 4.2 Trạng thái dùng chung khi chạy song song

```java
@Execution(ExecutionMode.CONCURRENT)
class SharedStateTest {
    static List<String> cart = new ArrayList<>();
    @BeforeEach void clear() { cart.clear(); }
    @RepeatedTest(20) void addOne() throws Exception {
        cart.add("x"); Thread.sleep(5);
        assertEquals(1, cart.size());
    }
}
```

Chạy ba lần với chạy song song bật, kết quả thật:

| Lần | Hỏng | Ví dụ thông báo |
|---|---|---|
| 1 | 10 trên 20 | `expected: <1> but was: <4>` |
| 2 | 8 trên 20 | `expected: <1> but was: <3>` |
| 3 | 6 trên 20 | `expected: <1> but was: <0>` |

Các test cùng thêm vào và xóa một danh sách `static`. Có lần còn `but was: <0>` vì test khác vừa `clear()`.

Sửa tốt nhất là **bỏ trạng thái dùng chung**: dùng trường instance, mỗi test một đối tượng mới. Không bỏ được thì khóa:

```java
@Execution(ExecutionMode.CONCURRENT)
@ResourceLock("cart")
class SharedStateTest { ... }
```

Kết quả thật, chạy hai lần: `20 tests successful`, `0 tests failed`.

---

## 4.3 Phụ thuộc thứ tự

```java
class Counter { static int count = 0; static void inc() { count++; } }

class OrderDependentTest {
    @Test void increments()   { Counter.inc(); assertEquals(1, Counter.count); }
    @Test void startsAtZero() { assertEquals(0, Counter.count); }
}
```

Kết quả thật với ba cách sắp thứ tự:

| Thứ tự | Kết quả |
|---|---|
| Mặc định | `startsAtZero` chạy trước, cả hai qua |
| `MethodOrderer$MethodName` | `increments` chạy trước, `startsAtZero() [X] expected: <0> but was: <1>` |
| `MethodOrderer$Random`, ba lần | Lần 1 qua, lần 2 và 3 hỏng |

Thứ tự mặc định của JUnit cố định nhưng **không hiển nhiên**. Thử đổi tên phương thức mà không sửa nội dung, kết quả thật:

| Tên hai test | Kết quả |
|---|---|
| `increments`, `startsAtZero` | Cả hai qua |
| `addsOne`, `startsAtZero` | `startsAtZero() [X] expected: <0> but was: <1>` |
| `incrementCounter`, `initialIsZero` | `initialIsZero() [X] expected: <0> but was: <1>` |

Chỉ đổi tên mà test hỏng. Test qua trước đó chỉ nhờ may mắn về thứ tự.

Cách phát hiện: thỉnh thoảng chạy với thứ tự ngẫu nhiên.

```text
--config junit.jupiter.testmethod.order.default=org.junit.jupiter.api.MethodOrderer$Random
```

Cách sửa: reset trạng thái trong `@BeforeEach`, hoặc tốt hơn là không dùng `static` có thể thay đổi.

---

## 4.4 Phụ thuộc thời gian

```java
class Coupon {
    private final Clock clock;
    Coupon(Clock clock) { this.clock = clock; }
    boolean isExpired(LocalDate expiry) { return LocalDate.now(clock).isAfter(expiry); }
}

static final LocalDate EXPIRY = LocalDate.of(2026, 12, 31);

@Test void systemClockToday() {
    assertFalse(new Coupon(Clock.systemDefaultZone()).isExpired(EXPIRY));
}
```

Test này qua hôm nay, ngày 19 tháng 12 năm 2026. Giả lập chạy lại vào đầu năm 2027 bằng `Clock.fixed`, kết quả thật:

```text
|   +-- systemClockNextYear() [X] expected: <false> but was: <true>
```

Test dùng đồng hồ hệ thống sẽ tự hỏng khi thời gian trôi qua. Sửa: test với đồng hồ cố định ở hai phía của mốc:

```java
@Test void fixedClockBefore() {
    Clock c = Clock.fixed(Instant.parse("2026-12-30T00:00:00Z"), ZoneOffset.UTC);
    assertFalse(new Coupon(c).isExpired(EXPIRY));
}
@Test void fixedClockAfter() {
    Clock c = Clock.fixed(Instant.parse("2027-01-01T00:00:00Z"), ZoneOffset.UTC);
    assertTrue(new Coupon(c).isExpired(EXPIRY));
}
```

Kết quả thật: cả hai `[OK]`, và sẽ luôn qua dù chạy vào năm nào.

Code nhận `Clock` qua constructor nên không cần mock `LocalDate.now()`, như đã nói ở [Mockito](../../05-mockito/notes/04-spies-bdd-and-best-practices.md).

---

## 4.5 Các nguyên nhân khác

| Nguyên nhân | Ví dụ | Cách sửa |
|---|---|---|
| Chờ bằng `Thread.sleep` | Chờ 100 ms cho luồng khác xong | Chờ theo điều kiện, `CountDownLatch`, `Future.get` |
| Mạng, dịch vụ ngoài | Gọi API thật | Mock, fake hoặc container riêng cho test |
| Thứ tự của `HashMap`, `HashSet` | So sánh `toString()` của set | So sánh nội dung, `containsExactlyInAnyOrder` |
| Múi giờ, ngôn ngữ máy | Định dạng ngày, số thập phân | Chỉ định `ZoneId`, `Locale` rõ ràng |
| Dữ liệu cơ sở dữ liệu dùng chung | Test trước để lại bản ghi | Mỗi test tự dọn, hoặc dùng transaction rollback |
| Timeout quá sát | `assertTimeout` 50 ms trên máy CI chậm | Nới timeout |

---

## 4.6 Xử lý test flaky

1. **Đừng bỏ qua**: ghi nhận ngay khi thấy test hỏng ngẫu nhiên.
2. **Tái hiện**: chạy lặp nhiều lần với `@RepeatedTest`, thứ tự ngẫu nhiên, chạy song song.
3. **Tìm nguyên nhân** theo bảng trên, sửa gốc thay vì thêm `sleep` hay tăng timeout.
4. Chưa sửa ngay được thì tạm `@Disabled("flaky: lý do, người phụ trách")` và theo dõi. Không để test flaky làm đỏ CI hằng ngày.
5. Tự động chạy lại test hỏng chỉ là biện pháp tạm, nó che vấn đề.

---

## 4.7 Câu hỏi ôn tập

1. Test flaky là gì? Vì sao nguy hiểm?
2. Vì sao `SharedStateTest` có lúc `but was: <0>`?
3. Hai cách sửa test dùng trạng thái `static` khi chạy song song.
4. Vì sao thứ tự mặc định của JUnit không đảm bảo test độc lập?
5. Phát hiện test phụ thuộc thứ tự thế nào?
6. Vì sao test dùng `Clock.systemDefaultZone()` sẽ tự hỏng? Sửa thế nào?
7. Kể bốn nguyên nhân khác gây test flaky.
8. Quy trình xử lý một test flaky.
