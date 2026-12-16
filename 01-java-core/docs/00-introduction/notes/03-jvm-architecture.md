# 3. Kiến trúc JVM

## Mục lục

1. [Tổng quan kiến trúc](#31-tổng-quan-kiến-trúc)
2. [ClassLoader Subsystem](#32-classloader-subsystem)
3. [Parent Delegation](#33-parent-delegation)
4. [Các giai đoạn nạp class](#34-các-giai-đoạn-nạp-class)
5. [Runtime Data Areas](#35-runtime-data-areas)
6. [Execution Engine](#36-execution-engine)
7. [JIT Compiler](#37-jit-compiler)
8. [Garbage Collection](#38-garbage-collection)
9. [JNI và thư viện native](#39-jni-và-thư-viện-native)
10. [Câu hỏi ôn tập](#310-câu-hỏi-ôn-tập)

---

## 3.1 Tổng quan kiến trúc

JVM gồm ba thành phần chính phối hợp với nhau:

| Thành phần | Câu hỏi nó trả lời | Nhiệm vụ |
|---|---|---|
| **ClassLoader Subsystem** | Mã ở đâu và nạp vào thế nào? | Tìm, nạp, liên kết và khởi tạo class |
| **Runtime Data Areas** | Dữ liệu được lưu ở đâu? | Các vùng nhớ JVM dùng khi chạy chương trình |
| **Execution Engine** | Mã được chạy thế nào? | Thông dịch, biên dịch JIT và thu gom rác |

Ngoài ra còn **JNI**, cầu nối để Java gọi mã native viết bằng C hoặc C++.

Luồng tổng quát: file `.class` được ClassLoader nạp vào, thông tin class được lưu trong Method Area, object được tạo trong Heap, mỗi thread có Stack riêng, và Execution Engine thực thi bytecode dựa trên các vùng nhớ này.

---

## 3.2 ClassLoader Subsystem

**ClassLoader** chịu trách nhiệm đưa class vào JVM. Một số đặc điểm quan trọng:

- **Nạp động:** class không được nạp hết khi khởi động. Một class chỉ được nạp **lần đầu tiên nó được dùng tới**, ví dụ khi tạo object, gọi method static hoặc truy cập biến static. Cơ chế này gọi là lazy loading, giúp JVM khởi động nhanh và tiết kiệm bộ nhớ.
- **Mỗi class chỉ nạp một lần** cho mỗi ClassLoader. Lần sau JVM dùng lại class đã nạp.
- **Danh tính class:** một class trong JVM được xác định bởi **tên đầy đủ và ClassLoader đã nạp nó**. Hai class cùng tên nhưng do hai ClassLoader khác nhau nạp được JVM coi là hai class khác nhau. Đây là nền tảng để các application server chạy nhiều ứng dụng tách biệt trong cùng một JVM.

Ba ClassLoader có sẵn:

| ClassLoader | Nạp gì | Ghi chú |
|---|---|---|
| **Bootstrap** | Module lõi như `java.base`: `java.lang`, `java.util` | Viết bằng mã native, là gốc của mọi ClassLoader |
| **Platform** | Các module nền tảng khác như `java.sql`, `java.xml` | Thay thế Extension ClassLoader từ Java 9 |
| **Application** | Class của ứng dụng và thư viện trên classpath | Còn gọi là System ClassLoader |

---

## 3.3 Parent Delegation

**Parent Delegation**, hay cơ chế ủy quyền cho lớp cha, là quy tắc ClassLoader dùng khi cần nạp một class:

1. ClassLoader hiện tại kiểm tra class đã được nạp chưa. Nếu rồi thì trả về luôn.
2. Nếu chưa, nó **chuyển yêu cầu lên ClassLoader cha** trước.
3. Lớp cha lại tiếp tục chuyển lên cha của nó, cho đến Bootstrap.
4. Bootstrap thử nạp. Nếu không tìm thấy, yêu cầu quay ngược xuống lớp con.
5. Lớp con chỉ tự nạp khi tất cả lớp cha đều không tìm thấy.
6. Nếu không ClassLoader nào tìm thấy, JVM ném `ClassNotFoundException`.

Vì sao cần cơ chế này:

- **Bảo mật:** nếu ai đó tạo class `java.lang.String` giả trong ứng dụng, yêu cầu nạp sẽ lên tới Bootstrap trước, và Bootstrap luôn nạp bản `String` chuẩn. Class giả không bao giờ được dùng.
- **Nhất quán:** class lõi chỉ có một bản duy nhất trong JVM, tránh xung đột.
- **Tránh nạp trùng:** class đã được lớp cha nạp thì lớp con không nạp lại.

Phân biệt hai lỗi hay gặp:

| Lỗi | Khi nào xảy ra |
|---|---|
| `ClassNotFoundException` | Nạp class bằng tên lúc chạy nhưng không tìm thấy trên classpath |
| `NoClassDefFoundError` | Class có lúc biên dịch nhưng lúc chạy không còn, thường do thiếu thư viện khi đóng gói |

---

## 3.4 Các giai đoạn nạp class

Một class đi qua ba giai đoạn lớn trước khi sẵn sàng sử dụng.

### Loading

- Tìm file `.class` theo tên class.
- Đọc nội dung nhị phân vào bộ nhớ.
- Tạo một object `Class` trong Heap đại diện cho class đó. Object này là thứ được trả về khi gọi `HelloWorld.class` hoặc `getClass`.

### Linking

Gồm ba bước nhỏ:

1. **Verify:** Bytecode Verifier kiểm tra bytecode có hợp lệ không: đúng định dạng, đúng kiểu dữ liệu, không nhảy tới địa chỉ sai, không làm tràn operand stack. Nếu không hợp lệ, JVM ném `VerifyError`.
2. **Prepare:** cấp phát bộ nhớ cho các biến static và gán **giá trị mặc định**: số là 0, boolean là false, tham chiếu là null. Lúc này giá trị do lập trình viên viết **chưa** được gán.
3. **Resolve:** chuyển các tham chiếu dạng tên trong constant pool, ví dụ "class Person", "method greet", thành tham chiếu trực tiếp tới vùng nhớ thực. Bước này có thể diễn ra trễ, chỉ khi tham chiếu được dùng lần đầu.

### Initialization

- Gán giá trị thực cho biến static theo mã nguồn.
- Chạy các khối `static` theo thứ tự xuất hiện trong mã.
- Lớp cha luôn được khởi tạo trước lớp con.
- JVM đảm bảo việc khởi tạo một class an toàn khi nhiều thread cùng truy cập.

Ví dụ về sự khác nhau giữa Prepare và Initialization:

```java
static int count = 10;
```

Sau **Prepare**, `count` bằng 0. Sau **Initialization**, `count` mới bằng 10.

---

## 3.5 Runtime Data Areas

JVM chia bộ nhớ thành các vùng với mục đích riêng. Có vùng **dùng chung cho mọi thread** và có vùng **riêng cho từng thread**.

| Vùng nhớ | Phạm vi | Lưu gì | Lỗi khi tràn |
|---|---|---|---|
| **Heap** | Dùng chung | Toàn bộ object, mảng, String Pool | `OutOfMemoryError: Java heap space` |
| **Method Area** | Dùng chung | Thông tin class, method, biến static, runtime constant pool | `OutOfMemoryError: Metaspace` |
| **JVM Stack** | Riêng từng thread | Stack frame của các method đang chạy | `StackOverflowError` |
| **PC Register** | Riêng từng thread | Địa chỉ lệnh bytecode đang thực thi | Không có |
| **Native Method Stack** | Riêng từng thread | Lời gọi method native | `StackOverflowError` |

### Heap

- Vùng nhớ lớn nhất, nơi mọi object được tạo bằng `new` cư trú.
- Dùng chung nên các thread có thể chia sẻ object với nhau. Đây cũng là nguồn gốc của các vấn đề đồng bộ trong lập trình đa luồng.
- Được Garbage Collector quản lý.
- Kích thước điều chỉnh bằng tham số `-Xms` cho kích thước ban đầu và `-Xmx` cho kích thước tối đa.
- Từ Java 7, **String Pool** nằm trong Heap.

### Method Area và Metaspace

- Method Area là khái niệm trong đặc tả JVM, lưu **metadata của class**: tên class, danh sách field, method, bytecode của method, biến static, runtime constant pool.
- Trong HotSpot, từ **Java 8**, Method Area được hiện thực bằng **Metaspace**, thay cho **PermGen** cũ.
- Metaspace nằm trên **bộ nhớ native**, không nằm trong Heap, và tự mở rộng theo nhu cầu.
- Giới hạn bằng `-XX:MaxMetaspaceSize`. Nếu không giới hạn, Metaspace có thể dùng tới hết bộ nhớ của máy.

### JVM Stack

- Mỗi thread có một stack riêng, tạo ra khi thread bắt đầu.
- Mỗi lần gọi method, JVM đẩy một **stack frame** mới lên đỉnh stack. Khi method kết thúc, frame bị lấy ra.
- Chi tiết về stack frame nằm trong [ghi chú số 4](04-stack-and-heap-memory.md).

### PC Register

- Program Counter, lưu địa chỉ lệnh bytecode tiếp theo mà thread sẽ thực thi.
- Cần thiết vì CPU liên tục chuyển qua lại giữa các thread. Khi quay lại, thread biết phải chạy tiếp từ đâu.

### Native Method Stack

- Phục vụ các method được đánh dấu `native`, tức method viết bằng C hoặc C++ và gọi qua JNI.

---

## 3.6 Execution Engine

Execution Engine là phần thực sự chạy bytecode. Gồm ba thành phần:

| Thành phần | Vai trò |
|---|---|
| **Interpreter** | Đọc và thực thi từng lệnh bytecode |
| **JIT Compiler** | Biên dịch đoạn mã chạy nhiều thành mã máy |
| **Garbage Collector** | Tự động thu hồi bộ nhớ của object không còn dùng |

**Interpreter** có ưu điểm là chạy được ngay, không cần chờ biên dịch. Nhược điểm là chậm khi một đoạn mã được chạy lặp lại nhiều lần, vì mỗi lần đều phải thông dịch lại từ đầu.

JVM giải quyết nhược điểm này bằng cách kết hợp Interpreter với JIT Compiler.

---

## 3.7 JIT Compiler

**JIT**, viết tắt của Just-In-Time, nghĩa là biên dịch đúng lúc cần.

Cách hoạt động:

1. Ban đầu mọi method được Interpreter thông dịch.
2. JVM đếm số lần mỗi method được gọi và số lần mỗi vòng lặp được lặp.
3. Khi một đoạn mã vượt ngưỡng, nó được coi là **hot spot**, tức đoạn mã "nóng".
4. JIT biên dịch đoạn mã đó thành mã máy, kèm nhiều tối ưu.
5. Mã máy được lưu trong **Code Cache**. Những lần gọi sau, CPU chạy thẳng mã máy, không cần thông dịch.

Tên **HotSpot** của JVM phổ biến nhất xuất phát từ chính cơ chế này.

HotSpot dùng **tiered compilation**, tức biên dịch nhiều tầng:

- **C1 Compiler:** biên dịch nhanh, tối ưu vừa phải, dùng cho mã mới bắt đầu nóng.
- **C2 Compiler:** biên dịch chậm hơn nhưng tối ưu mạnh, dùng cho mã rất nóng.

Một số tối ưu JIT thực hiện:

- **Inlining:** chèn thân method nhỏ vào nơi gọi, bỏ chi phí gọi method.
- **Loop optimization:** tối ưu vòng lặp, loại bỏ phép tính lặp lại.
- **Dead code elimination:** loại bỏ mã không bao giờ chạy tới.
- **Escape analysis:** nếu object không thoát ra ngoài method, JIT có thể tránh cấp phát nó trên Heap.

Hệ quả thực tế: ứng dụng Java thường **chạy chậm lúc mới khởi động và nhanh dần lên**, gọi là giai đoạn warm-up. Khi đo hiệu năng Java, cần cho chương trình chạy một lúc trước khi đo.

---

## 3.8 Garbage Collection

**Garbage Collector**, gọi tắt là GC, tự động tìm và thu hồi bộ nhớ của những object không còn được tham chiếu tới.

### Object nào là rác

Một object được coi là rác khi **không còn đường tham chiếu nào từ GC Roots** dẫn tới nó. GC Roots gồm:

- Biến cục bộ và tham số trong các stack frame đang chạy.
- Biến static của các class đã nạp.
- Các thread đang hoạt động.
- Tham chiếu từ mã native.

GC bắt đầu từ GC Roots, đi theo các tham chiếu để đánh dấu object còn sống. Object nào không được đánh dấu là rác. Nhờ cách này, hai object tham chiếu vòng tới nhau nhưng không còn ai dùng vẫn bị thu hồi.

### Heap theo thế hệ

GC dựa trên một quan sát thực tế: **phần lớn object chết rất trẻ**, ví dụ biến tạm trong vòng lặp. Vì vậy Heap được chia theo thế hệ:

| Vùng | Chứa gì |
|---|---|
| **Eden** | Nơi mọi object mới được tạo |
| **Survivor S0 và S1** | Object sống sót qua ít nhất một lần GC |
| **Old Generation** | Object sống lâu, đã qua nhiều lần GC |

Vòng đời của một object:

1. Object mới được tạo trong **Eden**.
2. Khi Eden đầy, **Minor GC** chạy. Object còn sống được chép sang một vùng Survivor, Eden được dọn sạch.
3. Mỗi lần Minor GC, object còn sống được chép qua lại giữa S0 và S1, và tuổi của nó tăng thêm 1.
4. Khi tuổi đạt ngưỡng, object được **promote**, tức chuyển sang **Old Generation**.
5. Khi Old Generation đầy, **Major GC** hoặc **Full GC** chạy, tốn thời gian hơn đáng kể.

| Loại GC | Dọn vùng nào | Đặc điểm |
|---|---|---|
| **Minor GC** | Young Generation | Diễn ra thường xuyên, rất nhanh |
| **Major GC** | Old Generation | Ít xảy ra hơn, chậm hơn |
| **Full GC** | Toàn bộ Heap và Metaspace | Chậm nhất, nên hạn chế |

### Stop-the-world

Trong một số pha, GC phải **tạm dừng toàn bộ thread của ứng dụng**, gọi là stop-the-world. Thời gian tạm dừng này ảnh hưởng trực tiếp tới độ trễ của ứng dụng. Mục tiêu của các bộ GC hiện đại là giảm thời gian tạm dừng xuống thấp nhất.

### Các bộ GC phổ biến

| Bộ GC | Đặc điểm |
|---|---|
| **Serial GC** | Một thread, đơn giản, hợp với ứng dụng nhỏ |
| **Parallel GC** | Nhiều thread, ưu tiên thông lượng |
| **G1 GC** | Mặc định từ Java 9, chia Heap thành nhiều region, cân bằng giữa thông lượng và độ trễ |
| **ZGC** | Thời gian tạm dừng cực thấp, hợp với Heap rất lớn |
| **Shenandoah** | Mục tiêu tương tự ZGC, độ trễ thấp |

**G1 GC** chia Heap thành nhiều region nhỏ bằng nhau. Mỗi region đóng vai trò Eden, Survivor hoặc Old tùy thời điểm. G1 ưu tiên dọn những region chứa nhiều rác nhất trước, vì vậy có tên Garbage First.

Lưu ý: có GC **không có nghĩa là không thể rò rỉ bộ nhớ**. Nếu chương trình vẫn giữ tham chiếu tới object không dùng nữa, ví dụ thêm mãi vào một `List` static, GC sẽ không thu hồi được và cuối cùng gây `OutOfMemoryError`.

---

## 3.9 JNI và thư viện native

**JNI**, Java Native Interface, cho phép mã Java gọi hàm viết bằng C hoặc C++ và ngược lại.

- Method native được khai báo với từ khóa `native` và không có thân trong Java.
- Phần hiện thực nằm trong thư viện native: file `.dll` trên Windows, `.so` trên Linux, `.dylib` trên macOS.
- Chính thư viện chuẩn Java cũng dùng native cho các thao tác cấp thấp như đọc file, mạng, lấy thời gian hệ thống.
- Dùng JNI làm mất tính độc lập nền tảng và có thể làm JVM sập nếu mã native lỗi, nên chỉ dùng khi thật cần.
- Từ Java 22, **Foreign Function and Memory API** là cách mới, an toàn hơn để gọi mã native.

---

## 3.10 Câu hỏi ôn tập

1. Kể tên ba thành phần chính của JVM và nhiệm vụ của mỗi thành phần.
2. Parent Delegation hoạt động thế nào? Nó bảo vệ ứng dụng khỏi điều gì?
3. Phân biệt `ClassNotFoundException` và `NoClassDefFoundError`.
4. Sau bước Prepare, biến `static int x = 5` có giá trị bao nhiêu? Sau Initialization thì sao?
5. Vùng nhớ nào dùng chung, vùng nào riêng cho từng thread?
6. Metaspace khác PermGen ở điểm nào?
7. Vì sao ứng dụng Java chạy nhanh dần sau khi khởi động?
8. Object nào được GC coi là rác? GC Roots gồm những gì?
9. Mô tả hành trình của một object từ Eden tới Old Generation.
10. Có GC thì Java còn bị rò rỉ bộ nhớ không? Cho ví dụ.
