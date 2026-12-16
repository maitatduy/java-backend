# 2. JDK, JRE và JVM

## Mục lục

1. [Tổng quan](#21-tổng-quan)
2. [JVM: Java Virtual Machine](#22-jvm-java-virtual-machine)
3. [JRE: Java Runtime Environment](#23-jre-java-runtime-environment)
4. [JDK: Java Development Kit](#24-jdk-java-development-kit)
5. [Quan hệ giữa ba thành phần](#25-quan-hệ-giữa-ba-thành-phần)
6. [Các bản JDK phổ biến](#26-các-bản-jdk-phổ-biến)
7. [Thay đổi từ Java 9 và Java 11](#27-thay-đổi-từ-java-9-và-java-11)
8. [Câu hỏi ôn tập](#28-câu-hỏi-ôn-tập)

---

## 2.1 Tổng quan

Ba khái niệm này thường bị nhầm lẫn vì chúng lồng vào nhau:

- **JVM** là máy ảo thực thi bytecode.
- **JRE** là JVM cộng với thư viện chuẩn, đủ để chạy ứng dụng.
- **JDK** là JRE cộng với công cụ phát triển, đủ để viết và build ứng dụng.

Công thức ngắn gọn:

```text
JDK = JRE + công cụ phát triển
JRE = JVM + thư viện chuẩn
```

---

## 2.2 JVM: Java Virtual Machine

**JVM** là một chương trình chạy trên hệ điều hành, có nhiệm vụ đọc và thực thi bytecode. Gọi là "máy ảo" vì nó mô phỏng một máy tính có tập lệnh riêng là bytecode.

Nhiệm vụ chính của JVM:

- **Nạp class:** tìm và đưa file `.class` vào bộ nhớ khi cần.
- **Kiểm tra bytecode:** đảm bảo mã an toàn trước khi chạy.
- **Thực thi:** thông dịch bytecode và biên dịch phần mã chạy nhiều thành mã máy.
- **Quản lý bộ nhớ:** cấp phát vùng nhớ cho object và tự động thu hồi khi không còn dùng.
- **Quản lý thread:** tạo và điều phối các luồng thực thi.

Cần phân biệt ba nghĩa của từ JVM:

| Nghĩa | Giải thích |
|---|---|
| **Đặc tả** | Tài liệu JVM Specification mô tả JVM phải hoạt động thế nào |
| **Bản hiện thực** | Phần mềm cụ thể tuân theo đặc tả, phổ biến nhất là **HotSpot** trong OpenJDK |
| **Thực thể đang chạy** | Mỗi lần gõ lệnh `java`, một tiến trình JVM mới được tạo ra |

Vì JVM chỉ là đặc tả, có nhiều bản hiện thực khác nhau như HotSpot, Eclipse OpenJ9, GraalVM. Bytecode chạy được trên tất cả các bản này.

---

## 2.3 JRE: Java Runtime Environment

**JRE** là môi trường tối thiểu để **chạy** một ứng dụng Java đã được biên dịch.

Thành phần của JRE:

- **JVM:** để thực thi bytecode.
- **Thư viện chuẩn Java API:** các class có sẵn mà mọi chương trình đều dùng, ví dụ:
  - `java.lang`: `String`, `Object`, `Math`, `Thread`, được nạp tự động.
  - `java.util`: `List`, `Map`, `Set`, `Optional`.
  - `java.io` và `java.nio`: đọc ghi file và luồng dữ liệu.
  - `java.time`: xử lý ngày giờ.
  - `java.net`: lập trình mạng.
  - `java.sql`: kết nối cơ sở dữ liệu.
- **File cấu hình và tài nguyên** cần thiết khi chạy.

JRE **không có** trình biên dịch `javac`, nên không thể dùng JRE để build mã nguồn.

---

## 2.4 JDK: Java Development Kit

**JDK** là bộ công cụ đầy đủ cho lập trình viên, gồm JRE và các công cụ phát triển.

Các công cụ quan trọng trong JDK:

| Công cụ | Chức năng |
|---|---|
| `javac` | Biên dịch file `.java` thành `.class` |
| `java` | Khởi động JVM và chạy chương trình |
| `javap` | Dịch ngược file `.class`, hiển thị bytecode và cấu trúc class |
| `jshell` | Môi trường gõ và chạy thử lệnh Java tương tác, có từ Java 9 |
| `jar` | Đóng gói nhiều file `.class` và tài nguyên thành một file `.jar` |
| `javadoc` | Sinh tài liệu HTML từ comment trong mã nguồn |
| `jdb` | Trình gỡ lỗi dòng lệnh |
| `jlink` | Tạo runtime tùy chỉnh chỉ gồm những module cần thiết |
| `jps`, `jstack`, `jmap`, `jcmd` | Giám sát tiến trình JVM, xem thread, xem bộ nhớ |

Khi cài Java để lập trình, **luôn cài JDK**. Biến môi trường `JAVA_HOME` thường trỏ tới thư mục cài JDK để Maven, Gradle và IDE tìm được Java.

---

## 2.5 Quan hệ giữa ba thành phần

Hình dung ba thành phần như ba lớp lồng nhau: JDK bao ngoài cùng, bên trong là JRE, trong cùng là JVM.

| Tiêu chí | JVM | JRE | JDK |
|---|---|---|---|
| **Vai trò** | Thực thi bytecode | Chạy ứng dụng Java | Phát triển ứng dụng Java |
| **Thành phần** | ClassLoader, vùng nhớ, Execution Engine | JVM và thư viện chuẩn | JRE và công cụ phát triển |
| **Có `javac` không** | Không | Không | Có |
| **Ai cần** | Nằm sẵn trong JRE | Người chỉ chạy ứng dụng | Lập trình viên |
| **Phụ thuộc hệ điều hành** | Có | Có | Có |

Một nhầm lẫn thường gặp: nghĩ rằng JDK độc lập nền tảng. Thực tế cả JDK, JRE và JVM đều có bản riêng cho từng hệ điều hành. Thứ độc lập nền tảng là **bytecode**.

---

## 2.6 Các bản JDK phổ biến

OpenJDK là mã nguồn chung. Nhiều tổ chức build lại OpenJDK và phát hành dưới tên riêng:

| Bản phát hành | Đơn vị | Ghi chú |
|---|---|---|
| **Eclipse Temurin** | Adoptium | Miễn phí, phổ biến, máy hiện tại đang dùng bản này |
| **Oracle JDK** | Oracle | Có điều khoản giấy phép riêng cho mục đích thương mại |
| **Amazon Corretto** | Amazon | Miễn phí, tối ưu cho AWS |
| **Microsoft Build of OpenJDK** | Microsoft | Miễn phí, dùng nhiều trên Azure |
| **GraalVM** | Oracle | Hỗ trợ biên dịch native image, khởi động rất nhanh |

Về mặt chức năng, các bản này gần như giống nhau vì cùng build từ OpenJDK. Khác biệt chủ yếu nằm ở giấy phép, thời gian hỗ trợ và một số tối ưu riêng.

---

## 2.7 Thay đổi từ Java 9 và Java 11

**Java 9** giới thiệu **hệ thống module**:

- Thư viện chuẩn được chia thành các module như `java.base`, `java.sql`, `java.xml`.
- `java.base` là module lõi, mọi chương trình đều cần.
- Nhờ module, có thể tạo runtime chỉ chứa phần cần dùng.

**Java 11** bỏ việc phát hành JRE riêng:

- Oracle và OpenJDK không còn cung cấp bộ cài JRE độc lập.
- Lập trình viên cài JDK.
- Khi triển khai, dùng `jlink` để tạo runtime gọn nhẹ chỉ gồm các module ứng dụng cần. Runtime này thường nhỏ hơn nhiều so với JRE đầy đủ.
- Trong thực tế, ứng dụng thường được đóng gói vào Docker image dựa trên một base image có sẵn JDK hoặc runtime.

---

## 2.8 Câu hỏi ôn tập

1. Phân biệt JDK, JRE, JVM trong một câu cho mỗi khái niệm.
2. Máy chỉ có JRE thì có biên dịch được file `.java` không? Vì sao?
3. HotSpot là gì? Kể tên thêm một bản hiện thực JVM khác.
4. `java.lang` có gì đặc biệt so với các package khác?
5. Từ Java 11, làm thế nào để có một runtime gọn nhẹ khi triển khai?
6. Biến môi trường `JAVA_HOME` dùng để làm gì?
