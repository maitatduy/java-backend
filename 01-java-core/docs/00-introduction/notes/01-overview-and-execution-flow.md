# 1. Tổng quan về Java và quy trình thực thi

## Mục lục

1. [Java là gì](#11-java-là-gì)
2. [Đặc điểm nổi bật](#12-đặc-điểm-nổi-bật)
3. [Bytecode là gì](#13-bytecode-là-gì)
4. [Quy trình từ mã nguồn đến chương trình chạy](#14-quy-trình-từ-mã-nguồn-đến-chương-trình-chạy)
5. [Compile time và Runtime](#15-compile-time-và-runtime)
6. [Write once, run anywhere](#16-write-once-run-anywhere)
7. [Java là ngôn ngữ biên dịch hay thông dịch](#17-java-là-ngôn-ngữ-biên-dịch-hay-thông-dịch)
8. [Câu hỏi ôn tập](#18-câu-hỏi-ôn-tập)

---

## 1.1 Java là gì

Java là ngôn ngữ lập trình hướng đối tượng, kiểu tĩnh, được Sun Microsystems phát hành năm 1995. Năm 2010, Oracle mua lại Sun và tiếp tục phát triển Java. Hiện nay mã nguồn chính của Java được phát triển mở trong dự án **OpenJDK**.

Điểm làm Java khác biệt so với C hay C++ là chương trình Java **không chạy trực tiếp trên hệ điều hành**. Mã nguồn được dịch sang một dạng trung gian gọi là **bytecode**, sau đó một chương trình khác là **JVM** đọc và thực thi bytecode này.

Java được dùng rộng rãi cho:

- **Backend và hệ thống doanh nghiệp:** Spring Boot, microservices, hệ thống ngân hàng, thương mại điện tử.
- **Ứng dụng Android:** Android dùng Java và Kotlin làm ngôn ngữ chính.
- **Big data:** Hadoop, Kafka, Spark đều chạy trên JVM.
- **Công cụ phát triển:** IntelliJ IDEA, Maven, Gradle cũng được viết bằng Java.

Phiên bản Java được đánh số theo chu kỳ 6 tháng một lần. Các bản **LTS**, tức hỗ trợ dài hạn, gồm Java 8, 11, 17, 21. Dự án này dùng **Java 17**.

---

## 1.2 Đặc điểm nổi bật

| Đặc điểm | Giải thích |
|---|---|
| **Độc lập nền tảng** | Cùng một file bytecode chạy được trên Windows, Linux, macOS miễn là có JVM |
| **Hướng đối tượng** | Mọi thành phần được tổ chức thành class và object, hỗ trợ đóng gói, kế thừa, đa hình, trừu tượng |
| **Kiểu tĩnh** | Kiểu dữ liệu của biến được xác định lúc viết mã, nhiều lỗi được phát hiện ngay khi biên dịch |
| **Quản lý bộ nhớ tự động** | Lập trình viên không phải tự giải phóng bộ nhớ, Garbage Collector làm việc này |
| **An toàn** | Không có con trỏ trực tiếp như C, bytecode được kiểm tra trước khi chạy |
| **Đa luồng** | Hỗ trợ thread ngay trong ngôn ngữ và thư viện chuẩn |
| **Hiệu năng cao** | JIT Compiler biên dịch các đoạn mã chạy nhiều thành mã máy trong lúc chạy |
| **Hệ sinh thái lớn** | Thư viện chuẩn phong phú cùng hàng trăm nghìn thư viện mã nguồn mở |

---

## 1.3 Bytecode là gì

**Bytecode** là tập lệnh dành riêng cho JVM. Nó nằm giữa mã nguồn mà con người đọc được và mã máy mà CPU thực thi.

So sánh ba dạng mã:

| Dạng mã | Ai đọc được | Phụ thuộc nền tảng | Ví dụ |
|---|---|---|---|
| Mã nguồn | Con người | Không | `int x = a + b;` |
| Bytecode | JVM | Không | `iload_1`, `iload_2`, `iadd`, `istore_3` |
| Mã máy | CPU | Có, khác nhau giữa x86 và ARM | Các lệnh nhị phân của CPU |

Một số điều cần biết về file `.class`:

- Mỗi class trong mã nguồn sinh ra một file `.class` riêng, kể cả inner class.
- File `.class` luôn bắt đầu bằng 4 byte `CAFEBABE`, gọi là magic number, để JVM nhận biết đây là file class hợp lệ.
- File `.class` chứa phiên bản bytecode. JVM cũ không chạy được bytecode của phiên bản mới hơn và sẽ báo lỗi `UnsupportedClassVersionError`.
- Ngoài các lệnh, file `.class` còn chứa **constant pool**: bảng lưu tên class, tên method, chuỗi hằng và các hằng số khác.

---

## 1.4 Quy trình từ mã nguồn đến chương trình chạy

Một chương trình Java đi qua các bước sau:

1. **Viết mã nguồn:** lập trình viên viết file `HelloWorld.java`.
2. **Biên dịch:** công cụ `javac` đọc file `.java`, kiểm tra cú pháp và kiểu dữ liệu. Nếu không có lỗi, `javac` sinh ra file `HelloWorld.class` chứa bytecode.
3. **Khởi động JVM:** lệnh `java HelloWorld` khởi động một tiến trình JVM mới.
4. **Nạp class:** ClassLoader tìm file `HelloWorld.class` và đưa nó vào bộ nhớ.
5. **Kiểm tra bytecode:** Bytecode Verifier đảm bảo bytecode hợp lệ, không vi phạm quy tắc an toàn như truy cập sai kiểu hay tràn stack.
6. **Thực thi:** Execution Engine chạy method `main`. Ban đầu Interpreter thông dịch từng lệnh, sau đó JIT Compiler biên dịch những đoạn mã chạy nhiều thành mã máy để chạy nhanh hơn.
7. **Kết thúc:** khi method `main` kết thúc và không còn thread nào khác đang chạy, JVM dừng lại.

Điểm quan trọng: **`javac` chỉ chạy một lần** khi build, còn **JVM chạy mỗi lần** khởi động chương trình.

---

## 1.5 Compile time và Runtime

Đây là hai giai đoạn hoàn toàn tách biệt và nên phân biệt rõ vì lỗi ở mỗi giai đoạn có bản chất khác nhau.

| Tiêu chí | Compile time | Runtime |
|---|---|---|
| **Thời điểm** | Lúc chạy `javac` | Lúc chạy `java` |
| **Công cụ** | Trình biên dịch `javac` | JVM |
| **Đầu vào** | File `.java` | File `.class` |
| **Đầu ra** | File `.class` | Kết quả chương trình |
| **Loại lỗi** | Compile error | Exception hoặc Error |
| **Ví dụ lỗi** | Thiếu dấu chấm phẩy, sai kiểu, gọi method không tồn tại | Chia cho 0, truy cập phần tử ngoài mảng, gọi method trên biến null, hết bộ nhớ |

Quy tắc nên nhớ: **lỗi phát hiện ở compile time luôn rẻ hơn lỗi ở runtime**. Đây là lý do Java chọn kiểu tĩnh: trình biên dịch bắt được nhiều lỗi trước khi chương trình đến tay người dùng.

---

## 1.6 Write once, run anywhere

Khẩu hiệu "viết một lần, chạy mọi nơi" mô tả khả năng độc lập nền tảng của Java.

Cơ chế hoạt động:

- `javac` sinh ra bytecode giống hệt nhau trên mọi hệ điều hành.
- Mỗi hệ điều hành và kiến trúc CPU có một bản JVM riêng. JVM trên Windows x64 khác JVM trên macOS ARM.
- Mỗi bản JVM biết cách dịch bytecode thành mã máy của nền tảng nó đang chạy.

Kết quả là lập trình viên chỉ cần phân phối file `.class` hoặc `.jar`. Người dùng ở bất kỳ nền tảng nào chỉ cần cài JVM phù hợp.

Cần hiểu đúng giới hạn của khẩu hiệu này:

- **Bytecode độc lập nền tảng, nhưng JVM thì không.**
- Chương trình vẫn có thể phụ thuộc nền tảng nếu dùng đường dẫn file kiểu Windows, gọi lệnh hệ điều hành, hoặc dùng thư viện native.

---

## 1.7 Java là ngôn ngữ biên dịch hay thông dịch

Câu trả lời chính xác là **cả hai**.

- **Biên dịch:** `javac` biên dịch mã nguồn thành bytecode.
- **Thông dịch:** khi chạy, Interpreter của JVM thông dịch bytecode.
- **Biên dịch tức thời:** JIT Compiler biên dịch bytecode thành mã máy ngay trong lúc chạy.

Vì vậy Java thường được gọi là ngôn ngữ **biên dịch sang bytecode rồi thực thi trên máy ảo**. Mô hình này kết hợp ưu điểm của cả hai: kiểm tra lỗi sớm như ngôn ngữ biên dịch và tính di động như ngôn ngữ thông dịch.

---

## 1.8 Câu hỏi ôn tập

1. Bytecode là gì? Vì sao Java không biên dịch thẳng ra mã máy?
2. File `.class` bắt đầu bằng magic number nào?
3. Kể ba lỗi compile time và ba lỗi runtime.
4. Vì sao nói bytecode độc lập nền tảng nhưng JVM thì không?
5. Java là ngôn ngữ biên dịch hay thông dịch? Giải thích.
6. Điều gì xảy ra khi chạy file `.class` biên dịch bằng Java 21 trên JVM Java 17?
