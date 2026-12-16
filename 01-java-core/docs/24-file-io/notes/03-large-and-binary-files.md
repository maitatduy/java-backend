# 3. Đọc ghi file lớn và nhị phân

## Mục lục

1. [Vì sao cần cách khác cho file lớn](#31-vì-sao-cần-cách-khác-cho-file-lớn)
2. [BufferedReader](#32-bufferedreader)
3. [Files.lines](#33-fileslines)
4. [BufferedWriter và PrintWriter](#34-bufferedwriter-và-printwriter)
5. [File nhị phân](#35-file-nhị-phân)
6. [Xử lý CSV](#36-xử-lý-csv)
7. [Bẫy mã hóa và dòng](#37-bẫy-mã-hóa-và-dòng)
8. [Câu hỏi ôn tập](#38-câu-hỏi-ôn-tập)

---

## 3.1 Vì sao cần cách khác cho file lớn

`Files.readAllLines` với file log 2 GB sẽ cố đưa cả 2 GB vào heap, thực tế còn nhiều hơn vì mỗi `String` tốn thêm bộ nhớ. Kết quả: `OutOfMemoryError`.

File lớn phải xử lý **từng phần**: đọc một dòng, xử lý, bỏ đi, đọc dòng tiếp. Bộ nhớ dùng gần như cố định bất kể file lớn tới đâu.

| Kích thước | Cách đọc văn bản |
|---|---|
| Nhỏ, vài MB | `Files.readString`, `readAllLines` |
| Lớn hoặc không biết trước | `Files.lines`, `BufferedReader` |

---

## 3.2 BufferedReader

```java
try (BufferedReader r = Files.newBufferedReader(path)) {          // UTF-8
    String line;
    while ((line = r.readLine()) != null) {
        process(line);
    }
}
```

`readLine()` trả về dòng **không có** ký tự xuống dòng, hết file trả `null`. Nhận diện cả `\n`, `\r\n`, `\r`.

Charset khác:

```java
Files.newBufferedReader(path, StandardCharsets.UTF_16);
```

Đọc từ bàn phím, như đã dùng `Scanner` ở các phần trước:

```java
BufferedReader in = new BufferedReader(new InputStreamReader(System.in));
String input = in.readLine();
```

---

## 3.3 Files.lines

Đọc **lười** từng dòng thành `Stream<String>`, kết hợp với Stream API:

```java
try (Stream<String> lines = Files.lines(path)) {
    long errors = lines.filter(l -> l.contains("ERROR")).count();
}

try (Stream<String> lines = Files.lines(logFile)) {
    Map<String, Long> byLevel = lines
            .map(l -> l.split(" ")[2])
            .collect(Collectors.groupingBy(Function.identity(), Collectors.counting()));
}
```

**Bắt buộc** đặt trong try-with-resources. `Stream` thường không cần đóng, nhưng stream từ `Files.lines` giữ file mở. Quên đóng là rò rỉ file handle, và lỗi chỉ lộ ra sau khi chạy lâu.

Exception khi đọc trong stream bị bọc thành `UncheckedIOException`.

---

## 3.4 BufferedWriter và PrintWriter

```java
try (BufferedWriter w = Files.newBufferedWriter(path)) {           // UTF-8, ghi đè
    w.write("id,name");
    w.newLine();                    // xuống dòng theo hệ điều hành
    for (User u : users) {
        w.write(u.getId() + "," + u.getName());
        w.newLine();
    }
}   // close tự gọi flush, đẩy bộ đệm xuống đĩa

Files.newBufferedWriter(path, StandardOpenOption.APPEND);
```

`PrintWriter` có `printf`, `println` tiện hơn:

```java
try (PrintWriter pw = new PrintWriter(Files.newBufferedWriter(path))) {
    pw.printf("%-10s %8.2f%n", "Bút", 12_500.0);
}
```

Lưu ý: `PrintWriter` **nuốt** `IOException`, phải gọi `checkError()` để biết có lỗi. Với dữ liệu quan trọng, dùng `BufferedWriter`.

**`flush`**: dữ liệu nằm trong bộ đệm tới khi bộ đệm đầy, gọi `flush()`, hoặc `close()`. Chương trình dừng đột ngột trước đó thì mất dữ liệu cuối.

---

## 3.5 File nhị phân

Ảnh, PDF, zip đọc ghi bằng **luồng byte**:

```java
try (InputStream in = Files.newInputStream(src);
     OutputStream out = Files.newOutputStream(dst)) {
    byte[] buffer = new byte[8192];
    int n;
    while ((n = in.read(buffer)) != -1) {
        out.write(buffer, 0, n);
    }
}
```

`read(buffer)` trả số byte **thực sự** đọc được, có thể ít hơn kích thước bộ đệm, hết dữ liệu trả `-1`. Phải ghi đúng `n` byte, không ghi cả mảng.

Từ Java 9 có sẵn:

```java
try (InputStream in = Files.newInputStream(src);
     OutputStream out = Files.newOutputStream(dst)) {
    in.transferTo(out);
}

byte[] all = in.readAllBytes();         // chỉ cho dữ liệu nhỏ
```

`read()` không tham số trả về **một byte** dạng `int` từ 0 tới 255, hoặc `-1` khi hết. Kiểu `int` để phân biệt được byte `0xFF` với `-1`.

**Serialization**: `ObjectOutputStream` ghi cả object ra byte, `ObjectInputStream` đọc lại. Cơ chế này có nhiều lỗ hổng bảo mật khi đọc dữ liệu không tin cậy và gắn chặt với cấu trúc class. Trong backend hiện đại, dùng **JSON** qua Jackson thay thế.

---

## 3.6 Xử lý CSV

CSV, comma-separated values, là định dạng phổ biến để nhập xuất dữ liệu:

```text
id,name,email,balance
1,An,an@mail.com,150000
2,Bình,binh@mail.com,0
```

Đọc đơn giản:

```java
record Customer(long id, String name, String email, BigDecimal balance) { }

List<Customer> customers;
try (Stream<String> lines = Files.lines(csv)) {
    customers = lines
            .skip(1)                                // bỏ dòng tiêu đề
            .filter(Predicate.not(String::isBlank))
            .map(line -> line.split(",", -1))       // -1: giữ cột rỗng ở cuối
            .map(c -> new Customer(Long.parseLong(c[0]), c[1], c[2], new BigDecimal(c[3])))
            .toList();
}
```

Ghi:

```java
List<String> rows = new ArrayList<>();
rows.add("id,name,email,balance");
customers.forEach(c -> rows.add(String.join(",", String.valueOf(c.id()), c.name(), c.email(), c.balance().toPlainString())));
Files.write(out, rows);
```

`split(",")` không xử lý được giá trị chứa dấu phẩy trong ngoặc kép như `"Nguyễn, An"`, xuống dòng trong ô, ký tự BOM. Dữ liệu thật dùng thư viện như **OpenCSV** hoặc **Apache Commons CSV**.

Dữ liệu lỗi ở một dòng không nên làm hỏng cả file: bắt exception từng dòng, ghi lại số dòng lỗi và tiếp tục.

---

## 3.7 Bẫy mã hóa và dòng

| Bẫy | Triệu chứng | Cách tránh |
|---|---|---|
| `FileReader`, `FileWriter` không truyền charset | Tiếng Việt thành ký tự lạ trên Java 17 Windows | `Files.newBufferedReader` hoặc truyền `UTF_8` |
| `new String(bytes)`, `getBytes()` không charset | Như trên | Luôn truyền `StandardCharsets.UTF_8` |
| File UTF-8 có BOM do Excel tạo | Cột đầu tiên có ký tự `﻿` ẩn | Bỏ BOM khi đọc dòng đầu |
| Excel mở CSV UTF-8 không BOM | Lỗi font tiếng Việt | Ghi thêm BOM khi xuất cho Excel |
| Đọc file sai charset | `MalformedInputException: Input length = 1` | Xác định đúng charset |
| Xuống dòng khác nhau | `\r` thừa cuối dòng khi tự `split("\n")` | Dùng `readLine`, `lines()` |

`String.lines()` của Java 11 cũng tách đúng mọi kiểu xuống dòng.

---

## 3.8 Câu hỏi ôn tập

1. Vì sao không dùng `readAllLines` cho file 2 GB?
2. Viết vòng lặp đọc từng dòng bằng `BufferedReader`.
3. Vì sao `Files.lines` bắt buộc dùng try-with-resources?
4. `flush` là gì? Dữ liệu có thể mất khi nào?
5. Vì sao `PrintWriter` không phù hợp cho dữ liệu quan trọng?
6. Khi đọc nhị phân vào `byte[] buffer`, vì sao phải ghi `out.write(buffer, 0, n)`?
7. Vì sao không nên dùng Java serialization trong backend hiện đại?
8. `split(",")` gặp vấn đề gì với CSV thật?
9. Nêu ba bẫy mã hóa và cách tránh.
