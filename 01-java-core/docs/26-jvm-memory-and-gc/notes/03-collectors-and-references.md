# 3. Các bộ GC và kiểu tham chiếu

## Mục lục

1. [Các bộ GC trong HotSpot](#31-các-bộ-gc-trong-hotspot)
2. [G1, bộ GC mặc định](#32-g1-bộ-gc-mặc-định)
3. [ZGC và Shenandoah](#33-zgc-và-shenandoah)
4. [Chọn bộ GC](#34-chọn-bộ-gc)
5. [Bốn kiểu tham chiếu](#35-bốn-kiểu-tham-chiếu)
6. [finalize, Cleaner và System.gc](#36-finalize-cleaner-và-systemgc)
7. [Câu hỏi ôn tập](#37-câu-hỏi-ôn-tập)

---

## 3.1 Các bộ GC trong HotSpot

| Bộ GC | Bật bằng | Đặc điểm | Pause |
|---|---|---|---|
| **Serial** | `-XX:+UseSerialGC` | Một thread GC | Dài |
| **Parallel** | `-XX:+UseParallelGC` | Nhiều thread GC, tối ưu thông lượng | Trung bình tới dài |
| **G1** | Mặc định từ Java 9 | Chia vùng, cân bằng thông lượng và độ trễ | Ngắn, đặt mục tiêu được |
| **ZGC** | `-XX:+UseZGC`, sản phẩm từ Java 15 | Gần như mọi việc chạy đồng thời | Dưới 1 ms |
| **Shenandoah** | `-XX:+UseShenandoahGC`, có trong nhiều bản OpenJDK | Đồng thời, kể cả dồn object | Rất ngắn |

CMS từng phổ biến đã bị loại bỏ ở Java 14.

Xem bộ GC đang dùng:

```java
for (GarbageCollectorMXBean gc : ManagementFactory.getGarbageCollectorMXBeans()) {
    System.out.println(gc.getName());
}
// Java 17 mặc định: G1 Young Generation, G1 Old Generation
```

Hoặc chạy với `-Xlog:gc`, dòng đầu in `Using G1`.

---

## 3.2 G1, bộ GC mặc định

**G1**, Garbage First, chia heap thành nhiều **vùng**, region, cùng kích thước từ 1 MB tới 32 MB. Mỗi vùng đóng vai trò Eden, Survivor, Old hoặc Humongous tùy thời điểm:

```text
┌───┬───┬───┬───┬───┬───┬───┬───┐
│ E │ O │ S │ O │ E │   │ H │ H │     E: Eden   S: Survivor   O: Old
├───┼───┼───┼───┼───┼───┼───┼───┤     H: Humongous, object lớn hơn nửa vùng
│ O │ E │   │ O │ O │ E │   │ O │     trống: chưa dùng
└───┴───┴───┴───┴───┴───┴───┴───┘
```

Cách hoạt động:

1. **Young GC**: dọn các vùng Eden và Survivor, dừng ngắn.
2. Khi Old chiếm khoảng 45 phần trăm heap, G1 **đánh dấu đồng thời** trong khi ứng dụng vẫn chạy.
3. **Mixed GC**: dọn Young cùng với các vùng Old có **nhiều rác nhất trước**, đó là ý nghĩa của "Garbage First".
4. Full GC chỉ xảy ra khi không dọn kịp, cần tránh.

Điểm mạnh: đặt được **mục tiêu pause**, G1 tự điều chỉnh số vùng dọn mỗi lần để đạt mục tiêu:

```text
-XX:MaxGCPauseMillis=200        mặc định 200 ms
```

Đây là mục tiêu, không phải cam kết. Đặt quá thấp làm GC chạy dày hơn, giảm thông lượng.

Một dòng log G1 thực tế:

```text
[0.190s][info][gc] GC(0) Pause Young (Concurrent Start) (G1 Humongous Allocation) 9M->8M(32M) 7.052ms
                   lần GC  loại pause                    lý do                    trước->sau(tổng) thời gian
```

---

## 3.3 ZGC và Shenandoah

Bộ GC **độ trễ thấp**: làm cả việc đánh dấu lẫn **dồn object** đồng thời với ứng dụng, pause gần như không phụ thuộc kích thước heap.

| | G1 | ZGC |
|---|---|---|
| Pause điển hình | Hàng chục tới hàng trăm ms | Dưới 1 ms |
| Kích thước heap | Tới vài chục GB | Từ vài trăm MB tới 16 TB |
| Thông lượng | Cao | Thấp hơn một chút |
| Chi phí CPU, bộ nhớ thêm | Thấp | Cao hơn |
| Java 17 | Mặc định | Có, bật bằng `-XX:+UseZGC` |

Từ Java 21, ZGC có chế độ chia thế hệ, `-XX:+ZGenerational`, hiệu quả hơn nhiều.

---

## 3.4 Chọn bộ GC

| Tình huống | Gợi ý |
|---|---|
| Ứng dụng web, API thông thường | **G1 mặc định**, không cần chỉnh |
| Heap rất lớn, cần độ trễ cực thấp | ZGC |
| Batch job, xử lý dữ liệu, chỉ quan tâm tổng thời gian | Parallel |
| Container rất nhỏ, 1 CPU, heap vài trăm MB | Serial, JVM tự chọn khi tài nguyên ít |
| Công cụ dòng lệnh chạy ngắn | Serial hoặc Epsilon, không thu gom |

Nguyên tắc: **dùng mặc định trước**, chỉ đổi khi đo được vấn đề cụ thể qua GC log và số liệu độ trễ. Phần lớn vấn đề "GC chậm" thật ra là ứng dụng tạo quá nhiều rác hoặc rò rỉ bộ nhớ, đổi bộ GC không giải quyết được.

---

## 3.5 Bốn kiểu tham chiếu

Gói `java.lang.ref` cho phép giữ tham chiếu mà **không ngăn** GC thu hồi:

| Kiểu | GC thu hồi khi | Dùng cho |
|---|---|---|
| **Strong**: `Object o = ...` | Không còn tới được | Mặc định, mọi biến thường |
| **Soft**: `SoftReference<T>` | Bộ nhớ **sắp cạn** | Cache nhạy với bộ nhớ |
| **Weak**: `WeakReference<T>` | GC tiếp theo, nếu chỉ còn tham chiếu weak | Metadata gắn với object, tránh rò rỉ |
| **Phantom**: `PhantomReference<T>` | Sau khi đã thu hồi, chỉ để nhận thông báo | Dọn tài nguyên native |

```java
WeakReference<Object> w = new WeakReference<>(new Object());
System.gc();
w.get();            // null: object chỉ có tham chiếu weak đã bị thu hồi
```

`WeakHashMap` dùng **khóa** weak: khi khóa không còn tham chiếu mạnh ở đâu khác, phần tử tự biến mất.

```java
Map<Session, Metadata> meta = new WeakHashMap<>();
meta.put(session, data);    // session hết dùng thì phần tử tự bị xóa
```

Lưu ý:

- `WeakHashMap` với khóa là `String` hằng hoặc `Integer` nhỏ được cache thì **không bao giờ** bị xóa.
- `SoftReference` làm cache khó kiểm soát: GC xóa hàng loạt khi thiếu bộ nhớ, gây tăng tải đột ngột. Thực tế dùng thư viện cache như **Caffeine** với giới hạn kích thước và thời gian hết hạn.

---

## 3.6 finalize, Cleaner và System.gc

**`finalize()`**: method của `Object` từng dùng để dọn dẹp trước khi object bị thu hồi. Đã **deprecated** từ Java 9 và đánh dấu để loại bỏ ở Java 18:

- Không đảm bảo **khi nào**, thậm chí **có chạy hay không**.
- Làm chậm GC, object có `finalize` sống thêm ít nhất một chu kỳ.
- Có thể "hồi sinh" object, gây lỗi khó hiểu.

Thay thế:

| Cần | Dùng |
|---|---|
| Đóng file, kết nối, socket | **`AutoCloseable`** với try-with-resources |
| Lưới an toàn cho tài nguyên native nếu người dùng quên đóng | `java.lang.ref.Cleaner`, Java 9 |

**`System.gc()`**: chỉ là **gợi ý**, JVM có thể bỏ qua. Với G1 thường gây **Full GC**, dừng toàn bộ ứng dụng. Không gọi trong code production. Có thể vô hiệu hóa hoàn toàn bằng `-XX:+DisableExplicitGC`.

Ví dụ trong ghi chú này gọi `System.gc()` chỉ để minh họa kiểu tham chiếu.

---

## 3.7 Câu hỏi ôn tập

1. Kể năm bộ GC của HotSpot và đặc điểm từng bộ. Java 17 mặc định dùng bộ nào?
2. G1 chia heap thế nào? "Garbage First" nghĩa là gì?
3. `MaxGCPauseMillis` là cam kết hay mục tiêu?
4. ZGC khác G1 thế nào? Khi nào nên dùng?
5. Ứng dụng API thông thường nên chọn bộ GC nào?
6. Bốn kiểu tham chiếu khác nhau thế nào? `WeakHashMap` hoạt động ra sao?
7. Vì sao `finalize` bị loại bỏ? Thay bằng gì?
8. Vì sao không gọi `System.gc()` trong code production?
