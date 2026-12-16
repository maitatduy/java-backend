# 4. Thư mục và thực hành tốt

## Mục lục

1. [Liệt kê thư mục](#41-liệt-kê-thư-mục)
2. [Duyệt cây thư mục](#42-duyệt-cây-thư-mục)
3. [Glob và tìm file](#43-glob-và-tìm-file)
4. [Xóa và sao chép cả cây](#44-xóa-và-sao-chép-cả-cây)
5. [Tài nguyên trong classpath](#45-tài-nguyên-trong-classpath)
6. [Bảo mật: path traversal](#46-bảo-mật-path-traversal)
7. [File trong ứng dụng Spring](#47-file-trong-ứng-dụng-spring)
8. [Câu hỏi ôn tập](#48-câu-hỏi-ôn-tập)

---

## 4.1 Liệt kê thư mục

`Files.list` liệt kê **một cấp**, không đi vào thư mục con:

```java
try (Stream<Path> entries = Files.list(dir)) {
    List<String> names = entries
            .filter(Files::isRegularFile)
            .map(p -> p.getFileName().toString())
            .sorted()
            .toList();
}
```

Thứ tự trả về **không xác định**, phụ thuộc hệ điều hành. Cần thứ tự thì sắp xếp.

Giống `Files.lines`, stream này giữ thư mục mở, phải đóng.

---

## 4.2 Duyệt cây thư mục

`Files.walk` đi **mọi cấp**, bao gồm cả thư mục gốc:

```java
try (Stream<Path> all = Files.walk(root)) {
    long totalSize = all.filter(Files::isRegularFile)
                        .mapToLong(p -> {
                            try { return Files.size(p); }
                            catch (IOException e) { throw new UncheckedIOException(e); }
                        })
                        .sum();
}

Files.walk(root, 2);        // tối đa hai cấp
```

Thứ tự duyệt theo chiều sâu: thư mục cha xuất hiện **trước** các phần tử bên trong.

Gặp thư mục không có quyền đọc, `walk` ném exception và dừng. Cần kiểm soát chi tiết từng bước hoặc bỏ qua lỗi thì dùng `Files.walkFileTree` với `FileVisitor`.

---

## 4.3 Glob và tìm file

**Glob** là mẫu tên file đơn giản:

| Mẫu | Khớp |
|---|---|
| `*.txt` | File `.txt` trong thư mục hiện tại |
| `**/*.java` | File `.java` ở mọi cấp |
| `*.{jpg,png}` | `.jpg` hoặc `.png` |
| `report-202?.csv` | `?` là đúng một ký tự |

```java
try (DirectoryStream<Path> ds = Files.newDirectoryStream(dir, "*.{jpg,png}")) {
    for (Path p : ds) {
        System.out.println(p);
    }
}

PathMatcher m = FileSystems.getDefault().getPathMatcher("glob:**/*.log");
try (Stream<Path> logs = Files.find(root, 10, (p, attrs) -> m.matches(p) && attrs.size() > 1_000_000)) {
    logs.forEach(System.out::println);       // file log lớn hơn 1 MB
}
```

`Files.find` nhận thêm thuộc tính file trong điều kiện, tránh gọi `Files.size` riêng.

---

## 4.4 Xóa và sao chép cả cây

`Files.delete` không xóa được thư mục còn nội dung. Xóa cả cây phải xóa **từ trong ra ngoài**:

```java
try (Stream<Path> walk = Files.walk(root)) {
    walk.sorted(Comparator.reverseOrder())      // con đứng trước cha
        .forEach(p -> {
            try { Files.delete(p); }
            catch (IOException e) { throw new UncheckedIOException(e); }
        });
}
```

Sao chép cả cây:

```java
try (Stream<Path> walk = Files.walk(src)) {
    walk.forEach(s -> {
        Path d = dst.resolve(src.relativize(s));
        try {
            if (Files.isDirectory(s)) Files.createDirectories(d);
            else Files.copy(s, d, StandardCopyOption.REPLACE_EXISTING);
        } catch (IOException e) {
            throw new UncheckedIOException(e);
        }
    });
}
```

Thao tác xóa cả cây rất nguy hiểm: kiểm tra kỹ `root` không phải thư mục quan trọng trước khi chạy.

---

## 4.5 Tài nguyên trong classpath

File đi kèm ứng dụng như dữ liệu mẫu, template email nằm trong `src/main/resources`. Sau khi đóng gói, chúng nằm **bên trong file JAR**, không phải file trên đĩa. `Path.of("src/main/resources/...")` chỉ chạy được trong IDE.

Đọc đúng cách qua classloader:

```java
try (InputStream in = MyApp.class.getResourceAsStream("/templates/welcome.html")) {
    if (in == null) throw new IllegalStateException("Thiếu template");
    String html = new String(in.readAllBytes(), StandardCharsets.UTF_8);
}
```

| Đường dẫn | Tính từ |
|---|---|
| `getResourceAsStream("/a/b.txt")` | Gốc classpath |
| `getResourceAsStream("b.txt")` | Package của class gọi |

Không tìm thấy thì trả **`null`**, không ném exception. Spring cung cấp `ClassPathResource` và `@Value("classpath:...") Resource` tiện hơn.

---

## 4.6 Bảo mật: path traversal

Người dùng gửi tên file, server ghép vào thư mục lưu trữ:

```java
Path file = uploadDir.resolve(request.getFileName());
```

Tên file `../../etc/passwd` hoặc `..\..\windows\win.ini` làm đường dẫn **thoát ra ngoài** thư mục cho phép. Đây là lỗ hổng **path traversal**.

Cách phòng:

```java
Path base = uploadDir.toAbsolutePath().normalize();
Path target = base.resolve(fileName).normalize();
if (!target.startsWith(base)) {
    throw new SecurityException("Đường dẫn không hợp lệ");
}
```

Tốt hơn: **không dùng tên do người dùng gửi**. Sinh tên mới bằng UUID, lưu tên gốc trong database:

```java
String ext = extractAllowedExtension(original);          // kiểm tra phần mở rộng hợp lệ
Path target = base.resolve(UUID.randomUUID() + ext);
```

Các nguyên tắc khác khi nhận file:

- Giới hạn kích thước file.
- Kiểm tra loại file theo nội dung, không chỉ theo phần mở rộng.
- Lưu ngoài thư mục web công khai, phục vụ qua controller có kiểm tra quyền.

---

## 4.7 File trong ứng dụng Spring

Upload file:

```java
@PostMapping("/avatars")
public String upload(@RequestParam MultipartFile file) throws IOException {
    if (file.isEmpty()) throw new BadRequestException("File rỗng");
    Path target = storageDir.resolve(UUID.randomUUID() + ".png");
    try (InputStream in = file.getInputStream()) {
        Files.copy(in, target, StandardCopyOption.REPLACE_EXISTING);
    }
    return target.getFileName().toString();
}
```

```properties
spring.servlet.multipart.max-file-size=5MB
spring.servlet.multipart.max-request-size=10MB
```

Tải file về:

```java
@GetMapping("/reports/{name}")
public ResponseEntity<Resource> download(@PathVariable String name) {
    Path file = safeResolve(reportDir, name);
    return ResponseEntity.ok()
            .header(HttpHeaders.CONTENT_DISPOSITION, "attachment; filename=\"" + name + "\"")
            .body(new FileSystemResource(file));
}
```

Ứng dụng chạy nhiều instance hoặc trong container thì đĩa local **không bền vững** và không dùng chung được. Thực tế lưu file lên dịch vụ lưu trữ đối tượng như Amazon S3, MinIO, chỉ giữ đường dẫn trong database.

---

## 4.8 Câu hỏi ôn tập

1. `Files.list` và `Files.walk` khác nhau thế nào?
2. Glob `**/*.java` và `*.{jpg,png}` khớp những file nào?
3. Xóa một thư mục và toàn bộ nội dung thế nào? Vì sao phải sắp xếp ngược?
4. Vì sao `Path.of("src/main/resources/data.json")` không chạy khi đóng gói JAR? Đọc đúng thế nào?
5. Path traversal là gì? Nêu hai cách phòng.
6. Lưu file upload trong Spring thế nào?
7. Vì sao ứng dụng nhiều instance không nên lưu file trên đĩa local?
