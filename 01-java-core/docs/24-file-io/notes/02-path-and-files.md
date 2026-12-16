# 2. Path và Files

## Mục lục

1. [Tạo Path](#21-tạo-path)
2. [Ghép và xử lý đường dẫn](#22-ghép-và-xử-lý-đường-dẫn)
3. [Đọc file nhỏ](#23-đọc-file-nhỏ)
4. [Ghi file nhỏ](#24-ghi-file-nhỏ)
5. [Kiểm tra file](#25-kiểm-tra-file)
6. [Tạo, sao chép, di chuyển, xóa](#26-tạo-sao-chép-di-chuyển-xóa)
7. [Exception thường gặp](#27-exception-thường-gặp)
8. [Câu hỏi ôn tập](#28-câu-hỏi-ôn-tập)

---

## 2.1 Tạo Path

```java
Path p1 = Path.of("data.txt");                      // tương đối, Java 11
Path p2 = Path.of("data", "users", "list.csv");     // ghép từng phần
Path p3 = Path.of("/var/app/config.yml");           // tuyệt đối
Path p4 = Paths.get("data.txt");                    // cách cũ, Java 7
```

Đường dẫn **tương đối** tính từ **thư mục làm việc hiện tại**, là nơi chạy lệnh `java`, không phải nơi đặt file `.class`. Chạy từ IDE và từ terminal có thể cho kết quả khác. Xem thư mục hiện tại:

```java
Path.of("").toAbsolutePath();
System.getProperty("user.dir");
```

Dấu phân cách khác nhau giữa hệ điều hành: Windows dùng `\`, Linux dùng `/`. `Path.of("a", "b")` tự chọn đúng. Trong chuỗi, viết `/` cũng chạy được trên Windows.

---

## 2.2 Ghép và xử lý đường dẫn

```java
Path dir = Path.of("fio");
Path file = dir.resolve("notes.txt");       // fio/notes.txt

file.getFileName();             // notes.txt
file.getParent();               // fio
file.getRoot();                 // null với đường dẫn tương đối
file.toAbsolutePath();          // đường dẫn đầy đủ

Path.of("a/b/../c/./d.txt").normalize();                    // a/c/d.txt
Path.of("/data/app").relativize(Path.of("/data/app/logs/x.log"));     // logs/x.log

file.resolveSibling("backup.txt");          // fio/backup.txt
file.toString().endsWith(".txt");
file.startsWith(dir);                       // so theo từng phần, không theo chuỗi
```

| Method | Ý nghĩa |
|---|---|
| `resolve(other)` | Ghép đường dẫn con |
| `resolveSibling(other)` | Thay tên file cùng thư mục |
| `normalize()` | Bỏ `.` và `..` |
| `relativize(other)` | Đường dẫn tương đối từ this tới other |
| `toAbsolutePath()` | Đường dẫn tuyệt đối |
| `toRealPath()` | Tuyệt đối, giải symbolic link, file phải tồn tại |

`Path` chỉ là **đường dẫn**, tạo `Path` không kiểm tra file có tồn tại hay không.

---

## 2.3 Đọc file nhỏ

```java
Path p = Path.of("notes.txt");

String all = Files.readString(p);                   // Java 11, cả file thành một chuỗi
List<String> lines = Files.readAllLines(p);         // từng dòng
byte[] bytes = Files.readAllBytes(p);               // nhị phân
```

Ba method trên đọc **toàn bộ** file vào bộ nhớ. Chỉ dùng cho file **nhỏ**, vài MB trở xuống. File lớn xem ghi chú 3.

Mặc định đọc theo **UTF-8**. File mã hóa khác phải truyền charset, nếu không gặp `MalformedInputException`:

```java
Files.readString(p, StandardCharsets.ISO_8859_1);
```

---

## 2.4 Ghi file nhỏ

```java
Files.writeString(p, "dòng 1\ndòng 2\n");                     // tạo mới hoặc ghi đè
Files.writeString(p, "dòng 3\n", StandardOpenOption.APPEND);  // thêm vào cuối
Files.write(p, List.of("a", "b", "c"));                       // mỗi phần tử một dòng
Files.write(p, bytes);
```

| `StandardOpenOption` | Ý nghĩa |
|---|---|
| Không truyền | `CREATE`, `TRUNCATE_EXISTING`, `WRITE`: tạo mới hoặc ghi đè |
| `APPEND` | Thêm vào cuối |
| `CREATE_NEW` | Chỉ tạo mới, file đã có thì ném `FileAlreadyExistsException` |
| `CREATE` | Tạo nếu chưa có |

Ghi file quan trọng an toàn hơn: ghi ra file tạm rồi đổi tên, tránh file hỏng nửa chừng nếu chương trình dừng giữa lúc ghi:

```java
Path tmp = Files.createTempFile(target.getParent(), "write", ".tmp");
Files.writeString(tmp, content);
Files.move(tmp, target, StandardCopyOption.REPLACE_EXISTING, StandardCopyOption.ATOMIC_MOVE);
```

---

## 2.5 Kiểm tra file

```java
Files.exists(p);
Files.notExists(p);
Files.isRegularFile(p);
Files.isDirectory(p);
Files.isReadable(p);
Files.isWritable(p);
Files.size(p);                          // byte
Files.getLastModifiedTime(p);
Files.probeContentType(p);              // "text/plain", có thể null
```

Cẩn thận với kiểm tra rồi làm:

```java
if (Files.exists(p)) {
    Files.delete(p);        // file có thể bị chương trình khác xóa giữa hai dòng
}
```

Thay vào đó cứ làm và xử lý exception, hoặc dùng method gộp sẵn như `deleteIfExists`.

---

## 2.6 Tạo, sao chép, di chuyển, xóa

```java
Files.createFile(p);                            // file đã có thì ném lỗi
Files.createDirectory(dir);                     // thư mục cha phải tồn tại
Files.createDirectories(dir.resolve("x/y/z"));  // tạo cả cây, đã có thì bỏ qua
Path tmp = Files.createTempFile("pre", ".tmp"); // trong thư mục tạm của hệ thống

Files.copy(src, dst);                                           // dst đã có thì lỗi
Files.copy(src, dst, StandardCopyOption.REPLACE_EXISTING);
Files.move(src, dst);                                           // cũng dùng để đổi tên
Files.move(src, dst, StandardCopyOption.ATOMIC_MOVE);

Files.delete(p);                    // không có thì NoSuchFileException
Files.deleteIfExists(p);            // trả true nếu đã xóa
```

`Files.delete` không xóa được thư mục còn chứa file, ném `DirectoryNotEmptyException`. Xóa cả cây xem ghi chú 4.

`Files.copy` cũng nhận `InputStream`, tiện khi lưu file upload:

```java
Files.copy(inputStream, target, StandardCopyOption.REPLACE_EXISTING);
```

---

## 2.7 Exception thường gặp

Mọi exception sau đều là con của `IOException`:

| Exception | Khi nào |
|---|---|
| `NoSuchFileException` | File hoặc thư mục không tồn tại |
| `FileAlreadyExistsException` | Tạo hoặc sao chép đè lên file đã có |
| `DirectoryNotEmptyException` | Xóa thư mục còn nội dung |
| `AccessDeniedException` | Không có quyền |
| `NotDirectoryException` | Liệt kê một file như thư mục |
| `MalformedInputException` | Đọc văn bản sai charset |
| `FileSystemException` | Lỗi chung, ví dụ file đang bị khóa trên Windows |

Bắt cụ thể khi cần xử lý khác nhau:

```java
try {
    return Files.readString(p);
} catch (NoSuchFileException e) {
    throw new ConfigMissingException(p, e);
} catch (IOException e) {
    throw new UncheckedIOException("Không đọc được " + p, e);
}
```

`UncheckedIOException` là bản unchecked của `IOException`, hữu ích khi gọi trong lambda hoặc khi tầng trên không xử lý được.

---

## 2.8 Câu hỏi ôn tập

1. Đường dẫn tương đối được tính từ đâu? Vì sao chạy từ IDE và terminal có thể khác?
2. `resolve`, `normalize`, `relativize` làm gì?
3. Tạo `Path` có kiểm tra file tồn tại không?
4. `readString`, `readAllLines` phù hợp với file kích thước nào?
5. Ghi thêm vào cuối file thế nào?
6. Vì sao "kiểm tra `exists` rồi xóa" không an toàn?
7. `createDirectory` và `createDirectories` khác nhau thế nào?
8. Kể năm exception con của `IOException` và khi nào gặp.
