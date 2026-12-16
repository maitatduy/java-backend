# 5. Thực hành

## Mục lục

1. [Cấu trúc code gợi ý](#51-cấu-trúc-code-gợi-ý)
2. [Nội dung từng file](#52-nội-dung-từng-file)
3. [Lỗi thường gặp](#53-lỗi-thường-gặp)
4. [Thử nhanh với dòng lệnh](#54-thử-nhanh-với-dòng-lệnh)
5. [Bài tập](#55-bài-tập)
6. [Tự kiểm tra](#56-tự-kiểm-tra)

---

## 5.1 Cấu trúc code gợi ý

Đặt code của phần này trong package `com.backend.javacore.jvm`, chia thành hai package con. Các ví dụ cố tình gây lỗi bộ nhớ nên chạy với heap nhỏ như `-Xmx64m`:

```text
src/main/java/com/backend/javacore/
├── ...
├── concurrency/
└── jvm/
    ├── theory/
    │   ├── MemoryInfo.java
    │   ├── StackOverflowDemo.java
    │   ├── HeapOomDemo.java
    │   ├── GcLogDemo.java
    │   ├── ReferenceTypes.java
    │   └── LeakDemo.java
    └── exercises/
        ├── Ex01PrintJvmInfo.java
        ├── Ex02ObjectCost.java
        ├── Ex03GenerationalGc.java
        ├── Ex04FindLeak.java
        ├── Ex05BoundedCache.java
        ├── Ex06ThreadLocalLeak.java
        ├── Ex07CompareCollectors.java
        ├── Ex08HeapDumpAnalysis.java
        ├── Ex09ContainerMemory.java
        └── Ex10FindBug.java
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `MemoryInfo.java` | Ghi chú 1 | `Runtime` và `MemoryPoolMXBean`: in heap tối đa, các vùng nhớ, bộ GC |
| `StackOverflowDemo.java` | Ghi chú 1 | Đệ quy vô hạn, đếm độ sâu với `-Xss` khác nhau |
| `HeapOomDemo.java` | Ghi chú 4 | Thêm mảng vào list tới khi `OutOfMemoryError: Java heap space` |
| `GcLogDemo.java` | Ghi chú 2, 3 | Tạo nhiều object tạm, chạy với `-Xlog:gc` để đọc Minor GC |
| `ReferenceTypes.java` | Ghi chú 3 | `WeakReference` bị thu hồi, `WeakHashMap` tự xóa phần tử |
| `LeakDemo.java` | Ghi chú 4 | Cache `static` chỉ thêm, quan sát bằng VisualVM, rồi sửa bằng giới hạn kích thước |

---

## 5.3 Lỗi thường gặp

| Lỗi | Nguyên nhân | Cách sửa |
|---|---|---|
| `StackOverflowError` | Đệ quy không có điểm dừng hoặc quá sâu | Sửa điều kiện dừng, chuyển sang vòng lặp |
| `OutOfMemoryError: Java heap space` | Rò rỉ, dữ liệu quá lớn, heap nhỏ | Heap dump, phân trang, xử lý luồng |
| `OutOfMemoryError: GC overhead limit exceeded` | Heap gần cạn | Như trên |
| `OutOfMemoryError: Metaspace` | Quá nhiều class, rò rỉ classloader | Giới hạn Metaspace, kiểm tra sinh class động |
| `OutOfMemoryError: unable to create native thread` | Quá nhiều thread | Thread pool có giới hạn |
| Pod `OOMKilled`, exit code 137 | Tổng bộ nhớ vượt giới hạn container | `MaxRAMPercentage` khoảng 75 |
| Ứng dụng đứng vài giây định kỳ | Full GC | GC log, sửa rò rỉ, kiểm tra kích thước heap |
| CPU cao nhưng ít request | GC chạy liên tục | `jstat -gcutil`, heap dump |
| Heap tăng dần qua nhiều ngày | Rò rỉ | So sánh hai heap dump cách nhau |
| Gọi `System.gc()` làm hệ thống chậm | Gây Full GC | Bỏ, hoặc `-XX:+DisableExplicitGC` |

---

## 5.4 Thử nhanh với dòng lệnh

Biên dịch các file ở 5.2 rồi thử:

```text
java -XX:+PrintFlagsFinal -version | grep -E "MaxHeapSize|UseG1GC"
java -XshowSettings:vm -version

java -Xmx64m HeapOomDemo
java -Xmx64m -XX:+HeapDumpOnOutOfMemoryError HeapOomDemo
java -Xss256k StackOverflowDemo
java -Xss2m StackOverflowDemo

java -Xmx32m -Xlog:gc GcLogDemo
java -Xmx32m -XX:+UseSerialGC -Xlog:gc GcLogDemo
java -Xmx32m -XX:+UseParallelGC -Xlog:gc GcLogDemo

jps
jcmd <pid> GC.heap_info
jstat -gcutil <pid> 1000
jcmd <pid> Thread.print
```

Với mỗi lệnh, đoán trước kết quả, rồi so sánh độ sâu đệ quy, số lần GC, thời gian pause giữa các cấu hình.

---

## 5.5 Bài tập

1. **Thông tin JVM**: in phiên bản Java, heap tối đa, heap đang dùng, các vùng nhớ, bộ GC, số CPU. Chạy với `-Xmx` khác nhau và so sánh.

2. **Giá của object**: tạo một triệu `Integer` trong `ArrayList` và một triệu `int` trong mảng. Đo bộ nhớ dùng trước và sau bằng `Runtime`, giải thích chênh lệch.

3. **GC theo thế hệ**: chương trình tạo liên tục object tạm và giữ lại một phần nhỏ. Chạy với `-Xlog:gc*`, đếm số Minor GC và Mixed GC, giải thích log.

4. **Tìm rò rỉ**: cho một service giả lập có rò rỉ ẩn. Chạy với heap nhỏ, quan sát bằng VisualVM, tạo heap dump, dùng Eclipse MAT tìm nguyên nhân.

5. **Cache có giới hạn**: thay `static HashMap` bằng `LinkedHashMap` LRU giới hạn 10.000 phần tử, chứng minh heap ổn định sau một triệu lần `put`.

6. **Rò rỉ ThreadLocal**: thread pool 4 thread xử lý 1.000 việc, mỗi việc đặt một mảng 1 MB vào `ThreadLocal` mà không `remove`. Quan sát rồi sửa.

7. **So sánh bộ GC**: cùng một chương trình tạo nhiều rác, chạy với Serial, Parallel, G1, ZGC. Ghi tổng thời gian chạy và pause dài nhất, nhận xét thông lượng và độ trễ.

8. **Đọc heap dump**: tạo heap dump khi OOM, mở bằng Eclipse MAT, chụp Leak Suspects và Dominator Tree, viết tóm tắt nguyên nhân.

9. **Bộ nhớ trong container**: chạy ứng dụng Spring Boot trong Docker với `--memory=512m`, so sánh heap mặc định và với `-XX:MaxRAMPercentage=75`. Thử gây vượt giới hạn để thấy exit code 137.

10. **Tìm bug**: đoạn code sau có năm vấn đề về bộ nhớ, hãy tìm và sửa:

```java
public class ReportService {
    private static final Map<String, byte[]> CACHE = new HashMap<>();
    private static final ThreadLocal<User> CURRENT = new ThreadLocal<>();

    public byte[] build(String key, User user) {
        CURRENT.set(user);
        List<Order> all = orderRepository.findAll();
        byte[] report = render(all);
        CACHE.put(key + System.nanoTime(), report);
        System.gc();
        return report;
    }
}
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Các vùng nhớ: heap Young và Old, stack, Metaspace, code cache, direct memory.
- Vì sao bộ nhớ process lớn hơn `-Xmx`, kích thước object, heap mặc định.
- GC root, tới được, giả thuyết thế hệ.
- Minor GC, Mixed GC, Full GC, stop-the-world, thông lượng và độ trễ.
- Mark-Sweep, Mark-Compact, Copying.
- Serial, Parallel, G1, ZGC và cách chọn.
- Bốn kiểu tham chiếu, `finalize`, `System.gc`.
- Tham số JVM, JVM trong container, các loại `OutOfMemoryError`.
- Nguồn rò rỉ, công cụ `jcmd`, `jstat`, heap dump, quy trình xử lý sự cố.
