# 4. Extension

## Mục lục

1. [Extension là gì](#41-extension-là-gì)
2. [Các điểm mở rộng](#42-các-điểm-mở-rộng)
3. [Callback: đo thời gian test](#43-callback-đo-thời-gian-test)
4. [ParameterResolver](#44-parameterresolver)
5. [@RegisterExtension](#45-registerextension)
6. [Extension có sẵn](#46-extension-có-sẵn)
7. [Câu hỏi ôn tập](#47-câu-hỏi-ôn-tập)

---

## 4.1 Extension là gì

Extension cho phép **chen code** vào vòng đời test mà không sửa lớp test. JUnit 4 có `@RunWith` và `@Rule`. Jupiter thay cả hai bằng một mô hình duy nhất: `@ExtendWith`.

Rất nhiều tính năng dùng extension: `@TempDir`, `TestInfo`, Mockito ở phần 05, Spring trong các module sau.

---

## 4.2 Các điểm mở rộng

| Interface | Được gọi |
|---|---|
| `BeforeAllCallback`, `AfterAllCallback` | Quanh cả lớp |
| `BeforeEachCallback`, `AfterEachCallback` | Quanh mỗi test, gồm cả `@BeforeEach` |
| `BeforeTestExecutionCallback`, `AfterTestExecutionCallback` | Sát phương thức test |
| `ParameterResolver` | Cung cấp giá trị cho tham số |
| `ExecutionCondition` | Quyết định chạy hay bỏ qua |
| `TestExecutionExceptionHandler` | Xử lý ngoại lệ của test |
| `TestWatcher` | Nhận kết quả qua, hỏng, bỏ qua |

Một lớp có thể cài nhiều interface.

---

## 4.3 Callback: đo thời gian test

```java
class TimingExtension implements BeforeTestExecutionCallback, AfterTestExecutionCallback {
    public void beforeTestExecution(ExtensionContext c) {
        c.getStore(ExtensionContext.Namespace.GLOBAL).put("start", System.nanoTime());
    }
    public void afterTestExecution(ExtensionContext c) {
        long start = c.getStore(ExtensionContext.Namespace.GLOBAL).get("start", long.class);
        System.out.println(c.getDisplayName() + " took " + (System.nanoTime() - start) / 1_000_000 + " ms");
    }
}

@ExtendWith(TimingExtension.class)
class CondTest { ... }
```

Kết quả thật:

```text
onlyOnCi() took 46 ms
tempDir(Path) took 296 ms
tooSlow() took 232 ms
partial() took 0 ms
```

- JUnit tạo instance extension, nên extension không nên giữ trạng thái trong trường.
- Dữ liệu giữa hai callback lưu trong **Store** của `ExtensionContext`.
- Test bị bỏ qua trước khi chạy như `java21Only` không gọi callback.

---

## 4.4 ParameterResolver

`TestInfo`, `@TempDir Path` được truyền vào nhờ `ParameterResolver`. Tự viết một cái:

```java
@Retention(RetentionPolicy.RUNTIME) @interface Port {}

class RandomPortResolver implements ParameterResolver {
    public boolean supportsParameter(ParameterContext p, ExtensionContext e) {
        return p.getParameter().getType() == int.class && p.isAnnotated(Port.class);
    }
    public Object resolveParameter(ParameterContext p, ExtensionContext e) {
        return 8081;
    }
}

@ExtendWith(RandomPortResolver.class)
class CondTest {
    @Test void port(@Port int port) { assertEquals(8081, port); }
    @Test void unknownParam(String s) {}
}
```

Kết quả thật:

```text
|   +-- port(int) [OK]
|   +-- unknownParam(String) [X] No ParameterResolver registered for parameter [java.lang.String s]
      in method [void CondTest.unknownParam(java.lang.String)].
```

Không resolver nào nhận tham số thì test hỏng với thông báo này. Đây cũng là thông báo khi `@CsvSource` thiếu cột ở phần 03.

---

## 4.5 @RegisterExtension

`@ExtendWith` để JUnit tự tạo extension, nên không truyền được cấu hình. Muốn cấu hình, tạo instance trong trường:

```java
class SlowWarning implements BeforeTestExecutionCallback, AfterTestExecutionCallback {
    final long limitMs; long start;
    SlowWarning(long limitMs) { this.limitMs = limitMs; }
    public void beforeTestExecution(ExtensionContext c) { start = System.currentTimeMillis(); }
    public void afterTestExecution(ExtensionContext c) {
        long t = System.currentTimeMillis() - start;
        if (t > limitMs) System.out.println("CHAM: " + c.getDisplayName() + " " + t + " ms");
    }
}

class ExtTest {
    @RegisterExtension static SlowWarning slow = new SlowWarning(100);
    ...
}
```

Kết quả thật:

```text
CHAM: write(Path) 431 ms
CHAM: slowOne() 254 ms
```

Trường `static` thì extension áp dụng cho cả lớp, gồm các callback `BeforeAll`. Ví dụ này giữ `start` trong trường cho gọn, chỉ an toàn khi test không chạy song song.

---

## 4.6 Extension có sẵn

| Extension | Đến từ | Phần |
|---|---|---|
| `TempDirectory` cho `@TempDir` | JUnit | Ghi chú 3 |
| `MockitoExtension` | `mockito-junit-jupiter` | Phần 05 |
| `SpringExtension` | Spring Test | Module Spring |

`@ExtendWith` có thể được gói trong annotation riêng. Spring Boot dùng cách này: `@SpringBootTest` đã chứa `@ExtendWith(SpringExtension.class)`.

---

## 4.7 Câu hỏi ôn tập

1. Extension thay thế những gì của JUnit 4?
2. Kể năm điểm mở rộng và khi nào chúng được gọi.
3. Vì sao lưu dữ liệu giữa hai callback vào Store?
4. `ParameterResolver` gồm hai phương thức nào?
5. Không có resolver cho một tham số thì sao?
6. `@ExtendWith` và `@RegisterExtension` khác nhau thế nào?
7. Kể ba extension có sẵn hay dùng.
