# 1. Các vùng nhớ của JVM

## Mục lục

1. [Bức tranh tổng thể](#11-bức-tranh-tổng-thể)
2. [Heap chia theo thế hệ](#12-heap-chia-theo-thế-hệ)
3. [Stack của thread](#13-stack-của-thread)
4. [Metaspace](#14-metaspace)
5. [Code cache và bộ nhớ ngoài heap](#15-code-cache-và-bộ-nhớ-ngoài-heap)
6. [Một object tốn bao nhiêu bộ nhớ](#16-một-object-tốn-bao-nhiêu-bộ-nhớ)
7. [Kích thước mặc định](#17-kích-thước-mặc-định)
8. [Câu hỏi ôn tập](#18-câu-hỏi-ôn-tập)

---

## 1.1 Bức tranh tổng thể

Bộ nhớ của một process Java **không chỉ là heap**:

```text
Bộ nhớ process JVM
├── Heap                    object, mảng                  -Xmx        dùng chung mọi thread
│   ├── Young: Eden, Survivor
│   └── Old
├── Metaspace               thông tin class, method       -XX:MaxMetaspaceSize
├── Thread stacks           mỗi thread một stack          -Xss        riêng từng thread
├── Code cache              mã máy do JIT sinh ra
├── Direct memory           ByteBuffer ngoài heap, Netty
└── Bộ nhớ nội bộ JVM       GC, symbol, thư viện native
```

| Vùng | Chứa | Chia sẻ | Lỗi khi đầy |
|---|---|---|---|
| Heap | Object, mảng | Mọi thread | `OutOfMemoryError: Java heap space` |
| Stack | Frame, biến local, tham chiếu | Riêng thread | `StackOverflowError` |
| Metaspace | Class, method, hằng số | Mọi thread | `OutOfMemoryError: Metaspace` |
| Code cache | Mã máy JIT | Mọi thread | JIT ngừng biên dịch, chạy chậm |
| Direct memory | Buffer ngoài heap | Mọi thread | `OutOfMemoryError: Direct buffer memory` |

Hệ quả thực tế: đặt `-Xmx512m` thì process có thể dùng 700 MB tới 1 GB bộ nhớ thật. Khi cấu hình container phải chừa chỗ cho phần ngoài heap.

---

## 1.2 Heap chia theo thế hệ

Phần lớn bộ GC chia heap thành các **thế hệ**, generation:

```text
┌────────────────── Young Generation ──────────────────┬──────── Old Generation ────────┐
│  Eden            │  Survivor S0  │  Survivor S1     │  Tenured                       │
│  object mới tạo  │  sống sót qua vài lần GC         │  object sống lâu               │
└──────────────────┴───────────────┴──────────────────┴────────────────────────────────┘
```

| Vùng | Vai trò |
|---|---|
| **Eden** | Mọi object mới được cấp ở đây |
| **Survivor** S0, S1 | Object sống sót qua Minor GC được chép qua lại giữa hai vùng này |
| **Old**, Tenured | Object sống đủ lâu, mặc định tối đa 15 lần GC, được **thăng cấp**, promote, lên đây |

Cấp phát trong Eden **cực nhanh**: mỗi thread có một vùng riêng nhỏ gọi là TLAB, cấp object chỉ là tăng một con trỏ, không cần khóa.

Object rất lớn như mảng hàng MB có thể được cấp **thẳng vào Old**. Với G1 gọi là **humongous object**.

Lý do chia thế hệ xem ghi chú 2.

---

## 1.3 Stack của thread

Mỗi thread có một stack riêng, mỗi lần gọi method đẩy vào một **frame**:

```text
Stack của thread main
┌──────────────────────────────┐
│ frame: calculateTotal()      │  biến local, tham số, giá trị tạm
│   items  -> (tham chiếu tới heap)
│   sum    = 150000            │
├──────────────────────────────┤
│ frame: placeOrder()          │
├──────────────────────────────┤
│ frame: main()                │
└──────────────────────────────┘
```

- Biến local kiểu **primitive** nằm trực tiếp trong frame.
- Biến local kiểu **tham chiếu** nằm trong frame, **object** nó trỏ tới nằm trên heap.
- Frame bị bỏ khi method trả về, không cần GC.

Kích thước stack mặc định khoảng **512 KB tới 1 MB** mỗi thread, chỉnh bằng `-Xss`. Đệ quy quá sâu gây `StackOverflowError`:

```java
static void recurse() { recurse(); }
// StackOverflowError sau vài nghìn tới vài chục nghìn lần gọi, tùy -Xss và kích thước frame
```

200 thread Tomcat nhân 1 MB là 200 MB chỉ cho stack, nằm ngoài `-Xmx`.

**Escape analysis**: JIT có thể nhận ra một object không bao giờ thoát khỏi method và **không cấp nó trên heap**, chỉ giữ các field trong thanh ghi. Đây là tối ưu tự động, không điều khiển được trực tiếp.

---

## 1.4 Metaspace

**Metaspace** chứa **metadata của class**: tên, field, method, bytecode, hằng số. Mỗi class được nạp chiếm một phần Metaspace.

| | PermGen, Java 7 trở về trước | Metaspace, Java 8 trở đi |
|---|---|---|
| Nằm ở | Trong heap | **Bộ nhớ native**, ngoài heap |
| Kích thước mặc định | Cố định, nhỏ | **Không giới hạn**, lớn tới khi hết RAM |
| Lỗi thường gặp | `OutOfMemoryError: PermGen space` | `OutOfMemoryError: Metaspace` |

Metaspace tăng mạnh khi:

- Ứng dụng có rất nhiều class: Spring Boot với nhiều thư viện nạp hàng chục nghìn class.
- Sinh class động liên tục: proxy của Spring, Hibernate, thư viện bytecode.
- Redeploy nhiều lần trong application server mà classloader cũ không được giải phóng.

Nên đặt giới hạn để lỗi lộ ra sớm thay vì ăn hết RAM: `-XX:MaxMetaspaceSize=256m`.

**String pool** từ Java 7 nằm **trong heap**, không phải Metaspace.

---

## 1.5 Code cache và bộ nhớ ngoài heap

**Code cache** chứa mã máy do JIT biên dịch từ bytecode cho các method chạy nhiều. Đầy thì JIT ngừng biên dịch, ứng dụng chậm hẳn nhưng không crash. Ít khi cần chỉnh.

**Direct memory**: `ByteBuffer.allocateDirect` cấp bộ nhớ **ngoài heap**, giúp I/O nhanh hơn vì không phải chép qua lại. Netty, Spring WebFlux, driver database dùng nhiều. Giới hạn bằng `-XX:MaxDirectMemorySize`, mặc định bằng `-Xmx`.

Bộ nhớ ngoài heap **không hiển thị** trong biểu đồ heap. Process dùng nhiều RAM bất thường mà heap bình thường thì nghi phần này. Bật `-XX:NativeMemoryTracking=summary` rồi dùng `jcmd <pid> VM.native_memory` để xem chi tiết.

---

## 1.6 Một object tốn bao nhiêu bộ nhớ

Mỗi object trên heap 64 bit có:

```text
┌───────────────────────┐
│ Header                │  12 byte: mark word 8 byte + con trỏ class 4 byte
├───────────────────────┤
│ Field                 │  int 4, long 8, tham chiếu 4 byte với compressed oops
├───────────────────────┤
│ Padding               │  làm tròn lên bội số của 8
└───────────────────────┘
```

| Object | Kích thước xấp xỉ |
|---|---|
| `new Object()` | 16 byte |
| `Integer` | 16 byte, so với 4 byte của `int` |
| `String` rỗng | 24 byte, cộng mảng `byte[]` khoảng 16 byte |
| `ArrayList` rỗng | 24 byte, cộng mảng bên trong |
| `HashMap` mỗi phần tử | Khoảng 32 byte cho `Node`, chưa tính khóa và giá trị |
| `long[1_000_000]` | Khoảng 8 MB |

**Compressed oops**: với heap dưới khoảng 32 GB, JVM dùng tham chiếu 4 byte thay vì 8 byte, tiết kiệm nhiều bộ nhớ. Vượt ngưỡng này tham chiếu thành 8 byte, nên heap 32 GB có thể chứa ít object hơn heap 31 GB.

Hệ quả thiết kế:

- `List<Integer>` một triệu phần tử tốn khoảng 20 MB, `int[]` chỉ 4 MB.
- Cache chứa hàng triệu object nhỏ tốn nhiều hơn dự đoán vì header.
- Công cụ JOL, Java Object Layout, đo kích thước thật của object.

---

## 1.7 Kích thước mặc định

Không chỉ định thì JVM tự chọn, gọi là **ergonomics**:

| Tham số | Mặc định |
|---|---|
| Heap tối đa `-Xmx` | **1/4 RAM** của máy hoặc container |
| Heap ban đầu `-Xms` | 1/64 RAM |
| Bộ GC | G1 nếu máy có từ 2 CPU và 1792 MB RAM, ngược lại Serial |
| Stack `-Xss` | 1 MB trên Linux 64 bit |
| Metaspace | Không giới hạn |

Ví dụ máy 8 GB chạy Java 17: `MaxHeapSize` khoảng 2 GB, `InitialHeapSize` khoảng 128 MB, `UseG1GC` là `true`.

Xem giá trị thực tế:

```text
java -XX:+PrintFlagsFinal -version | grep -E "MaxHeapSize|UseG1GC"
java -XshowSettings:vm -version
```

```java
Runtime rt = Runtime.getRuntime();
rt.maxMemory();         // heap tối đa
rt.totalMemory();       // heap đang cấp
rt.freeMemory();        // phần trống trong heap đang cấp
rt.availableProcessors();
```

---

## 1.8 Câu hỏi ôn tập

1. Kể năm vùng nhớ của process JVM. Vùng nào dùng chung, vùng nào riêng từng thread?
2. Đặt `-Xmx512m` thì process có dùng đúng 512 MB không? Vì sao?
3. Eden, Survivor, Old chứa object nào? Object được thăng cấp khi nào?
4. Biến local kiểu tham chiếu nằm ở đâu, object nó trỏ tới nằm ở đâu?
5. Metaspace khác PermGen thế nào? Khi nào Metaspace tăng mạnh?
6. `new Object()` và `Integer` tốn khoảng bao nhiêu byte? Vì sao `List<Integer>` tốn hơn `int[]` nhiều?
7. Heap tối đa mặc định là bao nhiêu?
