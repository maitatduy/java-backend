# 4. Tiện ích đồng thời và thực hành tốt

## Mục lục

1. [Collection an toàn giữa thread](#41-collection-an-toàn-giữa-thread)
2. [BlockingQueue và producer consumer](#42-blockingqueue-và-producer-consumer)
3. [CountDownLatch và Semaphore](#43-countdownlatch-và-semaphore)
4. [ThreadLocal](#44-threadlocal)
5. [Thiết kế an toàn giữa thread](#45-thiết-kế-an-toàn-giữa-thread)
6. [Bean Spring và đa luồng](#46-bean-spring-và-đa-luồng)
7. [Virtual thread](#47-virtual-thread)
8. [Câu hỏi ôn tập](#48-câu-hỏi-ôn-tập)

---

## 4.1 Collection an toàn giữa thread

Như đã nói ở phần 19, `ArrayList`, `HashMap` không an toàn khi nhiều thread cùng ghi.

| Cần | Dùng | Đặc điểm |
|---|---|---|
| Map dùng chung | `ConcurrentHashMap` | Khóa từng phần nhỏ, đọc không khóa |
| List đọc nhiều, ghi hiếm | `CopyOnWriteArrayList` | Mỗi lần ghi chép cả mảng, duyệt không bao giờ CME |
| Map có thứ tự | `ConcurrentSkipListMap` | Như `TreeMap` an toàn |
| Hàng đợi giữa thread | `LinkedBlockingQueue`, `ArrayBlockingQueue` | Chặn khi rỗng hoặc đầy |
| Hàng đợi không chặn | `ConcurrentLinkedQueue` | Không khóa |

```java
Map<String, Integer> counter = new ConcurrentHashMap<>();
// 1000 việc trên 8 thread cùng chạy:
counter.merge("k", 1, Integer::sum);            // kết quả đúng {k=1000}
```

Bẫy: từng method của `ConcurrentHashMap` an toàn, nhưng **ghép nhiều method** thì không:

```java
if (!map.containsKey(k)) map.put(k, v);         // race condition
map.putIfAbsent(k, v);                          // đúng: nguyên tử

Integer old = map.get(k);
map.put(k, old + 1);                            // race condition
map.merge(k, 1, Integer::sum);                  // đúng
map.compute(k, (key, val) -> val == null ? 1 : val + 1);    // đúng
```

`ConcurrentHashMap` không cho khóa hoặc giá trị `null`.

---

## 4.2 BlockingQueue và producer consumer

Mẫu **producer consumer**: một số thread tạo việc, một số thread xử lý, giao tiếp qua hàng đợi.

```java
BlockingQueue<Order> queue = new ArrayBlockingQueue<>(100);

// producer
queue.put(order);           // hàng đợi đầy thì CHẶN chờ

// consumer
while (!Thread.currentThread().isInterrupted()) {
    Order o = queue.take(); // hàng đợi rỗng thì CHẶN chờ
    process(o);
}
```

| | Ném exception | Trả giá trị | Chặn | Chờ có hạn |
|---|---|---|---|---|
| Thêm | `add` | `offer` | **`put`** | `offer(e, t, unit)` |
| Lấy | `remove` | `poll` | **`take`** | `poll(t, unit)` |

Hàng đợi có giới hạn tạo **áp lực ngược**, backpressure: producer nhanh quá sẽ bị chặn lại, không làm đầy bộ nhớ.

Ở quy mô hệ thống, vai trò này được thay bằng message broker như RabbitMQ, Kafka.

---

## 4.3 CountDownLatch và Semaphore

**`CountDownLatch`**: chờ cho tới khi `n` việc hoàn thành.

```java
CountDownLatch latch = new CountDownLatch(3);
for (int i = 0; i < 3; i++) {
    pool.submit(() -> {
        try { loadPart(); }
        finally { latch.countDown(); }      // luôn đếm xuống, kể cả khi lỗi
    });
}
latch.await();                              // chờ đủ 3 lần countDown
```

Latch chỉ dùng **một lần**. Cần lặp lại thì dùng `CyclicBarrier`.

**`Semaphore`**: giới hạn số thread cùng truy cập một tài nguyên.

```java
Semaphore permits = new Semaphore(5);       // tối đa 5 lời gọi đồng thời tới API đối tác

permits.acquire();
try {
    partnerApi.call();
} finally {
    permits.release();
}
```

| Công cụ | Dùng khi |
|---|---|
| `CountDownLatch` | Chờ một nhóm việc xong, một lần |
| `CyclicBarrier` | Nhóm thread chờ nhau tại một điểm, lặp lại |
| `Semaphore` | Giới hạn số truy cập đồng thời |
| `CompletableFuture.allOf` | Chờ nhiều việc bất đồng bộ, cách hiện đại |

---

## 4.4 ThreadLocal

`ThreadLocal<T>` cho **mỗi thread một bản sao riêng** của biến:

```java
private static final ThreadLocal<DateFormat> FORMAT =
        ThreadLocal.withInitial(() -> new SimpleDateFormat("dd/MM/yyyy"));

FORMAT.get().format(date);      // mỗi thread có SimpleDateFormat riêng
```

Ứng dụng trong framework:

- Spring lưu **transaction** hiện tại trong `ThreadLocal`.
- Spring Security lưu người dùng đăng nhập trong `SecurityContextHolder`, mặc định dựa trên `ThreadLocal`.
- Thư viện log lưu request id trong **MDC** để in kèm mọi dòng log.

Bẫy nghiêm trọng với thread pool: thread được **tái sử dụng**, giá trị của request trước còn sót lại cho request sau. Có thể làm lộ dữ liệu người dùng này cho người dùng khác, hoặc rò rỉ bộ nhớ.

```java
try {
    CONTEXT.set(value);
    handle();
} finally {
    CONTEXT.remove();       // BẮT BUỘC dọn dẹp
}
```

Hệ quả khác: chuyển việc sang thread khác bằng `@Async`, `CompletableFuture` thì giá trị `ThreadLocal` **không đi theo**.

---

## 4.5 Thiết kế an toàn giữa thread

Thứ tự ưu tiên khi thiết kế:

| Ưu tiên | Cách | Vì sao |
|---|---|---|
| 1 | **Không chia sẻ trạng thái**: biến local, tham số | Mỗi thread một stack riêng, không cần đồng bộ |
| 2 | **Bất biến**: `final`, record, `List.of` | Chỉ đọc thì luôn an toàn |
| 3 | **Dùng class có sẵn**: `ConcurrentHashMap`, `AtomicLong`, `BlockingQueue` | Đã được kiểm chứng kỹ |
| 4 | Đồng bộ hóa bằng `synchronized`, `Lock` | Dễ sai, chậm nếu lạm dụng |

```java
// an toàn: không có field thay đổi
public final class PriceCalculator {
    private final BigDecimal taxRate;           // final, bất biến

    public BigDecimal total(List<Item> items) { // chỉ dùng biến local
        BigDecimal sum = BigDecimal.ZERO;
        for (Item i : items) sum = sum.add(i.subtotal());
        return sum.multiply(BigDecimal.ONE.add(taxRate));
    }
}
```

Các lỗi đa luồng hay gặp:

| Lỗi | Hậu quả |
|---|---|
| `HashMap`, `ArrayList` dùng chung | Mất dữ liệu, sai kích thước |
| `SimpleDateFormat` dùng chung | Ngày sai, exception lạ |
| Kiểm tra rồi hành động không nguyên tử | Tạo trùng, bán vượt tồn kho |
| Nuốt `InterruptedException` | Không tắt được ứng dụng |
| Quên `shutdown` executor | JVM không thoát |
| Không dọn `ThreadLocal` | Lộ dữ liệu giữa request |
| `Thread.sleep` để "chờ cho chắc" trong test | Test chậm và vẫn chập chờn |

---

## 4.6 Bean Spring và đa luồng

Bean Spring mặc định là **singleton**: một instance dùng chung cho **mọi request**, mỗi request chạy trên một thread.

```java
@Service
public class OrderService {
    private int processedCount;                 // SAI: nhiều thread cùng ghi
    private Order currentOrder;                 // SAI: request này ghi đè của request khác
    private final Map<Long, Order> cache = new HashMap<>();     // SAI

    private final OrderRepository repository;   // ĐÚNG: final, chỉ đọc
}
```

Quy tắc: bean singleton phải **không trạng thái**, stateless. Chỉ chứa:

- Dependency được inject, đánh dấu `final`.
- Cấu hình chỉ đọc.
- Nếu thật sự cần trạng thái dùng chung: `ConcurrentHashMap`, `AtomicLong`, hoặc cache chuyên dụng như Caffeine, Redis.

Dữ liệu của một request truyền qua **tham số method**, không lưu vào field.

Race condition trong nghiệp vụ như hai người mua món hàng cuối cùng xảy ra giữa **nhiều instance** ứng dụng, khóa Java không giải quyết được. Phải dùng cơ chế của database như khóa lạc quan `@Version`, khóa bi quan `SELECT ... FOR UPDATE`, hoặc ràng buộc unique, học ở phần Spring Data.

---

## 4.7 Virtual thread

Từ **Java 21**, có **virtual thread**: thread nhẹ do JVM quản lý, không gắn cố định với thread hệ điều hành.

| | Platform thread | Virtual thread |
|---|---|---|
| Quản lý bởi | Hệ điều hành | JVM |
| Chi phí | Khoảng 1 MB stack | Vài trăm byte tới vài KB |
| Số lượng thực tế | Vài nghìn | Hàng triệu |
| Khi chờ I/O | Thread bị chiếm | Nhả thread hệ điều hành cho việc khác |
| Phù hợp | Tính toán | Việc chờ I/O nhiều |

```java
// Java 21
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int i = 0; i < 10_000; i++) {
        executor.submit(() -> callRemoteService());
    }
}
```

Spring Boot 3.2 trở lên bật bằng `spring.threads.virtual.enabled=true`.

Dự án này dùng **Java 17** nên chưa có virtual thread. Kiến thức về thread pool, đồng bộ hóa vẫn hoàn toàn cần thiết, vì virtual thread vẫn chia sẻ heap và vẫn gặp race condition như thread thường.

---

## 4.8 Câu hỏi ôn tập

1. Vì sao `if (!map.containsKey(k)) map.put(k, v)` sai dù `map` là `ConcurrentHashMap`? Sửa thế nào?
2. `put` và `take` của `BlockingQueue` khác `offer` và `poll` thế nào?
3. `CountDownLatch` và `Semaphore` dùng khi nào?
4. `ThreadLocal` là gì? Vì sao phải `remove` khi dùng với thread pool?
5. Nêu thứ tự ưu tiên khi thiết kế code an toàn giữa thread.
6. Vì sao bean Spring singleton không được có field thay đổi?
7. Hai người cùng mua sản phẩm cuối cùng trên hai instance ứng dụng: `synchronized` có giải quyết được không?
8. Virtual thread khác platform thread thế nào?
