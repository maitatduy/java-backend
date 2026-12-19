# 4. Đọc kết quả test

## Mục lục

1. [Các trạng thái của test](#41-các-trạng-thái-của-test)
2. [Test hỏng vì assertion](#42-test-hỏng-vì-assertion)
3. [Test hỏng vì ngoại lệ](#43-test-hỏng-vì-ngoại-lệ)
4. [Failure và error trong Maven](#44-failure-và-error-trong-maven)
5. [Đọc stack trace](#45-đọc-stack-trace)
6. [Câu hỏi ôn tập](#46-câu-hỏi-ôn-tập)

---

## 4.1 Các trạng thái của test

Ký hiệu của console launcher với `--details-theme=ascii`:

| Ký hiệu | Trạng thái | Nghĩa |
|---|---|---|
| `[OK]` | Successful | Test qua |
| `[X]` | Failed | Assertion sai hoặc có ngoại lệ |
| `[S]` | Skipped | Bị bỏ qua trước khi chạy, ví dụ `@Disabled` |
| `[A]` | Aborted | Bắt đầu chạy rồi dừng vì giả định không đúng, phần 04 |

Bảng tổng kết thật cuối lần chạy:

```text
[         4 tests found           ]
[         0 tests skipped         ]
[         4 tests started         ]
[         0 tests aborted         ]
[         2 tests successful      ]
[         2 tests failed          ]
```

---

## 4.2 Test hỏng vì assertion

```java
@Test
void addIsWrong() {
    assertEquals(6, calc.add(2, 3), "2 + 3 phai bang 6");
}
```

Kết quả thật:

```text
|   +-- addIsWrong() [X] 2 + 3 phai bang 6 ==> expected: <6> but was: <5>

=> org.opentest4j.AssertionFailedError: 2 + 3 phai bang 6 ==> expected: <6> but was: <5>
   org.junit.jupiter.api.Assertions.assertEquals(Assertions.java:601)
   CalculatorTest.addIsWrong(CalculatorTest.java:19)
```

- `expected` là tham số đầu, `actual` là tham số thứ hai. Đảo thứ tự thì thông báo đọc ngược nghĩa.
- Thông báo tùy chọn đứng trước `==>`.
- `AssertionFailedError` thuộc thư viện `opentest4j`, dùng chung giữa các framework test.

---

## 4.3 Test hỏng vì ngoại lệ

```java
@Test
void crash() {
    calc.divide(1, 0);
}
```

Kết quả thật:

```text
|   +-- crash() [X] / by zero

=> java.lang.ArithmeticException: / by zero
   Calculator.divide(CalculatorTest.java:6)
   CalculatorTest.crash(CalculatorTest.java:30)
```

Ngoại lệ không được bắt làm test hỏng. Console launcher và JUnit Platform xếp cả hai loại vào `failed`.

---

## 4.4 Failure và error trong Maven

Surefire tách hai loại. Kết quả thật với một test assertion sai và một test ném `NumberFormatException`:

```text
[ERROR] Tests run: 4, Failures: 1, Errors: 1, Skipped: 0, Time elapsed: 0.154 s <<< FAILURE! -- in shop.TaggedTest
[ERROR] Failures:
[ERROR]   TaggedTest.failing:6 expected: <2> but was: <3>
[ERROR] Errors:
[ERROR]   TaggedTest.crash:7 NumberFormat For input string: "abc"
```

| Loại | Nguyên nhân | Thường nghĩa là |
|---|---|---|
| Failure | `AssertionError` | Code chạy được nhưng cho kết quả sai |
| Error | Ngoại lệ khác | Code hoặc test bị lỗi lúc chạy, ví dụ null, dữ liệu sai |

---

## 4.5 Đọc stack trace

Quy tắc đọc:

1. Dòng đầu: loại lỗi và thông báo.
2. Tìm dòng đầu tiên thuộc **code của bạn**, bỏ qua dòng `org.junit`, `java.`.
3. Dòng thuộc lớp test cho biết assertion hoặc lời gọi nào hỏng.
4. Dòng thuộc lớp chính cho biết lỗi xảy ra ở đâu trong code.

Ví dụ ở mục 4.3: `Calculator.divide` dòng 6 là nơi chia cho 0, `CalculatorTest.crash` dòng 30 là test đã gọi nó.

---

## 4.6 Câu hỏi ôn tập

1. Bốn trạng thái của test là gì? `Skipped` khác `Aborted` thế nào?
2. Đọc thông báo `2 + 3 phai bang 6 ==> expected: <6> but was: <5>`.
3. Đảo thứ tự `expected` và `actual` gây hậu quả gì?
4. Ngoại lệ không được bắt trong test dẫn tới gì?
5. Surefire phân biệt Failure và Error thế nào?
6. Đọc stack trace theo những bước nào?
