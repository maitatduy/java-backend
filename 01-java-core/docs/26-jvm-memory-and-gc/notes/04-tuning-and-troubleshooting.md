# 4. Tinh chỉnh và chẩn đoán

## Mục lục

1. [Tham số JVM quan trọng](#41-tham-số-jvm-quan-trọng)
2. [JVM trong container](#42-jvm-trong-container)
3. [Các loại OutOfMemoryError](#43-các-loại-outofmemoryerror)
4. [Rò rỉ bộ nhớ trong Java](#44-rò-rỉ-bộ-nhớ-trong-java)
5. [Công cụ chẩn đoán](#45-công-cụ-chẩn-đoán)
6. [Quy trình xử lý sự cố bộ nhớ](#46-quy-trình-xử-lý-sự-cố-bộ-nhớ)
7. [Giám sát trong Spring Boot](#47-giám-sát-trong-spring-boot)
8. [Câu hỏi ôn tập](#48-câu-hỏi-ôn-tập)

---

## 4.1 Tham số JVM quan trọng

| Tham số | Ý nghĩa | Ví dụ |
|---|---|---|
| `-Xmx` | Heap tối đa | `-Xmx2g` |
| `-Xms` | Heap ban đầu | `-Xms2g` |
| `-Xss` | Stack mỗi thread | `-Xss512k` |
| `-XX:MaxMetaspaceSize` | Giới hạn Metaspace | `-XX:MaxMetaspaceSize=256m` |
| `-XX:MaxRAMPercentage` | Heap tối đa theo phần trăm RAM | `-XX:MaxRAMPercentage=75` |
| `-XX:+UseG1GC`, `-XX:+UseZGC` | Chọn bộ GC | |
| `-XX:MaxGCPauseMillis` | Mục tiêu pause của G1 | `-XX:MaxGCPauseMillis=100` |
| `-XX:+HeapDumpOnOutOfMemoryError` | Tự tạo heap dump khi OOM | |
| `-XX:HeapDumpPath` | Nơi lưu heap dump | `-XX:HeapDumpPath=/dumps` |
| `-Xlog:gc*:file=gc.log` | Ghi GC log | |
| `-XX:+ExitOnOutOfMemoryError` | Thoát ngay khi OOM để orchestrator khởi động lại | |

Cấu hình khởi đầu hợp lý cho một service:

```text
java -Xms1g -Xmx1g \
     -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/var/dumps \
     -Xlog:gc*:file=/var/log/gc.log:time,uptime:filecount=5,filesize=20m \
     -jar app.jar
```

Đặt `-Xms` bằng `-Xmx` cho server: tránh JVM phải mở rộng heap dần lúc tải tăng, và biết trước bộ nhớ sẽ dùng.

**Không** tinh chỉnh khi chưa đo. Danh sách hàng chục tham số chép từ mạng thường làm tình hình tệ hơn.

---

## 4.2 JVM trong container

Từ Java 10, JVM **nhận biết giới hạn của container**: heap mặc định là 1/4 bộ nhớ **của container**, không phải của máy chủ.

Container giới hạn 1 GB, mặc định heap chỉ khoảng 256 MB, lãng phí. Nên đặt theo phần trăm:

```text
java -XX:MaxRAMPercentage=75 -jar app.jar
```

Không đặt 100 phần trăm: cần chừa cho Metaspace, stack các thread, code cache, direct memory. Nếu tổng vượt giới hạn container, hệ điều hành **giết process** ngay lập tức, gọi là **OOMKilled** trong Kubernetes, không có `OutOfMemoryError` hay heap dump nào.

| Triệu chứng | Nguyên nhân |
|---|---|
| `OutOfMemoryError: Java heap space` kèm heap dump | Heap đầy |
| Pod bị `OOMKilled`, exit code 137, không có log lỗi Java | Tổng bộ nhớ process vượt giới hạn container |

---

## 4.3 Các loại OutOfMemoryError

Đọc kỹ thông điệp, mỗi loại có nguyên nhân khác nhau:

| Thông điệp | Vùng | Nguyên nhân thường gặp |
|---|---|---|
| `Java heap space` | Heap | Rò rỉ, đọc dữ liệu quá lớn vào bộ nhớ, heap quá nhỏ |
| `GC overhead limit exceeded` | Heap | Heap gần đầy, GC chạy liên tục mà thu hồi ít |
| `Metaspace` | Metaspace | Quá nhiều class, sinh class động, rò rỉ classloader |
| `unable to create native thread` | Hệ điều hành | Tạo quá nhiều thread |
| `Direct buffer memory` | Ngoài heap | Buffer NIO, Netty không giải phóng |
| `Requested array size exceeds VM limit` | Heap | Mảng gần `Integer.MAX_VALUE` phần tử |

```java
List<long[]> list = new ArrayList<>();
while (true) list.add(new long[1_000_000]);
// với -Xmx64m: OutOfMemoryError: Java heap space
```

`OutOfMemoryError` là `Error`, không phải `Exception`. **Không bắt** để tiếp tục chạy: sau OOM, trạng thái ứng dụng có thể đã hỏng ở bất kỳ đâu. Để ứng dụng chết, thu heap dump, khởi động lại và tìm nguyên nhân.

---

## 4.4 Rò rỉ bộ nhớ trong Java

Rò rỉ trong Java: object **không còn dùng** nhưng **vẫn tới được** từ GC root, nên không bao giờ bị thu hồi. Heap tăng dần theo thời gian cho tới khi OOM.

| Nguồn rò rỉ | Ví dụ | Cách sửa |
|---|---|---|
| Collection `static` chỉ thêm không xóa | `static Map<String, Object> CACHE` | Cache có giới hạn: Caffeine, `LinkedHashMap` LRU |
| `ThreadLocal` không `remove` trong thread pool | Context của request trước | `remove()` trong `finally` |
| Listener, callback đăng ký mà không hủy | Observer giữ object đã đóng | Hủy đăng ký, dùng tham chiếu weak |
| Tài nguyên không đóng | `InputStream`, `Connection`, `Files.lines` | try-with-resources |
| Khóa `HashMap` thay đổi sau khi `put` | Phần tử không bao giờ lấy ra được, xem phần 19 | Khóa bất biến |
| `equals`, `hashCode` sai cho khóa | Mỗi lần `put` tạo phần tử mới | Ghi đè đúng cả hai |
| Inner class không static giữ outer | Task chạy lâu giữ cả object lớn bên ngoài | `static` nested class |
| Truy vấn trả về quá nhiều | `findAll()` một triệu bản ghi | Phân trang, stream |

Đặc điểm nhận biết trên biểu đồ heap:

```text
Bình thường:   /\/\/\/\/\/\/\/\/\/\       răng cưa, đáy ổn định sau mỗi GC
Rò rỉ:         /\/\/\/\/\/\/\/\/\/\/       đáy sau mỗi GC tăng dần
              /\/\/\/                     
```

Đáy của răng cưa, tức bộ nhớ còn lại **sau** GC, tăng dần là dấu hiệu rò rỉ.

---

## 4.5 Công cụ chẩn đoán

Có sẵn trong JDK:

| Công cụ | Dùng để |
|---|---|
| `jps` | Liệt kê process Java và `pid` |
| `jcmd <pid> help` | Công cụ đa năng, thay cho nhiều công cụ cũ |
| `jcmd <pid> GC.heap_info` | Tình trạng heap |
| `jcmd <pid> GC.heap_dump /tmp/heap.hprof` | Tạo heap dump |
| `jcmd <pid> Thread.print` | In stack mọi thread, như `jstack` |
| `jcmd <pid> VM.flags` | Tham số JVM đang dùng |
| `jstat -gcutil <pid> 1000` | Tỉ lệ dùng từng vùng và số lần GC, mỗi giây |
| `jstack <pid>` | Stack các thread, phát hiện deadlock, thread bị treo |
| `jcmd <pid> JFR.start duration=60s filename=rec.jfr` | Ghi Java Flight Recorder |

Công cụ giao diện:

| Công cụ | Dùng để |
|---|---|
| **VisualVM** | Theo dõi heap, thread, CPU trực tiếp, mở heap dump |
| **Eclipse MAT** | Phân tích heap dump: tìm object giữ nhiều bộ nhớ nhất |
| **JDK Mission Control** | Phân tích file JFR |
| **GCeasy**, GCViewer | Phân tích GC log thành biểu đồ |

**Heap dump** là ảnh chụp toàn bộ object trong heap. Trong Eclipse MAT, mở **Leak Suspects Report** và **Dominator Tree** để thấy object nào giữ nhiều bộ nhớ nhất và chuỗi tham chiếu từ GC root tới nó.

Lưu ý: tạo heap dump dừng ứng dụng và file có kích thước gần bằng heap. Heap dump chứa **dữ liệu thật** như mật khẩu, thông tin khách hàng, phải bảo vệ như dữ liệu nhạy cảm.

---

## 4.6 Quy trình xử lý sự cố bộ nhớ

```text
1. Xác định triệu chứng
   OOM loại gì? OOMKilled? chậm dần? CPU cao do GC?
2. Thu thập dữ liệu
   GC log, biểu đồ heap theo thời gian, heap dump, thread dump
3. Phân tích
   Đáy heap sau GC có tăng dần không?  -> rò rỉ
   Đột ngột tăng khi gọi một API?       -> tải dữ liệu quá lớn
   Pause dài?                           -> heap quá nhỏ, Full GC, tạo quá nhiều rác
4. Tìm object chiếm nhiều nhất trong heap dump, đi ngược chuỗi tham chiếu tới GC root
5. Sửa code, rồi đo lại trong môi trường giống thật
6. Chỉ khi code đã đúng mới cân nhắc chỉnh heap, đổi bộ GC
```

Tăng `-Xmx` khi bị rò rỉ chỉ **trì hoãn** lỗi, không sửa được.

---

## 4.7 Giám sát trong Spring Boot

Spring Boot Actuator kèm Micrometer xuất số liệu JVM:

```properties
management.endpoints.web.exposure.include=health,metrics,prometheus
```

| Metric | Ý nghĩa |
|---|---|
| `jvm.memory.used`, `jvm.memory.max` | Bộ nhớ theo từng vùng |
| `jvm.gc.pause` | Số lần và thời gian pause GC |
| `jvm.gc.memory.promoted` | Lượng thăng cấp lên Old |
| `jvm.threads.live` | Số thread |
| `jvm.classes.loaded` | Số class đã nạp |

Kết hợp Prometheus và Grafana để vẽ biểu đồ theo thời gian và đặt cảnh báo: heap sau GC vượt 80 phần trăm, pause GC vượt 500 ms.

Endpoint `/actuator/heapdump` và `/actuator/threaddump` tạo dump trực tiếp qua HTTP. **Không mở ra công khai**: heap dump chứa toàn bộ dữ liệu trong bộ nhớ.

---

## 4.8 Câu hỏi ôn tập

1. Vì sao nên đặt `-Xms` bằng `-Xmx` cho server?
2. Trong container 1 GB, heap mặc định là bao nhiêu? Nên cấu hình thế nào?
3. `OutOfMemoryError: Java heap space` và pod bị `OOMKilled` khác nhau thế nào?
4. Kể bốn loại thông điệp `OutOfMemoryError` và nguyên nhân.
5. Rò rỉ bộ nhớ trong Java là gì khi đã có GC? Nêu năm nguồn rò rỉ.
6. Nhận biết rò rỉ trên biểu đồ heap thế nào?
7. Tạo heap dump và thread dump bằng `jcmd` thế nào? Phân tích heap dump bằng công cụ gì?
8. Vì sao tăng `-Xmx` không sửa được rò rỉ?
9. Vì sao không được mở `/actuator/heapdump` ra công khai?
