# 5. Thực hành

## Mục lục

1. [Cấu trúc code gợi ý](#51-cấu-trúc-code-gợi-ý)
2. [Nội dung từng file](#52-nội-dung-từng-file)
3. [Lỗi thường gặp](#53-lỗi-thường-gặp)
4. [Thử nhanh với jshell](#54-thử-nhanh-với-jshell)
5. [Bài tập](#55-bài-tập)
6. [Tự kiểm tra](#56-tự-kiểm-tra)

---

## 5.1 Cấu trúc code gợi ý

Đặt code của phần này trong package `com.backend.javacore.concurrency`, chia thành hai package con:

```text
src/main/java/com/backend/javacore/
├── ...
├── fileio/
└── concurrency/
    ├── theory/
    │   ├── ThreadBasics.java
    │   ├── RaceCondition.java
    │   ├── VolatileFlag.java
    │   ├── DeadlockDemo.java
    │   ├── ExecutorDemo.java
    │   ├── CompletableFutureDemo.java
    │   └── ConcurrentUtilities.java
    └── exercises/
        ├── Ex01ParallelDownload.java
        ├── Ex02BankAccount.java
        ├── Ex03TicketBooking.java
        ├── Ex04ProducerConsumer.java
        ├── Ex05WordCountParallel.java
        ├── Ex06Aggregator.java
        ├── Ex07RateLimiter.java
        ├── Ex08Scheduler.java
        ├── Ex09GracefulShutdown.java
        └── Ex10FindBug.java
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `ThreadBasics.java` | Ghi chú 1 | `start` và `run`, trạng thái, `join`, `interrupt` khi đang `sleep` |
| `RaceCondition.java` | Ghi chú 2 | `count++` sai, sửa bằng `synchronized`, `AtomicInteger`, `LongAdder` |
| `VolatileFlag.java` | Ghi chú 2 | Vòng lặp dừng nhờ cờ `volatile` |
| `DeadlockDemo.java` | Ghi chú 2 | Tạo deadlock, xem bằng `jstack`, sửa bằng thứ tự khóa |
| `ExecutorDemo.java` | Ghi chú 3 | `submit`, `Future.get`, `ExecutionException`, `invokeAll`, `shutdown` |
| `CompletableFutureDemo.java` | Ghi chú 3 | Ba việc song song, `thenCombine`, `allOf`, `exceptionally`, executor riêng |
| `ConcurrentUtilities.java` | Ghi chú 4 | `ConcurrentHashMap.merge`, `BlockingQueue`, `CountDownLatch`, `Semaphore`, `ThreadLocal` |

---

## 5.3 Lỗi thường gặp

| Lỗi | Nguyên nhân | Cách sửa |
|---|---|---|
| Kết quả sai, mỗi lần chạy một khác | Race condition trên biến dùng chung | `synchronized`, `Atomic`, không chia sẻ |
| Code không chạy song song | Gọi `run()` thay vì `start()` | `start()` |
| `IllegalThreadStateException` | `start()` lần hai | Tạo thread mới hoặc dùng pool |
| Chương trình không thoát | Quên `shutdown` executor | `shutdown` trong `finally` |
| `RejectedExecutionException` | Gửi việc sau `shutdown` hoặc hàng đợi đầy | Kiểm tra vòng đời pool, chính sách từ chối |
| Exception biến mất | `submit` mà không gọi `get` | Gọi `get`, hoặc bắt bên trong task |
| `ExecutionException` | Task ném exception | Xem `getCause()` |
| Ứng dụng treo | Deadlock | `jstack`, khóa theo thứ tự cố định |
| Thread không dừng | Nuốt `InterruptedException` | Đặt lại cờ `interrupt` |
| `ConcurrentModificationException` | Sửa `ArrayList` khi thread khác duyệt | `CopyOnWriteArrayList` hoặc đồng bộ |
| Vòng lặp không dừng dù đã đặt cờ | Thiếu `volatile` | `volatile` hoặc `AtomicBoolean` |

---

## 5.4 Thử nhanh với jshell

Mở `jshell` rồi đoán kết quả trước khi chạy:

```text
jshell> import java.util.concurrent.*
jshell> import java.util.concurrent.atomic.*
jshell> Thread t = new Thread(() -> System.out.println(Thread.currentThread().getName()))
jshell> t.run()
jshell> t.start()
jshell> t.start()
jshell> int[] c = {0}
jshell> Runnable r = () -> { for (int i = 0; i < 100_000; i++) c[0]++; }
jshell> Thread x = new Thread(r), y = new Thread(r); x.start(); y.start(); x.join(); y.join(); c[0]
jshell> var ai = new AtomicInteger()
jshell> Runnable s = () -> { for (int i = 0; i < 100_000; i++) ai.incrementAndGet(); }
jshell> x = new Thread(s); y = new Thread(s); x.start(); y.start(); x.join(); y.join(); ai.get()
jshell> var pool = Executors.newFixedThreadPool(2)
jshell> pool.submit(() -> { throw new IllegalStateException("boom"); }).get()
jshell> CompletableFuture.supplyAsync(() -> "a").thenApply(String::toUpperCase).join()
jshell> pool.shutdown()
```

---

## 5.5 Bài tập

1. **Tải song song**: giả lập tải 10 file, mỗi file mất 300 ms bằng `sleep`. So sánh thời gian tuần tự, `new Thread` từng file, `ExecutorService` 4 thread.

2. **Tài khoản ngân hàng**: `Account` với `deposit`, `withdraw`, `transfer`. Chạy 1.000 giao dịch đồng thời, chứng minh tổng tiền không đổi. Tạo deadlock bằng chuyển tiền hai chiều rồi sửa bằng thứ tự khóa.

3. **Đặt vé**: 100 vé, 1.000 thread cùng mua. Viết phiên bản sai, rồi sửa bằng `synchronized`, `AtomicInteger.decrementAndGet`, `Semaphore`. Đảm bảo không bán quá 100 vé.

4. **Producer consumer**: 2 thread tạo đơn hàng, 3 thread xử lý qua `ArrayBlockingQueue`. Dừng gọn mọi thread khi hết việc bằng phần tử đánh dấu hoặc `interrupt`.

5. **Đếm từ song song**: đếm từ trong 20 file văn bản bằng executor và `ConcurrentHashMap.merge`. So sánh với chạy tuần tự.

6. **Tổng hợp dữ liệu**: dùng `CompletableFuture` gọi ba service giả lập có độ trễ khác nhau, gộp thành `Profile`. Một service lỗi thì dùng giá trị mặc định. Đặt thời hạn 1 giây cho cả nhóm.

7. **Giới hạn tốc độ**: `RateLimiter` cho phép tối đa 5 lời gọi đồng thời bằng `Semaphore`, các lời gọi khác chờ tối đa 2 giây rồi báo lỗi.

8. **Lịch chạy định kỳ**: dùng `ScheduledExecutorService` in thống kê hệ thống mỗi 5 giây, dừng sau 30 giây.

9. **Tắt gọn**: ứng dụng có pool đang xử lý việc dài. Khi nhận tín hiệu tắt bằng `Runtime.addShutdownHook`, ngừng nhận việc mới, chờ tối đa 10 giây rồi `shutdownNow`.

10. **Tìm bug**: đoạn code sau có năm chỗ sai, hãy tìm và sửa:

```java
@Service
public class VisitService {
    private int total;
    private final Map<String, Integer> byPage = new HashMap<>();

    public void record(String page) {
        total++;
        byPage.put(page, byPage.getOrDefault(page, 0) + 1);
    }
}

Thread t = new Thread(task);
t.run();

ExecutorService pool = Executors.newFixedThreadPool(4);
pool.submit(() -> importData());

try { Thread.sleep(1000); } catch (InterruptedException e) { }
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Process và thread, vì sao backend cần đa luồng.
- Tạo thread, `start` và `run`, vòng đời, `join`, `interrupt`, daemon.
- Race condition, atomicity, visibility, ordering.
- `synchronized`, `volatile`, `Atomic`, `ReentrantLock`, deadlock.
- Thread pool, `ExecutorService`, `Callable`, `Future`, `shutdown`, kích thước pool.
- `CompletableFuture` và executor riêng cho I/O, `@Async`.
- `ConcurrentHashMap`, `BlockingQueue`, `CountDownLatch`, `Semaphore`, `ThreadLocal`.
- Thiết kế không trạng thái, bean singleton, giới hạn của khóa Java, virtual thread.
