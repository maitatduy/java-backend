# 1. Cơ bản về thread

## Mục lục

1. [Process và thread](#11-process-và-thread)
2. [Vì sao cần đa luồng](#12-vì-sao-cần-đa-luồng)
3. [Tạo thread](#13-tạo-thread)
4. [start và run](#14-start-và-run)
5. [Vòng đời của thread](#15-vòng-đời-của-thread)
6. [join, sleep, interrupt](#16-join-sleep-interrupt)
7. [Daemon thread và tên thread](#17-daemon-thread-và-tên-thread)
8. [Câu hỏi ôn tập](#18-câu-hỏi-ôn-tập)

---

## 1.1 Process và thread

| | Process | Thread |
|---|---|---|
| Là | Một chương trình đang chạy | Một luồng thực thi **bên trong** process |
| Bộ nhớ | Riêng biệt | **Dùng chung** heap của process |
| Stack | | Mỗi thread một stack riêng |
| Tạo, chuyển đổi | Tốn kém | Rẻ hơn nhiều |
| Giao tiếp | Qua mạng, file, pipe | Đọc ghi chung object trên heap |

Một JVM là một process. Khi chạy `main`, JVM đã có sẵn thread `main` và nhiều thread nền như garbage collector, JIT compiler.

```text
Process JVM
├── Heap: object dùng chung      <-- mọi thread cùng thấy
├── Thread main      [stack riêng]
├── Thread worker-1  [stack riêng]
└── Thread worker-2  [stack riêng]
```

Dùng chung heap là sức mạnh, giao tiếp nhanh, và cũng là nguồn gốc mọi lỗi đa luồng ở ghi chú 2.

---

## 1.2 Vì sao cần đa luồng

| Lý do | Ví dụ |
|---|---|
| Phục vụ nhiều người cùng lúc | Tomcat dùng một thread cho mỗi request, mặc định tối đa 200 thread |
| Không chờ I/O vô ích | Gọi ba service khác song song thay vì lần lượt |
| Tận dụng nhiều nhân CPU | Xử lý ảnh, tính toán nặng chia cho nhiều nhân |
| Việc chạy nền | Gửi email, ghi log, dọn cache định kỳ |
| Giao diện không đứng | Ứng dụng desktop, Android |

**Đồng thời**, concurrency: nhiều việc **tiến triển** xen kẽ, có thể trên một nhân. **Song song**, parallelism: nhiều việc chạy **cùng một lúc** trên nhiều nhân.

Trong Spring Boot, bạn đã viết code đa luồng dù không tạo thread nào: mỗi request chạy trên một thread khác nhau, cùng gọi vào **một** instance service. Hiểu đa luồng là bắt buộc với lập trình viên backend.

---

## 1.3 Tạo thread

Cách 1, truyền `Runnable` vào `Thread`, thường dùng lambda:

```java
Thread t = new Thread(() -> System.out.println("Chạy trên " + Thread.currentThread().getName()));
t.start();
```

Cách 2, kế thừa `Thread`, ít dùng vì lãng phí quyền kế thừa và trộn lẫn "việc cần làm" với "cơ chế chạy":

```java
class Worker extends Thread {
    @Override
    public void run() { ... }
}
new Worker().start();
```

Cách 3, ưu tiên trong thực tế: dùng **thread pool** qua `ExecutorService`, xem ghi chú 3. Tạo `new Thread` thủ công chỉ dùng để học hoặc trường hợp đặc biệt.

`Runnable` không trả giá trị và không ném checked exception. Cần kết quả thì dùng `Callable<V>` với executor.

---

## 1.4 start và run

```java
Thread t = new Thread(() -> System.out.println(Thread.currentThread().getName()));

t.run();        // in "main": chỉ là gọi method bình thường trên thread hiện tại
t.start();      // in "Thread-0": tạo thread mới rồi gọi run() trên thread đó
```

| | `start()` | `run()` |
|---|---|---|
| Tạo thread mới | Có | **Không** |
| Chạy trên | Thread mới | Thread đang gọi |
| Gọi nhiều lần | **Không**: lần hai ném `IllegalThreadStateException` | Được |

Gọi `run()` thay vì `start()` là lỗi kinh điển: code vẫn chạy đúng kết quả nhưng tuần tự, không có đa luồng.

Thread đã chạy xong không khởi động lại được, phải tạo thread mới.

---

## 1.5 Vòng đời của thread

```text
         start()
NEW ──────────────> RUNNABLE <──────────────────────┐
                     │   │                          │
     chờ khóa        │   │ sleep, join, wait        │ hết chờ, có khóa
  synchronized       │   │                          │
                     v   v                          │
                 BLOCKED  WAITING, TIMED_WAITING ───┘
                     │
                     │ run() kết thúc
                     v
                TERMINATED
```

| Trạng thái | Ý nghĩa |
|---|---|
| `NEW` | Đã tạo, chưa `start` |
| `RUNNABLE` | Đang chạy hoặc sẵn sàng chờ CPU |
| `BLOCKED` | Chờ lấy khóa `synchronized` |
| `WAITING` | Chờ không thời hạn: `join()`, `wait()` |
| `TIMED_WAITING` | Chờ có thời hạn: `sleep(ms)`, `join(ms)` |
| `TERMINATED` | Đã chạy xong |

```java
Thread t = new Thread(() -> {});
t.getState();       // NEW
t.start();
t.join();
t.getState();       // TERMINATED
```

Khi chẩn đoán ứng dụng bị treo, công cụ `jstack` in trạng thái và stack của mọi thread.

---

## 1.6 join, sleep, interrupt

**`join`**: chờ thread khác chạy xong.

```java
Thread a = new Thread(this::loadUsers);
Thread b = new Thread(this::loadOrders);
a.start(); b.start();
a.join(); b.join();         // main chờ cả hai xong
```

**`sleep`**: tạm dừng thread hiện tại.

```java
Thread.sleep(1000);         // 1 giây, ném InterruptedException
```

**`interrupt`**: Java không có cách an toàn để **ép** dừng một thread, `stop()` đã bị loại bỏ. Thay vào đó, gửi **yêu cầu dừng**, thread tự quyết định dừng:

```java
Thread worker = new Thread(() -> {
    while (!Thread.currentThread().isInterrupted()) {
        doSomeWork();
    }
});
worker.start();
worker.interrupt();         // đặt cờ interrupted
```

Nếu thread đang `sleep`, `wait`, `join` thì bị đánh thức bằng `InterruptedException` và **cờ bị xóa**:

```java
try {
    Thread.sleep(5000);
} catch (InterruptedException e) {
    Thread.currentThread().interrupt();     // đặt lại cờ để code bên trên biết
    return;
}
```

Không được nuốt `InterruptedException` bằng `catch` rỗng: thread sẽ không bao giờ dừng được, ứng dụng tắt chậm hoặc treo.

---

## 1.7 Daemon thread và tên thread

JVM chỉ thoát khi mọi thread **không phải daemon** đã kết thúc. Thread **daemon** là thread phục vụ nền, JVM không chờ nó:

```java
Thread cleaner = new Thread(this::cleanCacheForever);
cleaner.setDaemon(true);        // phải đặt trước start
cleaner.start();
```

Daemon thread bị dừng đột ngột khi JVM thoát, `finally` có thể không chạy. Không dùng cho việc ghi dữ liệu quan trọng.

Đặt tên thread giúp đọc log và `jstack` dễ hơn nhiều:

```java
Thread t = new Thread(task, "email-sender-1");
```

Log Spring Boot in tên thread trong ngoặc vuông, như `[nio-8080-exec-3]` là thread thứ 3 của Tomcat.

---

## 1.8 Câu hỏi ôn tập

1. Process và thread khác nhau thế nào? Thread dùng chung vùng nhớ nào?
2. Nêu ba lý do cần đa luồng trong backend.
3. Concurrency và parallelism khác nhau thế nào?
4. Gọi `run()` thay vì `start()` thì sao? Gọi `start()` hai lần thì sao?
5. Kể sáu trạng thái của thread.
6. Dừng một thread đúng cách thế nào? Vì sao không nuốt `InterruptedException`?
7. Daemon thread là gì? Dùng khi nào?
