# 2. Ngoại lệ và thời gian

## Mục lục

1. [assertThrows](#21-assertthrows)
2. [assertThrowsExactly](#22-assertthrowsexactly)
3. [Không ném ngoại lệ](#23-không-ném-ngoại-lệ)
4. [Cách cũ với try catch](#24-cách-cũ-với-try-catch)
5. [assertTimeout](#25-asserttimeout)
6. [Câu hỏi ôn tập](#26-câu-hỏi-ôn-tập)

---

## 2.1 assertThrows

```java
ArithmeticException ex = assertThrows(ArithmeticException.class, () -> calc.divide(1, 0));
assertEquals("/ by zero", ex.getMessage());
```

- Tham số thứ hai là lambda `Executable`. Code nằm **trong** lambda mới được bắt.
- Trả về ngoại lệ đã bắt, dùng để kiểm tra thông báo hoặc thuộc tính.

Khi không có ngoại lệ, kết quả thật:

```text
throwsNothing() [X] Expected java.lang.IllegalStateException to be thrown, but nothing was thrown.
```

`assertThrows` chấp nhận cả **lớp con**. Test sau qua dù ném `IllegalArgumentException`:

```java
assertThrows(RuntimeException.class, () -> { throw new IllegalArgumentException("x"); });
```

---

## 2.2 assertThrowsExactly

Muốn đúng loại, không chấp nhận lớp con:

```java
assertThrowsExactly(RuntimeException.class, () -> { throw new IllegalArgumentException("x"); });
```

Kết quả thật:

```text
throwsExactly() [X] Unexpected exception type thrown,
    expected: <java.lang.RuntimeException> but was: <java.lang.IllegalArgumentException>
```

Thói quen tốt: dùng `assertThrows` với **loại cụ thể nhất** mong đợi. `assertThrows(Exception.class, ...)` gần như luôn qua, nên bắt được rất ít lỗi.

---

## 2.3 Không ném ngoại lệ

```java
assertDoesNotThrow(() -> parser.parse("2026-12-19"));
LocalDate d = assertDoesNotThrow(() -> parser.parse("2026-12-19"));
```

Một test không ném ngoại lệ thì vốn đã qua. `assertDoesNotThrow` hữu ích khi muốn **nói rõ ý định**, hoặc lấy giá trị trả về.

---

## 2.4 Cách cũ với try catch

Code JUnit 4 hay gặp:

```java
@Test void divideByZero() {
    try {
        calc.divide(1, 0);
    } catch (ArithmeticException e) {
    }
}
```

Test này **luôn qua**, kể cả khi `divide` không ném gì. Muốn đúng phải thêm `fail()` sau lời gọi. `assertThrows` gọn hơn và không thể quên.

---

## 2.5 assertTimeout

```java
assertTimeout(Duration.ofMillis(100), () -> Thread.sleep(300));
assertTimeoutPreemptively(Duration.ofMillis(100), () -> Thread.sleep(300));
```

Kết quả thật:

```text
timeout()    [X] execution exceeded timeout of 100 ms by 216 ms
timeoutPre() [X] execution timed out after 100 ms
```

| Phương thức | Cách làm |
|---|---|
| `assertTimeout` | Chờ code chạy **xong**, rồi báo vượt bao lâu |
| `assertTimeoutPreemptively` | Dừng code ngay khi hết giờ, chạy code trong luồng khác `junit-timeout-thread-1` |

`assertTimeoutPreemptively` chạy code ở luồng khác, nên code dựa vào `ThreadLocal` như transaction của Spring có thể hoạt động sai. Dùng `assertTimeout` trừ khi code có thể treo mãi.

Giới hạn thời gian cho **cả phương thức test** dùng `@Timeout`, xem phần 04.

---

## 2.6 Câu hỏi ôn tập

1. `assertThrows` trả về gì? Dùng giá trị đó để làm gì?
2. `assertThrows(RuntimeException.class, ...)` có qua khi ném `IllegalArgumentException` không?
3. Khi nào dùng `assertThrowsExactly`?
4. Vì sao `assertThrows(Exception.class, ...)` là test yếu?
5. Đoạn try catch rỗng trong test có vấn đề gì?
6. `assertTimeout` và `assertTimeoutPreemptively` khác nhau thế nào? Rủi ro của cách thứ hai?
