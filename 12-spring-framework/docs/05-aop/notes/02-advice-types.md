# 2. Các loại advice

## Mục lục

1. [Năm loại advice](#21-năm-loại-advice)
2. [@Before](#22-before)
3. [@AfterReturning](#23-afterreturning)
4. [@AfterThrowing](#24-afterthrowing)
5. [@After](#25-after)
6. [@Around](#26-around)
7. [Thứ tự trong cùng một aspect](#27-thứ-tự-trong-cùng-một-aspect)
8. [Thứ tự giữa nhiều aspect](#28-thứ-tự-giữa-nhiều-aspect)
9. [Chọn loại advice nào](#29-chọn-loại-advice-nào)
10. [Câu hỏi ôn tập](#210-câu-hỏi-ôn-tập)

---

## 2.1 Năm loại advice

| Advice | Chạy khi | Ảnh hưởng được |
|---|---|---|
| `@Before` | Trước method | Chặn method bằng cách ném exception |
| `@AfterReturning` | Method trả về bình thường | Đọc kết quả |
| `@AfterThrowing` | Method ném exception | Đọc exception, đổi sang exception khác |
| `@After` | Luôn chạy sau method, như `finally` | Không |
| `@Around` | Bao quanh method | Mọi thứ: có gọi hay không, tham số, kết quả, exception |

```text
           ┌──────────── @Around ─────────────┐
           │  @Before                         │
           │     method thật                  │
           │        ├── trả về  → @AfterReturning
           │        └── ném lỗi → @AfterThrowing
           │  @After                          │
           └──────────────────────────────────┘
```

---

## 2.2 @Before

```java
@Before("execution(* com.backend..service.*.*(..))")
public void checkAuth(JoinPoint jp) {
    if (!SecurityContext.isLoggedIn()) {
        throw new AccessDeniedException("Chưa đăng nhập");
    }
}
```

- Chạy trước method.
- Không ngăn được method chạy, **trừ khi ném exception**. Khi đó method thật không được gọi và exception truyền về người gọi.
- Không đổi được tham số. Muốn đổi tham số phải dùng `@Around`.

---

## 2.3 @AfterReturning

```java
@AfterReturning(
    pointcut = "execution(* com.backend..service.*.find*(..))",
    returning = "result")
public void logResult(JoinPoint jp, Object result) {
    System.out.println(jp.getSignature().getName() + " trả về " + result);
}
```

- Chỉ chạy khi method **trả về bình thường**, không chạy khi có exception.
- `returning = "result"` phải trùng tên tham số `result` của advice.
- Kiểu của tham số cũng là bộ lọc: khai báo `User result` thì advice chỉ chạy cho method trả về `User`.
- Đọc được kết quả nhưng **không thay được** kết quả. Gán `result = ...` chỉ đổi biến cục bộ. Muốn thay kết quả dùng `@Around`.

---

## 2.4 @AfterThrowing

```java
@AfterThrowing(
    pointcut = "execution(* com.backend..service.*.*(..))",
    throwing = "ex")
public void logError(JoinPoint jp, Exception ex) {
    System.out.println("Lỗi ở " + jp.getSignature().getName() + ": " + ex.getMessage());
}
```

- Chỉ chạy khi method **ném exception**.
- `throwing = "ex"` phải trùng tên tham số.
- Kiểu tham số lọc loại exception: khai báo `DataAccessException ex` thì chỉ bắt loại đó.
- Advice **không nuốt được** exception: sau khi advice chạy xong, exception vẫn truyền tiếp. Có thể ném một exception khác để thay thế, ví dụ đổi `SQLException` thành exception nghiệp vụ.

---

## 2.5 @After

```java
@After("execution(* com.backend..service.*.*(..))")
public void cleanup(JoinPoint jp) {
    RequestContext.clear();
}
```

- Chạy **dù method thành công hay lỗi**, giống khối `finally`.
- Không biết kết quả hay exception.
- Hợp cho việc dọn dẹp: xóa dữ liệu theo thread, giải phóng khóa.

---

## 2.6 @Around

`@Around` mạnh nhất, nó **tự quyết định** việc gọi method thật:

```java
@Around("@annotation(com.backend.springframework.aop.theory.Timed)")
public Object time(ProceedingJoinPoint pjp) throws Throwable {
    long start = System.nanoTime();
    try {
        return pjp.proceed();                     // gọi method thật
    } finally {
        long ms = (System.nanoTime() - start) / 1_000_000;
        System.out.println(pjp.getSignature().toShortString() + " mất " + ms + " ms");
    }
}
```

Các yêu cầu bắt buộc:

- Tham số đầu là `ProceedingJoinPoint`.
- Kiểu trả về là `Object` và phải **trả về kết quả** của `proceed`.
- Khai báo `throws Throwable` vì `proceed` có thể ném mọi thứ.

Những gì `@Around` làm được mà advice khác không làm được:

```java
// Không gọi method thật, trả kết quả từ cache
Object cached = cache.get(key);
if (cached != null) return cached;

// Đổi tham số
Object[] args = pjp.getArgs();
args[0] = ((String) args[0]).trim();
return pjp.proceed(args);

// Thay kết quả
Object result = pjp.proceed();
return result == null ? Optional.empty() : result;

// Thử lại khi lỗi
for (int i = 0; i < 3; i++) {
    try { return pjp.proceed(); }
    catch (IOException e) { if (i == 2) throw e; }
}
```

Hai lỗi kinh điển với `@Around`:

| Lỗi | Hậu quả |
|---|---|
| Quên gọi `proceed` | Method thật **không bao giờ chạy**, không báo lỗi gì |
| Gọi `proceed` nhưng quên `return` | Method trả về `null`, hoặc `NullPointerException` nếu kiểu trả về là primitive như `int` |

Kiểu trả về `void` cho advice `@Around` cũng gây lỗi thứ hai, vì kết quả bị bỏ đi.

---

## 2.7 Thứ tự trong cùng một aspect

Nếu một aspect có nhiều advice cùng khớp một method, Spring 5.2.7 trở lên chạy theo thứ tự:

```text
@Around phần trước proceed
  @Before
    method thật
  @AfterReturning hoặc @AfterThrowing
  @After
@Around phần sau proceed
```

Nếu cùng aspect có hai advice **cùng loại** khớp một method, ví dụ hai `@Before`, thứ tự giữa chúng không được đảm bảo. Gộp thành một method, hoặc tách ra hai aspect và dùng `@Order`.

---

## 2.8 Thứ tự giữa nhiều aspect

```java
@Aspect @Component @Order(1)
class SecurityAspect { ... }

@Aspect @Component @Order(2)
class LoggingAspect { ... }
```

Hình dung các aspect như **các lớp vỏ hành** bọc quanh method:

```text
SecurityAspect vào  →  LoggingAspect vào  →  method  →  LoggingAspect ra  →  SecurityAspect ra
```

- Số `@Order` **nhỏ** là lớp **ngoài cùng**: chạy **trước** khi vào method và **sau cùng** khi ra.
- Không có `@Order` thì thứ tự không xác định.

Ví dụ thực tế: kiểm tra quyền nên ở ngoài cùng để từ chối sớm, transaction nên bọc ngoài log để log nằm trong cùng transaction, hoặc ngược lại tùy nhu cầu.

`@Order` đặt trên **class aspect**, đặt trên method advice không có tác dụng.

---

## 2.9 Chọn loại advice nào

Quy tắc của tài liệu Spring: **dùng loại advice yếu nhất đủ đáp ứng nhu cầu.**

| Nhu cầu | Advice |
|---|---|
| Log khi vào method | `@Before` |
| Kiểm tra quyền, chặn bằng exception | `@Before` |
| Log kết quả | `@AfterReturning` |
| Log lỗi, đổi loại exception | `@AfterThrowing` |
| Dọn dẹp | `@After` |
| Đo thời gian, cache, thử lại, đổi tham số hoặc kết quả | `@Around` |

Lý do: `@Around` dễ mắc hai lỗi kinh điển ở mục 2.6, còn `@Before` không thể quên gọi method thật.

---

## 2.10 Câu hỏi ôn tập

1. Nêu năm loại advice và thời điểm chạy của mỗi loại.
2. `@Before` có chặn được method không? Bằng cách nào?
3. `@AfterReturning` có thay được kết quả không? Vì sao?
4. `@AfterThrowing` có nuốt được exception không?
5. Ba yêu cầu bắt buộc khi viết `@Around` là gì?
6. Quên `return` trong `@Around` gây hậu quả gì với method trả về `int`?
7. Hai aspect `@Order(1)` và `@Order(2)` chạy theo thứ tự nào khi vào và khi ra?
8. Vì sao nên dùng loại advice yếu nhất đủ đáp ứng nhu cầu?
