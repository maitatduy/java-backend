# 2. Đồng bộ hóa

## Mục lục

1. [Race condition](#21-race-condition)
2. [Ba vấn đề: nguyên tử, hiển thị, thứ tự](#22-ba-vấn-đề-nguyên-tử-hiển-thị-thứ-tự)
3. [synchronized](#23-synchronized)
4. [volatile](#24-volatile)
5. [Lớp Atomic](#25-lớp-atomic)
6. [ReentrantLock](#26-reentrantlock)
7. [Deadlock](#27-deadlock)
8. [Câu hỏi ôn tập](#28-câu-hỏi-ôn-tập)

---

## 2.1 Race condition

Hai thread cùng tăng một biến 100.000 lần:

```java
static int count = 0;

Runnable r = () -> { for (int i = 0; i < 100_000; i++) count++; };
Thread x = new Thread(r), y = new Thread(r);
x.start(); y.start();
x.join(); y.join();
System.out.println(count);      // mong đợi 200000, thực tế ví dụ 148344, mỗi lần một khác
```

Vì `count++` **không phải một bước**, mà là ba:

```text
1. đọc count từ bộ nhớ    -> 5
2. cộng 1                 -> 6
3. ghi count về bộ nhớ    -> 6

Thread X: đọc 5 ─────────── cộng ── ghi 6
Thread Y:        đọc 5 ── cộng ── ghi 6
Kết quả: 6, mất một lần tăng
```

**Race condition**: kết quả phụ thuộc vào thứ tự chạy xen kẽ của các thread. Lỗi kiểu này:

- Không xảy ra mọi lần, khó tái hiện.
- Thường không lộ ra khi test trên máy dev ít tải, chỉ lộ ra trên production.
- Gây sai dữ liệu âm thầm, như tồn kho âm, trừ tiền hai lần.

Race condition chỉ xảy ra khi có **trạng thái dùng chung** và **có thread ghi**. Không chia sẻ, hoặc chỉ đọc, thì an toàn.

---

## 2.2 Ba vấn đề: nguyên tử, hiển thị, thứ tự

| Vấn đề | Mô tả | Ví dụ |
|---|---|---|
| **Atomicity**, nguyên tử | Thao tác nhiều bước bị xen ngang | `count++`, kiểm tra rồi hành động |
| **Visibility**, hiển thị | Thread này ghi, thread khác không thấy giá trị mới | Mỗi nhân CPU có cache riêng |
| **Ordering**, thứ tự | Trình biên dịch và CPU đổi thứ tự lệnh để tối ưu | Thread khác thấy object chưa khởi tạo xong |

Mẫu "kiểm tra rồi hành động" cũng là race condition:

```java
if (!map.containsKey(key)) {        // thread A và B cùng thấy chưa có
    map.put(key, createValue());     // cả hai cùng tạo và ghi
}
```

**Java Memory Model** định nghĩa khi nào ghi của thread này **chắc chắn** được thread khác thấy, gọi là quan hệ **happens-before**. `synchronized`, `volatile`, `Thread.start`, `Thread.join`, các class trong `java.util.concurrent` đều tạo quan hệ này.

---

## 2.3 synchronized

`synchronized` đảm bảo **tại một thời điểm chỉ một thread** chạy đoạn code được bảo vệ, và giá trị ghi trong đó được thread sau thấy.

```java
class Counter {
    private int count;

    public synchronized void increment() {      // khóa trên this
        count++;
    }

    public synchronized int get() {             // đọc cũng phải synchronized
        return count;
    }
}
```

Khối `synchronized` khóa phạm vi nhỏ hơn:

```java
private final Object lock = new Object();

public void transfer(Account to, long amount) {
    validate(amount);                       // không cần khóa
    synchronized (lock) {
        balance -= amount;
        to.deposit(amount);
    }
}
```

| Cách viết | Khóa trên |
|---|---|
| Method instance `synchronized` | `this` |
| Method `static synchronized` | Object `Class`, như `Counter.class` |
| `synchronized (obj) { }` | `obj` |

Mọi object Java đều có một **khóa nội tại**, monitor. Thread khác muốn vào phải chờ ở trạng thái `BLOCKED`.

Quy tắc:

- **Mọi** truy cập, cả đọc lẫn ghi, vào biến dùng chung phải dùng **cùng một khóa**.
- Giữ khóa trong thời gian **ngắn nhất**, không gọi I/O, gọi mạng trong khối khóa.
- Khóa trên field `private final`, không khóa trên `String` hằng hay object public: code khác có thể vô tình khóa cùng object.
- `synchronized` là **reentrant**: thread đã giữ khóa vào lại được method khác cùng khóa.

---

## 2.4 volatile

`volatile` đảm bảo **hiển thị**: ghi vào biến `volatile` được mọi thread thấy ngay. Nhưng **không** đảm bảo nguyên tử.

```java
private volatile boolean running = true;

public void run() {
    while (running) {       // không có volatile, vòng lặp có thể không bao giờ thấy false
        work();
    }
}

public void stop() {
    running = false;
}
```

| | `synchronized` | `volatile` |
|---|---|---|
| Hiển thị | Có | Có |
| Nguyên tử cho nhiều bước | Có | **Không** |
| Chặn thread khác | Có | Không |
| Dùng khi | Thao tác nhiều bước | Một thread ghi, nhiều thread đọc, cờ trạng thái |

```java
private volatile int count;
count++;            // VẪN race condition: volatile không làm ++ thành nguyên tử
```

---

## 2.5 Lớp Atomic

Gói `java.util.concurrent.atomic` cung cấp thao tác nguyên tử **không cần khóa**, dùng lệnh CPU **compare-and-swap**, CAS:

```java
AtomicInteger count = new AtomicInteger();
count.incrementAndGet();            // ++count, nguyên tử
count.getAndIncrement();            // count++
count.addAndGet(5);
count.compareAndSet(10, 0);         // nếu đang là 10 thì đặt 0
count.updateAndGet(x -> x * 2);
count.accumulateAndGet(5, Math::max);
```

Hai thread mỗi bên tăng 100.000 lần cho kết quả đúng `200000`.

| Class | Dùng cho |
|---|---|
| `AtomicInteger`, `AtomicLong` | Bộ đếm, sinh id |
| `AtomicBoolean` | Cờ chỉ chạy một lần |
| `AtomicReference<V>` | Thay object nguyên tử |
| `LongAdder` | Bộ đếm có rất nhiều thread cùng ghi, nhanh hơn `AtomicLong` |

Atomic phù hợp với **một biến**. Cần cập nhật **nhiều biến** cùng lúc một cách nhất quán thì phải dùng khóa.

---

## 2.6 ReentrantLock

`java.util.concurrent.locks.ReentrantLock` làm được như `synchronized` và thêm nhiều tính năng:

```java
private final ReentrantLock lock = new ReentrantLock();

public void update() {
    lock.lock();
    try {
        // vùng được bảo vệ
    } finally {
        lock.unlock();      // BẮT BUỘC trong finally
    }
}
```

| Tính năng | `synchronized` | `ReentrantLock` |
|---|---|---|
| Tự mở khóa | Có, kể cả khi exception | Phải `unlock` trong `finally` |
| Thử khóa không chờ | Không | `tryLock()` |
| Chờ có thời hạn | Không | `tryLock(1, SECONDS)` |
| Ngắt khi đang chờ | Không | `lockInterruptibly()` |
| Công bằng | Không | `new ReentrantLock(true)` |
| Khóa đọc ghi tách riêng | Không | `ReentrantReadWriteLock` |

```java
if (lock.tryLock(500, TimeUnit.MILLISECONDS)) {
    try { ... } finally { lock.unlock(); }
} else {
    throw new BusyException("Hệ thống đang bận, thử lại sau");
}
```

Mặc định dùng `synchronized` vì đơn giản và không thể quên mở khóa. Dùng `ReentrantLock` khi cần các tính năng trên.

---

## 2.7 Deadlock

**Deadlock**: hai thread chờ nhau mãi mãi, mỗi bên giữ một khóa mà bên kia cần.

```java
// Thread 1: chuyển tiền từ A sang B
synchronized (accountA) {
    synchronized (accountB) { ... }
}

// Thread 2: chuyển tiền từ B sang A
synchronized (accountB) {
    synchronized (accountA) { ... }
}

// Thread 1 giữ A chờ B, Thread 2 giữ B chờ A: treo vĩnh viễn
```

Cách phòng:

| Cách | Chi tiết |
|---|---|
| **Khóa theo thứ tự cố định** | Luôn khóa tài khoản có id nhỏ trước |
| Dùng `tryLock` có thời hạn | Không lấy được thì nhả hết và thử lại |
| Giảm số khóa lồng nhau | Thiết kế để chỉ cần một khóa |
| Không gọi code lạ khi giữ khóa | Callback có thể lấy khóa khác |

```java
Account first = a.getId() < b.getId() ? a : b;
Account second = first == a ? b : a;
synchronized (first) {
    synchronized (second) { ... }
}
```

Phát hiện deadlock: `jstack <pid>` in dòng `Found one Java-level deadlock` kèm các thread liên quan.

Trong backend, deadlock cũng xảy ra ở **database** khi hai transaction khóa bản ghi theo thứ tự ngược nhau. Nguyên tắc phòng tránh tương tự.

---

## 2.8 Câu hỏi ôn tập

1. Vì sao `count++` từ hai thread cho kết quả sai?
2. Race condition có đặc điểm gì khiến khó phát hiện?
3. Nêu ba vấn đề atomicity, visibility, ordering.
4. `synchronized` trên method instance và method `static` khóa trên object nào?
5. `volatile` đảm bảo gì và không đảm bảo gì? `volatile int count; count++` có an toàn không?
6. `AtomicInteger` hoạt động thế nào? Khi nào không đủ?
7. Vì sao `unlock` phải nằm trong `finally`?
8. Deadlock là gì? Nêu cách phòng bằng thứ tự khóa.
