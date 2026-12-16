# 5. Thực hành

## Mục lục

1. [Cấu trúc code gợi ý](#51-cấu-trúc-code-gợi-ý)
2. [Nội dung từng file](#52-nội-dung-từng-file)
3. [Lỗi thường gặp](#53-lỗi-thường-gặp)
4. [Thử nhanh với jshell](#54-thử-nhanh-với-jshell)
5. [Bài tập](#55-bài-tập)
6. [Tự kiểm tra](#56-tự-kiểm-tra)

---

## 5.1 Cấu trúc code gợi ý

Đặt code của phần này trong package `com.backend.javacore.fileio`, chia thành hai package con. Mọi file thử nghiệm nên nằm trong một thư mục riêng như `sandbox/`, không ghi vào thư mục mã nguồn:

```text
src/main/java/com/backend/javacore/
├── ...
├── datetime/
└── fileio/
    ├── theory/
    │   ├── PathDemo.java
    │   ├── SmallFiles.java
    │   ├── FileOperations.java
    │   ├── LargeTextFiles.java
    │   ├── BinaryFiles.java
    │   └── DirectoryWalk.java
    └── exercises/
        ├── Ex01WordCounter.java
        ├── Ex02LogAnalyzer.java
        ├── Ex03CsvImport.java
        ├── Ex04CsvExport.java
        ├── Ex05FileCopy.java
        ├── Ex06DiskUsage.java
        ├── Ex07Organizer.java
        ├── Ex08SafeStorage.java
        ├── Ex09ResourceLoader.java
        └── Ex10FindBug.java
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `PathDemo.java` | Ghi chú 2 | `resolve`, `normalize`, `relativize`, thư mục làm việc hiện tại |
| `SmallFiles.java` | Ghi chú 2 | `readString`, `writeString`, `APPEND`, đọc sai charset |
| `FileOperations.java` | Ghi chú 2 | Tạo, sao chép, di chuyển, xóa, các exception cụ thể |
| `LargeTextFiles.java` | Ghi chú 3 | `BufferedReader`, `Files.lines`, `BufferedWriter`, so sánh bộ nhớ với `readAllLines` |
| `BinaryFiles.java` | Ghi chú 3 | Sao chép ảnh bằng bộ đệm và `transferTo`, đo thời gian có và không có bộ đệm |
| `DirectoryWalk.java` | Ghi chú 4 | `list`, `walk`, glob, xóa cả cây |

---

## 5.3 Lỗi thường gặp

| Lỗi | Nguyên nhân | Cách sửa |
|---|---|---|
| `unreported exception IOException` | Không xử lý checked exception | `throws IOException` hoặc `try catch` |
| `NoSuchFileException` | Sai đường dẫn, sai thư mục làm việc | In `toAbsolutePath()` để kiểm tra |
| `MalformedInputException: Input length = 1` | Đọc file không phải UTF-8 | Truyền đúng charset |
| Tiếng Việt thành ký tự lạ | `FileReader`, `getBytes()` dùng charset mặc định | Luôn chỉ định `UTF_8` |
| `OutOfMemoryError` | `readAllLines` với file lớn | `Files.lines`, `BufferedReader` |
| `Too many open files` | Quên đóng luồng, `Files.lines`, `Files.list` | try-with-resources |
| File ghi ra rỗng hoặc thiếu cuối | Không `close` hoặc `flush` | try-with-resources |
| `DirectoryNotEmptyException` | Xóa thư mục còn nội dung | Duyệt ngược và xóa từng phần tử |
| `FileSystemException: ... being used by another process` | File còn mở trên Windows | Đóng luồng trước khi xóa, đổi tên |
| `getResourceAsStream` trả `null` | Sai đường dẫn, thiếu `/` đầu | Kiểm tra vị trí trong `target/classes` |

---

## 5.4 Thử nhanh với jshell

Mở `jshell` trong một thư mục thử nghiệm rồi đoán kết quả trước khi chạy:

```text
jshell> import java.nio.file.*
jshell> Path.of("").toAbsolutePath()
jshell> Path.of("a/b/../c/./d.txt").normalize()
jshell> Path.of("/data/app").relativize(Path.of("/data/app/logs/x.log"))
jshell> var p = Path.of("demo.txt")
jshell> Files.writeString(p, "dòng 1\ndòng 2\n")
jshell> Files.readAllLines(p)
jshell> Files.writeString(p, "dòng 3\n", StandardOpenOption.APPEND)
jshell> try (var s = Files.lines(p)) { System.out.println(s.count()); }
jshell> Files.size(p)
jshell> Files.readString(Path.of("khong-co.txt"))
jshell> Files.createDirectories(Path.of("x/y/z"))
jshell> Files.delete(Path.of("x"))
jshell> java.nio.charset.Charset.defaultCharset()
jshell> "é".getBytes(java.nio.charset.StandardCharsets.UTF_8).length
```

---

## 5.5 Bài tập

1. **Đếm từ**: đọc một file văn bản tiếng Việt, đếm số dòng, số từ, số ký tự, mười từ xuất hiện nhiều nhất.

2. **Phân tích log**: file log dạng `2024-03-09 14:05:30 ERROR OrderService - message`. Đếm số dòng theo mức log, liệt kê lỗi theo giờ, chạy được với file 1 GB bằng `Files.lines`.

3. **Nhập CSV**: đọc `customers.csv` thành `List<Customer>`. Dòng lỗi định dạng không làm dừng chương trình mà ghi vào `errors.txt` kèm số dòng và lý do.

4. **Xuất CSV**: xuất danh sách đơn hàng ra CSV có BOM để Excel mở đúng tiếng Việt. Xử lý giá trị chứa dấu phẩy bằng ngoặc kép.

5. **Sao chép file**: sao chép một file lớn bằng bốn cách: đọc từng byte, bộ đệm 8 KB, `transferTo`, `Files.copy`. So sánh thời gian.

6. **Dung lượng thư mục**: in mười file lớn nhất và tổng dung lượng từng thư mục con của một thư mục cho trước.

7. **Sắp xếp file**: chuyển các file trong thư mục `Downloads` thử nghiệm vào thư mục con theo phần mở rộng: `images`, `documents`, `archives`, `others`.

8. **Lưu trữ an toàn**: viết `FileStorage.save(String originalName, InputStream data)` sinh tên bằng UUID, chặn path traversal, giới hạn phần mở rộng và kích thước.

9. **Đọc tài nguyên**: đặt `data/products.json` trong `src/main/resources`, đọc bằng `getResourceAsStream`, đóng gói JAR và chạy thử để chứng minh `Path.of` không hoạt động.

10. **Tìm bug**: đoạn code sau có năm chỗ sai, hãy tìm và sửa:

```java
List<String> lines = Files.readAllLines(Path.of("huge-10gb.log"));

Stream<String> s = Files.lines(Path.of("data.csv"));
long n = s.count();

FileWriter w = new FileWriter("out.txt");
w.write("Xin chào");

Path target = uploadDir.resolve(userFileName);
Files.copy(in, target);

Files.delete(Path.of("old-folder"));
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- `java.io` và `java.nio.file`, `File` và `Path`.
- Luồng byte và luồng ký tự, decorator, bộ đệm.
- Charset, khác biệt Java 17 và Java 18, cách tránh lỗi tiếng Việt.
- try-with-resources, method nào của `Files` phải đóng.
- `Path`: `resolve`, `normalize`, `relativize`, đường dẫn tương đối.
- Đọc ghi file nhỏ, file lớn, file nhị phân.
- Tạo, sao chép, di chuyển, xóa, exception cụ thể.
- `list`, `walk`, glob, xóa cả cây.
- Tài nguyên trong classpath, path traversal, upload file.
