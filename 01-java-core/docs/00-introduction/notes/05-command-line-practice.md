# 5. Thực hành với dòng lệnh

## Mục lục

1. [Chuẩn bị](#51-chuẩn-bị)
2. [Kiểm tra phiên bản Java](#52-kiểm-tra-phiên-bản-java)
3. [Biên dịch bằng javac](#53-biên-dịch-bằng-javac)
4. [Chạy bằng java](#54-chạy-bằng-java)
5. [Xem bytecode bằng javap](#55-xem-bytecode-bằng-javap)
6. [Chạy thẳng file nguồn](#56-chạy-thẳng-file-nguồn)
7. [Thử nhanh với jshell](#57-thử-nhanh-với-jshell)
8. [Đóng gói bằng jar](#58-đóng-gói-bằng-jar)
9. [Quan sát JVM đang chạy](#59-quan-sát-jvm-đang-chạy)
10. [Bài tập](#510-bài-tập)

---

## 5.1 Chuẩn bị

Tạo file `HelloWorld.java` trong package `com.backend.javacore.introduction`, đặt tại thư mục:

```text
src/main/java/com/backend/javacore/introduction/HelloWorld.java
```

Nội dung:

```java
package com.backend.javacore.introduction;

public class HelloWorld {
    public static void main(String[] args) {
        int a = 2;
        int b = 3;
        int sum = a + b;
        System.out.println("Hello, Java! Sum = " + sum);
    }
}
```

Mọi lệnh bên dưới chạy từ thư mục gốc của project `01-java-core`.

**Vì sao nên tự gõ lệnh thay vì bấm nút Run trong IDE?** IDE làm hộ toàn bộ các bước biên dịch và chạy. Tự gõ lệnh giúp thấy rõ vai trò của từng công cụ trong JDK và hiểu IDE thực sự làm gì phía sau.

---

## 5.2 Kiểm tra phiên bản Java

```powershell
java -version
javac -version
```

- `java -version` cho biết phiên bản **runtime**, tức JVM sẽ chạy chương trình.
- `javac -version` cho biết phiên bản **trình biên dịch**. Lệnh này chỉ có khi đã cài JDK.
- Hai phiên bản nên giống nhau. Nếu khác, thường là do biến `PATH` trỏ tới hai bản Java khác nhau.

Xem thêm thông tin chi tiết về JVM và các thiết lập mặc định:

```powershell
java -XshowSettings:properties -version
java -XX:+PrintCommandLineFlags -version
```

Lệnh thứ hai cho biết bộ GC đang dùng và kích thước Heap mặc định.

---

## 5.3 Biên dịch bằng javac

```powershell
javac -d out src/main/java/com/backend/javacore/introduction/HelloWorld.java
```

Giải thích:

- `javac` là trình biên dịch.
- `-d out` chỉ định thư mục đặt file `.class` sinh ra.
- `javac` tự tạo cấu trúc thư mục theo package: `out/com/backend/javacore/introduction/HelloWorld.class`.

Thử cố ý gây lỗi để thấy lỗi compile time: xóa một dấu chấm phẩy rồi biên dịch lại. `javac` sẽ báo lỗi, chỉ rõ dòng và vị trí, và **không** sinh file `.class`.

---

## 5.4 Chạy bằng java

```powershell
java -cp out com.backend.javacore.introduction.HelloWorld
```

Giải thích:

- `java` khởi động một tiến trình JVM.
- `-cp out` khai báo **classpath**: danh sách thư mục và file `.jar` mà Application ClassLoader sẽ tìm class.
- `com.backend.javacore.introduction.HelloWorld` là **tên đầy đủ** của class, không có đuôi `.class`.

Lỗi hay gặp:

| Thông báo | Nguyên nhân |
|---|---|
| `Could not find or load main class` | Sai classpath, sai tên class, hoặc thiếu tên package |
| `UnsupportedClassVersionError` | File `.class` được biên dịch bằng Java mới hơn JVM đang chạy |
| `NoSuchMethodError: main` | Class không có method `main` đúng chữ ký |

Theo dõi ClassLoader nạp những class nào:

```powershell
java -Xlog:class+load:file=classload.txt -cp out com.backend.javacore.introduction.HelloWorld
```

Mở file `classload.txt` sẽ thấy hàng trăm class lõi được nạp trước, rồi mới tới `HelloWorld`. Đây là minh chứng cho cơ chế nạp class đã học ở ghi chú số 3.

---

## 5.5 Xem bytecode bằng javap

```powershell
javap -c -cp out com.backend.javacore.introduction.HelloWorld
```

- `-c` hiển thị bytecode của từng method.
- Thêm `-v` để xem toàn bộ thông tin, gồm phiên bản bytecode và constant pool.

Trong kết quả của method `main` sẽ thấy các lệnh như:

```text
iconst_2      // đẩy hằng số 2 lên operand stack
istore_1      // lưu vào biến cục bộ số 1, tức a
iconst_3
istore_2      // b
iload_1       // đẩy a lên operand stack
iload_2       // đẩy b lên operand stack
iadd          // cộng hai giá trị trên đỉnh stack
istore_3      // lưu kết quả vào sum
```

Đây chính là cách **operand stack** và **local variable array** trong stack frame hoạt động. Mỗi phép tính đều đẩy giá trị lên stack, tính, rồi lưu kết quả về biến cục bộ.

---

## 5.6 Chạy thẳng file nguồn

Từ **Java 11**, có thể chạy một file nguồn đơn lẻ mà không cần gọi `javac`:

```powershell
java src/main/java/com/backend/javacore/introduction/HelloWorld.java
```

- JVM tự biên dịch file trong bộ nhớ rồi chạy luôn.
- Không có file `.class` nào được ghi ra ổ đĩa.
- Chỉ phù hợp cho chương trình nhỏ, một file, dùng để thử nghiệm nhanh. Dự án thật vẫn dùng Maven hoặc Gradle.

---

## 5.7 Thử nhanh với jshell

`jshell` là môi trường gõ lệnh Java tương tác, có từ Java 9. Không cần class, không cần method `main`.

```powershell
jshell
```

Trong `jshell` thử gõ:

```text
int x = 10
x * 2
String s = "Java"
s == "Java"
s.equals(new String("Java"))
/exit
```

`jshell` rất tiện để kiểm tra nhanh một cú pháp hoặc một method của thư viện chuẩn mà không phải tạo project.

---

## 5.8 Đóng gói bằng jar

```powershell
jar --create --file hello.jar --main-class com.backend.javacore.introduction.HelloWorld -C out .
java -jar hello.jar
```

- `jar` gom toàn bộ file `.class` trong `out` vào một file `hello.jar`.
- `--main-class` ghi vào file manifest class chứa method `main`, nhờ đó chạy được bằng `java -jar`.
- File `.jar` thực chất là file nén định dạng zip.

Trong thực tế, Maven làm việc này qua lệnh `mvn package`.

---

## 5.9 Quan sát JVM đang chạy

Khi một ứng dụng Java đang chạy, các công cụ sau giúp quan sát bên trong JVM:

| Lệnh | Công dụng |
|---|---|
| `jps` | Liệt kê các tiến trình JVM đang chạy kèm PID |
| `jcmd <PID> VM.flags` | Xem các tham số JVM đang dùng |
| `jcmd <PID> GC.heap_info` | Xem tình trạng Heap |
| `jstack <PID>` | In stack của toàn bộ thread, dùng khi ứng dụng bị treo |
| `jmap -histo <PID>` | Thống kê số lượng object theo class trên Heap |

Ngoài ra, **JDK Mission Control** và **VisualVM** là công cụ giao diện đồ họa để theo dõi bộ nhớ, thread và GC theo thời gian thực.

---

## 5.10 Bài tập

1. Biên dịch và chạy `HelloWorld` bằng dòng lệnh, không dùng IDE.
2. Cố ý tạo một lỗi compile time và một lỗi runtime, ghi lại thông báo lỗi của từng loại.
3. Dùng `javap -c` xem bytecode của `HelloWorld`, giải thích ý nghĩa từng lệnh trong method `main`.
4. Chạy với `-Xlog:class+load`, đếm xem có bao nhiêu class được nạp trước `HelloWorld`.
5. Viết một method đệ quy không có điểm dừng, chạy và quan sát `StackOverflowError`. Thử lại với `-Xss2m` và so sánh độ sâu đệ quy đạt được.
6. Viết chương trình thêm liên tục object vào một `List`, chạy với `-Xmx16m` và quan sát `OutOfMemoryError`.
7. Dùng `jshell` kiểm chứng sự khác nhau giữa `==` và `equals` khi so sánh chuỗi.
8. Đóng gói `HelloWorld` thành file `.jar` và chạy bằng `java -jar`.
