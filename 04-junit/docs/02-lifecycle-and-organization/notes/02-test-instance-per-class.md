# 2. Instance theo lớp

## Mục lục

1. [Lỗi @BeforeAll không static](#21-lỗi-beforeall-không-static)
2. [TestInstance PER_CLASS](#22-testinstance-per_class)
3. [Khi nào dùng PER_CLASS](#23-khi-nào-dùng-per_class)
4. [Câu hỏi ôn tập](#24-câu-hỏi-ôn-tập)

---

## 2.1 Lỗi @BeforeAll không static

```java
class BadBeforeAllTest {
    @BeforeAll void init() {}
    @Test void t() {}
}
```

Kết quả thật khi chạy cùng nhiều lớp test khác:

```text
+-- JUnit Jupiter [X] TestEngine with ID 'junit-jupiter' encountered a critical issue during test discovery:
|     (1) [ERROR] @BeforeAll method 'void BadBeforeAllTest.init()' must be static
|                 unless the test class is annotated with @TestInstance(Lifecycle.PER_CLASS).

[         8 containers found      ]
[        10 tests found           ]
[         0 tests successful      ]
```

Điều quan trọng: ở JUnit 6, lỗi này là **lỗi phát hiện test nghiêm trọng**. Cả engine Jupiter dừng, **không test nào chạy**, kể cả các lớp test khác hoàn toàn đúng. Một lớp viết sai làm hỏng cả lần chạy.

---

## 2.2 TestInstance PER_CLASS

```java
@TestInstance(TestInstance.Lifecycle.PER_CLASS)
class PerClassTest {
    int counter = 0;
    @BeforeAll void init() { System.out.println("PerClass BeforeAll non-static OK"); }
    @Test void a() { counter++; System.out.println("a counter=" + counter); }
    @Test void b() { counter++; System.out.println("b counter=" + counter); }
}
```

Kết quả thật:

```text
PerClass BeforeAll non-static OK
a counter=1
b counter=2
```

| | `PER_METHOD`, mặc định | `PER_CLASS` |
|---|---|---|
| Số instance | Một cho mỗi test | Một cho cả lớp |
| Trường được chia sẻ | Không | Có, `counter` tăng lên 2 |
| `@BeforeAll` | Phải static | Không cần static |

---

## 2.3 Khi nào dùng PER_CLASS

Hợp lý:

- `@BeforeAll` cần dùng trường instance hoặc được inject, ví dụ trong test tích hợp với framework.
- `@MethodSource` ở phần 03 muốn dùng phương thức không static.
- Lớp `@Nested` cần `@BeforeAll`.

Rủi ro: trạng thái được chia sẻ giữa các test. Nếu dùng `PER_CLASS`, reset trạng thái trong `@BeforeEach`, hoặc chỉ chia sẻ dữ liệu **không đổi**.

---

## 2.4 Câu hỏi ôn tập

1. JUnit 6 xử lý `@BeforeAll` không static thế nào? Ảnh hưởng tới các lớp test khác ra sao?
2. `PER_CLASS` khác `PER_METHOD` ở ba điểm nào?
3. Vì sao với `PER_CLASS`, `b` in `counter=2`?
4. Kể ba trường hợp hợp lý để dùng `PER_CLASS`.
5. Dùng `PER_CLASS` cần lưu ý gì về trạng thái?
