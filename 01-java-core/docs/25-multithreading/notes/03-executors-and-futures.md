# 3. Executor và Future

## Mục lục

1. [Vì sao cần thread pool](#31-vì-sao-cần-thread-pool)
2. [ExecutorService](#32-executorservice)
3. [Callable và Future](#33-callable-và-future)
4. [Đóng executor](#34-đóng-executor)
5. [Chọn kích thước pool](#35-chọn-kích-thước-pool)
6. [CompletableFuture](#36-completablefuture)
7. [Bất đồng bộ trong Spring](#37-bất-đồng-bộ-trong-spring)
8. [Câu hỏi ôn tập](#38-câu-hỏi-ôn-tập)

---

## 3.1 Vì sao cần thread pool

Tạo `new Thread` cho mỗi việc có nhiều vấn đề:

- Tạo và hủy thread tốn kém: cấp stack khoảng 1 MB, gọi hệ điều hành.
- Không giới hạn số thread: 10.000 request cùng lúc tạo 10.000 thread, hết bộ nhớ.
- Khó quản lý: không biết việc nào đang chạy, không dừng gọn được.

**Thread pool** tạo sẵn một số thread và **tái sử dụng** chúng. Việc cần làm được đưa vào **hàng đợi**, thread rảnh lấy ra chạy.

```text
submit(task) ──> [ hàng đợi: t5 t6 t7 ] ──> thread-1: đang chạy t1
                                            thread-2: đang chạy t2
                                            thread-3: đang chạy t3
                                            thread-4: đang chạy t4
```

Tomcat, Spring `@Async`, `parallelStream`, connection pool của database đều dùng cơ chế này.

---

## 3.2 ExecutorService

```java
ExecutorService pool = Executors.newFixedThreadPool(4);

pool.execute(() -> sendEmail(user));                // Runnable, không cần kết quả
Future<Integer> f = pool.submit(() -> countOrders());   // Callable, có kết quả

pool.shutdown();
```

Các loại pool có sẵn:

| Factory | Đặc điểm | Dùng khi |
|---|---|---|
| `newFixedThreadPool(n)` | Đúng `n` thread, hàng đợi không giới hạn | Số việc ổn định |
| `newCachedThreadPool()` | Tạo thread mới khi cần, thu hồi sau 60 giây rảnh | Nhiều việc ngắn, cẩn thận bùng nổ thread |
| `newSingleThreadExecutor()` | Một thread, việc chạy tuần tự | Cần đảm bảo thứ tự |
| `newScheduledThreadPool(n)` | Chạy hẹn giờ, định kỳ | Dọn dẹp định kỳ, nhắc lịch |
| `newWorkStealingPool()` | ForkJoinPool | Chia nhỏ tính toán |

```java
ScheduledExecutorService sch = Executors.newScheduledThreadPool(1);
sch.scheduleAtFixedRate(this::cleanExpiredTokens, 0, 10, TimeUnit.MINUTES);
```

Ứng dụng production thường tạo `ThreadPoolExecutor` trực tiếp để kiểm soát **hàng đợi có giới hạn** và **chính sách từ chối**, tránh hàng đợi không giới hạn làm đầy bộ nhớ:

```java
ExecutorService pool = new ThreadPoolExecutor(
        4, 8,                                   // core, max
        60, TimeUnit.SECONDS,                   // thời gian giữ thread thừa
        new ArrayBlockingQueue<>(1000),         // hàng đợi tối đa 1000 việc
        new ThreadPoolExecutor.CallerRunsPolicy());     // đầy thì thread gọi tự chạy
```

---

## 3.3 Callable và Future

`Callable<V>` giống `Runnable` nhưng **trả giá trị** và **được ném checked exception**:

```java
Callable<Integer> task = () -> {
    Thread.sleep(100);
    return 42;
};

Future<Integer> f = pool.submit(task);
f.isDone();                     // false: còn đang chạy
Integer result = f.get();       // CHẶN tới khi có kết quả: 42
f.isDone();                     // true
```

| Method của `Future` | Ý nghĩa |
|---|---|
| `get()` | Chờ và lấy kết quả |
| `get(1, SECONDS)` | Chờ có thời hạn, quá hạn ném `TimeoutException` |
| `isDone()` | Đã xong chưa |
| `cancel(true)` | Hủy, gửi `interrupt` nếu đang chạy |

Exception trong task được bọc trong **`ExecutionException`**:

```java
Future<?> bad = pool.submit(() -> { throw new IllegalStateException("boom"); });
try {
    bad.get();
} catch (ExecutionException e) {
    e.getCause();       // IllegalStateException: boom
}
```

Bẫy: task gửi bằng `submit` mà không bao giờ gọi `get()` thì exception **biến mất**, không in ra đâu cả. Luôn kiểm tra kết quả hoặc bắt exception bên trong task.

Chạy nhiều việc và chờ tất cả:

```java
List<Callable<String>> tasks = List.of(() -> "A", () -> "B", () -> "C");
List<Future<String>> results = pool.invokeAll(tasks);     // chờ tất cả xong
String fastest = pool.invokeAny(tasks);                    // lấy kết quả đầu tiên
```

---

## 3.4 Đóng executor

Thread trong pool **không phải daemon**: quên đóng thì JVM không thoát.

```java
pool.shutdown();                                // không nhận việc mới, chạy nốt việc cũ
if (!pool.awaitTermination(30, TimeUnit.SECONDS)) {
    pool.shutdownNow();                         // interrupt mọi thread, trả lại việc chưa chạy
}

pool.submit(() -> 1);       // sau shutdown: RejectedExecutionException
```

| Method | Việc mới | Việc trong hàng đợi | Việc đang chạy |
|---|---|---|---|
| `shutdown()` | Từ chối | Vẫn chạy | Chạy tiếp |
| `shutdownNow()` | Từ chối | Bỏ, trả về danh sách | Gửi `interrupt` |

Từ Java 19, `ExecutorService` cài đặt `AutoCloseable`, dùng được try-with-resources. Với Java 17 phải gọi thủ công.

Trong Spring, executor khai báo là bean được Spring tự đóng khi ứng dụng tắt.

---

## 3.5 Chọn kích thước pool

| Loại việc | Kích thước gợi ý | Lý do |
|---|---|---|
| Tính toán, **CPU-bound** | Số nhân CPU, hoặc cộng 1 | Nhiều hơn chỉ tốn thời gian chuyển đổi |
| Chờ I/O, **I/O-bound**: gọi DB, HTTP | Nhiều hơn số nhân, có thể vài chục tới vài trăm | Thread phần lớn thời gian ngồi chờ |

Công thức tham khảo:

```text
số thread = số nhân × (1 + thời gian chờ / thời gian tính toán)

8 nhân, mỗi việc chờ DB 90 ms và tính toán 10 ms:
8 × (1 + 90 / 10) = 80 thread
```

```java
int cores = Runtime.getRuntime().availableProcessors();
```

Đây chỉ là điểm khởi đầu, phải đo thực tế. Lưu ý giới hạn phía sau: 80 thread cùng gọi database mà connection pool chỉ có 10 kết nối thì 70 thread vẫn phải chờ.

---

## 3.6 CompletableFuture

`Future.get()` **chặn** thread. `CompletableFuture`, Java 8, cho phép **nối các bước** chạy khi kết quả sẵn sàng, không chặn:

```java
CompletableFuture<String> cf = CompletableFuture
        .supplyAsync(() -> "user")                      // chạy trên common ForkJoinPool
        .thenApply(String::toUpperCase)                 // biến đổi kết quả
        .thenCombine(CompletableFuture.supplyAsync(() -> 3), (u, n) -> u + n);

cf.get();           // "USER3"
```

Gọi ba service song song rồi gộp kết quả:

```java
CompletableFuture<User> userF = CompletableFuture.supplyAsync(() -> userClient.get(id), ioPool);
CompletableFuture<List<Order>> ordersF = CompletableFuture.supplyAsync(() -> orderClient.list(id), ioPool);
CompletableFuture<Points> pointsF = CompletableFuture.supplyAsync(() -> loyaltyClient.get(id), ioPool);

CompletableFuture.allOf(userF, ordersF, pointsF).join();
Profile p = new Profile(userF.join(), ordersF.join(), pointsF.join());
// tổng thời gian bằng lời gọi chậm nhất, không phải tổng ba lời gọi
```

| Method | Ý nghĩa |
|---|---|
| `supplyAsync(sup, executor)` | Chạy có kết quả |
| `runAsync(r)` | Chạy không kết quả |
| `thenApply(f)` | Biến đổi kết quả, như `map` |
| `thenCompose(f)` | Nối bước trả `CompletableFuture`, như `flatMap` |
| `thenCombine(other, f)` | Gộp hai kết quả |
| `thenAccept(c)` | Dùng kết quả, không trả gì |
| `allOf`, `anyOf` | Chờ tất cả, chờ một |
| `exceptionally(f)` | Giá trị thay thế khi lỗi |
| `handle((v, e) -> ...)` | Xử lý cả kết quả lẫn lỗi |
| `orTimeout(d, unit)` | Java 9, quá hạn thì lỗi |
| `join()` | Như `get()` nhưng ném unchecked `CompletionException` |

```java
CompletableFuture.supplyAsync(() -> { throw new RuntimeException("x"); })
        .exceptionally(e -> -1)
        .join();                    // -1
```

Truyền **executor riêng** cho việc I/O. Mặc định dùng common ForkJoinPool vốn nhỏ và dùng chung với `parallelStream`, việc chờ I/O sẽ chiếm hết thread của nó.

---

## 3.7 Bất đồng bộ trong Spring

```java
@Configuration
@EnableAsync
public class AsyncConfig {
    @Bean
    public Executor taskExecutor() {
        ThreadPoolTaskExecutor ex = new ThreadPoolTaskExecutor();
        ex.setCorePoolSize(4);
        ex.setMaxPoolSize(16);
        ex.setQueueCapacity(500);
        ex.setThreadNamePrefix("async-");
        return ex;
    }
}

@Service
public class MailService {
    @Async
    public CompletableFuture<Void> sendWelcome(User u) {
        ...                                 // chạy trên thread async-N
        return CompletableFuture.completedFuture(null);
    }
}
```

Lưu ý với `@Async`:

- Gọi method `@Async` **từ cùng class** thì không chạy bất đồng bộ, vì không đi qua proxy của Spring.
- Method trả `void` mà ném exception thì exception chỉ được log, người gọi không biết.
- Transaction và `SecurityContext` không tự truyền sang thread mới.

`@Scheduled(fixedRate = 60000)` với `@EnableScheduling` chạy việc định kỳ.

---

## 3.8 Câu hỏi ôn tập

1. Vì sao không tạo `new Thread` cho mỗi việc?
2. `newFixedThreadPool` có rủi ro gì với hàng đợi không giới hạn?
3. `Runnable` và `Callable` khác nhau thế nào?
4. Exception trong task được trả về thế nào? Bẫy khi không gọi `get()` là gì?
5. `shutdown` và `shutdownNow` khác nhau thế nào? Quên đóng pool thì sao?
6. Chọn kích thước pool cho việc CPU-bound và I/O-bound thế nào?
7. Gọi ba service song song bằng `CompletableFuture` thế nào? Vì sao nên truyền executor riêng?
8. Vì sao gọi method `@Async` từ cùng class không chạy bất đồng bộ?
