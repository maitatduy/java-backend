# 1. Tổng quan I/O

## Mục lục

1. [I/O là gì](#11-io-là-gì)
2. [java.io và java.nio.file](#12-javaio-và-javaniofile)
3. [Luồng byte và luồng ký tự](#13-luồng-byte-và-luồng-ký-tự)
4. [Decorator và bộ đệm](#14-decorator-và-bộ-đệm)
5. [Charset](#15-charset)
6. [Đóng tài nguyên](#16-đóng-tài-nguyên)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 I/O là gì

**I/O**, Input và Output, là trao đổi dữ liệu giữa chương trình và bên ngoài: file, bàn phím, màn hình, mạng.

Trong backend, làm việc với file trực tiếp gặp khi:

- Đọc file cấu hình, file dữ liệu mẫu.
- Nhập dữ liệu từ CSV, Excel do người dùng tải lên.
- Xuất báo cáo, hóa đơn ra file.
- Lưu file upload: ảnh đại diện, tài liệu.
- Ghi log, dù thường do thư viện như Logback đảm nhận.

Đọc ghi file chậm hơn bộ nhớ hàng nghìn lần, có thể thất bại vì nhiều lý do: file không tồn tại, không có quyền, ổ đầy. Vì vậy hầu hết method I/O ném **`IOException`**, một checked exception.

---

## 1.2 java.io và java.nio.file

| | `java.io` | `java.nio.file`, NIO.2 |
|---|---|---|
| Có từ | Java 1.0 | Java 7 |
| Đại diện đường dẫn | `File` | `Path` |
| Thao tác file | Method của `File` | Class tiện ích `Files` |
| Báo lỗi | `File.delete()` trả `false`, không nói lý do | Ném exception có lý do cụ thể |
| Đọc file nhỏ một dòng code | Không | `Files.readString`, `readAllLines` |
| Tích hợp Stream API | Không | `Files.lines`, `Files.walk` |
| Symbolic link, quyền, thuộc tính | Hạn chế | Đầy đủ |

```java
// cũ
File f = new File("data.txt");
boolean ok = f.delete();            // false: không tồn tại? không có quyền? không biết

// mới
Path p = Path.of("data.txt");
Files.delete(p);                    // NoSuchFileException, AccessDeniedException...
```

Code mới dùng **`Path`** và **`Files`**. Các class luồng như `InputStream`, `BufferedReader` của `java.io` vẫn dùng, nhưng tạo chúng qua `Files.newInputStream`, `Files.newBufferedReader`.

Chuyển đổi khi gặp API cũ: `file.toPath()`, `path.toFile()`.

---

## 1.3 Luồng byte và luồng ký tự

**Stream** trong I/O là một dòng dữ liệu đọc hoặc ghi tuần tự, khác với Stream API ở phần 21.

| | Luồng byte | Luồng ký tự |
|---|---|---|
| Đơn vị | `byte`, 8 bit | `char`, ký tự Unicode |
| Class gốc đọc | `InputStream` | `Reader` |
| Class gốc ghi | `OutputStream` | `Writer` |
| Dùng cho | Ảnh, PDF, file zip, dữ liệu nhị phân | Văn bản: txt, csv, json |
| Cần charset | Không | **Có** |

```text
InputStream                         Reader
├── FileInputStream                 ├── InputStreamReader      byte -> char theo charset
├── ByteArrayInputStream            │   └── FileReader
├── BufferedInputStream             ├── BufferedReader
└── ObjectInputStream               └── StringReader

OutputStream                        Writer
├── FileOutputStream                ├── OutputStreamWriter     char -> byte theo charset
├── ByteArrayOutputStream           │   └── FileWriter
├── BufferedOutputStream            ├── BufferedWriter
└── PrintStream  (System.out)       └── PrintWriter
```

`InputStreamReader` và `OutputStreamWriter` là **cầu nối**: biến luồng byte thành luồng ký tự bằng một charset.

---

## 1.4 Decorator và bộ đệm

Các class luồng được thiết kế theo mẫu **Decorator**: bọc một luồng bên trong để thêm chức năng.

```java
InputStream raw = new FileInputStream("data.txt");          // đọc byte từ file
Reader reader = new InputStreamReader(raw, UTF_8);          // byte -> char
BufferedReader br = new BufferedReader(reader);             // thêm bộ đệm, readLine()

// NIO.2 làm cả ba bước trong một dòng
BufferedReader br = Files.newBufferedReader(Path.of("data.txt"));
```

**Bộ đệm** quan trọng cho hiệu năng. Không có bộ đệm, mỗi lần `read()` một byte là một lời gọi hệ điều hành. Có bộ đệm, Java đọc một khối 8 KB một lần rồi trả dần từ bộ nhớ.

| Cách đọc file 10 MB | Số lời gọi hệ điều hành |
|---|---|
| `FileInputStream.read()` từng byte | Khoảng 10 triệu |
| `BufferedInputStream` | Khoảng 1.300 |

Luôn dùng luồng có bộ đệm, hoặc đọc theo mảng `byte[]`.

---

## 1.5 Charset

File chỉ chứa byte. Để thành chữ cần biết **bảng mã**, charset:

```java
byte[] bytes = "é".getBytes(StandardCharsets.UTF_8);   // 2 byte
new String(bytes, StandardCharsets.ISO_8859_1);        // "Ã©": giải mã sai bảng mã
```

| Charset | Đặc điểm |
|---|---|
| **UTF-8** | Chuẩn của web và hầu hết hệ thống, 1 tới 4 byte mỗi ký tự, hỗ trợ tiếng Việt |
| ISO-8859-1, Latin-1 | 1 byte, chỉ ký tự Tây Âu |
| windows-1252 | Mặc định của Java 17 trên Windows tiếng Anh |
| UTF-16 | Cách Java lưu `String` bên trong |

**Charset mặc định**:

- Java 17 trở về trước: theo hệ điều hành. Windows thường là `windows-1252`, Linux thường là `UTF-8`.
- Từ **Java 18**: mặc định là **UTF-8** trên mọi hệ điều hành.

Code chạy đúng trên máy dev Linux nhưng lỗi font tiếng Việt trên server Windows là triệu chứng điển hình. Cách phòng:

- Method của `Files` như `readString`, `writeString`, `newBufferedReader` **mặc định UTF-8** bất kể phiên bản Java.
- `FileReader`, `FileWriter`, `new String(bytes)`, `getBytes()` không tham số dùng charset mặc định: luôn truyền `StandardCharsets.UTF_8`.
- Biên dịch bằng `javac -encoding UTF-8`, Maven đặt `project.build.sourceEncoding` là `UTF-8`.

---

## 1.6 Đóng tài nguyên

Luồng giữ **tài nguyên hệ điều hành**: file handle, socket. Không đóng sẽ:

- Rò rỉ file handle, tới giới hạn thì không mở thêm file được: `Too many open files`.
- Dữ liệu ghi còn nằm trong bộ đệm, chưa xuống đĩa.
- Trên Windows, file bị khóa, không xóa hay đổi tên được.

Luôn dùng **try-with-resources** đã học ở phần 15:

```java
try (BufferedReader br = Files.newBufferedReader(path);
     BufferedWriter bw = Files.newBufferedWriter(out)) {
    String line;
    while ((line = br.readLine()) != null) {
        bw.write(line.toUpperCase());
        bw.newLine();
    }
}   // bw đóng trước, rồi br, kể cả khi có exception
```

Đóng luồng ngoài cùng là đủ: nó tự đóng luồng bên trong.

`Files.readString`, `Files.readAllLines`, `Files.writeString` tự mở và đóng, không cần try-with-resources. `Files.lines`, `Files.list`, `Files.walk` trả `Stream` giữ file mở, **phải** đóng.

---

## 1.7 Câu hỏi ôn tập

1. Vì sao hầu hết method I/O ném `IOException`?
2. `File` và `Path` khác nhau thế nào? Vì sao nên dùng `Files.delete` thay cho `File.delete`?
3. Luồng byte và luồng ký tự khác nhau thế nào? Đọc file ảnh dùng loại nào?
4. `InputStreamReader` làm nhiệm vụ gì?
5. Vì sao luồng có bộ đệm nhanh hơn nhiều?
6. Charset mặc định của Java 17 và Java 18 khác nhau thế nào? Phòng lỗi mã hóa ra sao?
7. Không đóng luồng gây ra vấn đề gì?
8. Method nào của `Files` phải đóng sau khi dùng?
