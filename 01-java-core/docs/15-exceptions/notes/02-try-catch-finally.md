# 2. try, catch, finally

## Mục lục

1. [try và catch](#21-try-và-catch)
2. [Nhiều khối catch](#22-nhiều-khối-catch)
3. [Multi-catch](#23-multi-catch)
4. [finally](#24-finally)
5. [finally và return](#25-finally-và-return)
6. [try-with-resources](#26-try-with-resources)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 try và catch

```java
try {
    // code có thể ném exception
} catch (KiểuException e) {
    // xử lý khi exception đó xảy ra
}
```

```java
Scanner sc = new Scanner(System.in);
int age;
try {
    age = Integer.parseInt(sc.nextLine());
    System.out.println("Tuổi: " + age);
} catch (NumberFormatException e) {
    System.out.println("Vui lòng nhập số. Lỗi: " + e.getMessage());
}
System.out.println("Chương trình tiếp tục");
```

Luồng chạy:

- Không có lỗi: chạy hết `try`, bỏ qua `catch`.
- Có lỗi ở một dòng trong `try`: **bỏ qua phần còn lại** của `try`, nhảy vào `catch` phù hợp.
- Sau `catch`, chương trình chạy tiếp bình thường.

`catch (KiểuX e)` bắt cả exception **class con** của `KiểuX`. `catch (Exception e)` bắt gần như mọi thứ, chỉ nên dùng ở tầng ngoài cùng.

---

## 2.2 Nhiều khối catch

```java
try {
    String text = Files.readString(Path.of(path));
    int value = Integer.parseInt(text.strip());
    return 100 / value;
} catch (NoSuchFileException e) {
    System.out.println("Không có file " + path);
} catch (IOException e) {
    System.out.println("Lỗi đọc file: " + e.getMessage());
} catch (NumberFormatException e) {
    System.out.println("Nội dung không phải số");
} catch (ArithmeticException e) {
    System.out.println("Giá trị bằng 0");
}
```

JVM thử các `catch` **từ trên xuống**, chạy khối **đầu tiên** khớp.

Quy tắc: **class con phải đứng trước class cha**. Ngược lại là lỗi biên dịch, vì khối class con không bao giờ được chạy tới:

```java
try { ... }
catch (IOException e) { }
catch (NoSuchFileException e) { }   // lỗi: exception NoSuchFileException has already been caught
```

---

## 2.3 Multi-catch

Từ Java 7, gộp nhiều loại exception **xử lý giống nhau** bằng dấu `|`:

```java
try {
    ...
} catch (NumberFormatException | ArithmeticException e) {
    System.out.println("Dữ liệu không hợp lệ: " + e.getMessage());
}
```

Quy tắc:

- Các kiểu trong multi-catch **không được** có quan hệ cha con: `IOException | FileNotFoundException` là lỗi.
- Biến `e` ngầm là `final`, không gán lại được.

---

## 2.4 finally

Khối `finally` **luôn chạy** dù `try` thành công, ném exception, hay có `return`:

```java
Connection conn = null;
try {
    conn = dataSource.getConnection();
    // làm việc với database
} catch (SQLException e) {
    System.out.println("Lỗi database");
} finally {
    if (conn != null) {
        try { conn.close(); } catch (SQLException ignored) { }
    }
}
```

Dùng `finally` để **dọn dẹp tài nguyên**: đóng file, đóng kết nối, mở khóa.

Các dạng hợp lệ:

| Dạng | Hợp lệ |
|---|---|
| `try-catch` | Có |
| `try-finally` | Có, exception vẫn bay ra ngoài nhưng dọn dẹp được |
| `try-catch-finally` | Có |
| `try` đứng một mình | Không, trừ try-with-resources |

`finally` **không chạy** chỉ khi JVM dừng hẳn, như gọi `System.exit()` hoặc tiến trình bị kill.

---

## 2.5 finally và return

```java
static int f() {
    try { return 1; }
    finally { System.out.println("finally"); }
}
f();    // in "finally", trả về 1
```

`finally` chạy **trước khi** method thực sự trả về.

```java
static int h() {
    int x = 1;
    try { return x; }
    finally { x = 99; }
}
h();    // 1, không phải 99
```

Giá trị trả về đã được tính và lưu lại trước khi `finally` chạy. Đổi biến `x` trong `finally` không ảnh hưởng.

```java
static int g() {
    try { throw new RuntimeException("lỗi"); }
    finally { return 2; }
}
g();    // 2, exception bị NUỐT mất
```

`return` trong `finally` **ghi đè** cả `return` lẫn exception từ `try`. Lỗi biến mất không dấu vết. **Không bao giờ** `return` hay `throw` trong `finally`.

---

## 2.6 try-with-resources

Từ Java 7, tài nguyên cài đặt `AutoCloseable` được **tự động đóng**:

```java
try (BufferedReader reader = Files.newBufferedReader(Path.of("data.txt"))) {
    String line;
    while ((line = reader.readLine()) != null) {
        System.out.println(line);
    }
} catch (IOException e) {
    System.out.println("Lỗi: " + e.getMessage());
}
// reader đã được đóng, kể cả khi có exception
```

Nhiều tài nguyên, cách nhau bằng dấu chấm phẩy, được đóng theo **thứ tự ngược** với lúc mở:

```java
try (Connection conn = ds.getConnection();
     PreparedStatement ps = conn.prepareStatement(sql);
     ResultSet rs = ps.executeQuery()) {
    ...
}
// đóng rs, rồi ps, rồi conn
```

### Suppressed exception

Nếu thân `try` ném exception, rồi `close()` cũng ném exception, exception của thân được giữ làm lỗi chính, còn exception của `close()` được **nén** vào trong:

```java
try (R a = new R("A"); R b = new R("B")) {
    throw new RuntimeException("body");
} catch (Exception e) {
    e.getMessage();                 // "body"
    e.getSuppressed().length;       // 2, lỗi khi đóng B và A
}
```

Với `finally` tự viết, exception từ `close()` sẽ **đè mất** exception gốc. Đây là lý do try-with-resources an toàn hơn.

Từ Java 9, dùng được biến effectively final đã khai báo trước:

```java
BufferedReader reader = ...;
try (reader) { ... }
```

Quy tắc: **luôn dùng try-with-resources** cho mọi thứ cần đóng.

---

## 2.7 Câu hỏi ôn tập

1. Khi một dòng trong `try` ném exception, các dòng sau nó có chạy không?
2. Thứ tự các khối `catch` có quan trọng không? Quy tắc là gì?
3. Multi-catch là gì? Có ràng buộc gì về kiểu?
4. `finally` chạy khi nào? Khi nào không chạy?
5. `try { return x; } finally { x = 99; }` trả về gì?
6. Vì sao không được `return` trong `finally`?
7. try-with-resources đóng tài nguyên theo thứ tự nào?
8. Suppressed exception là gì? Vì sao try-with-resources tốt hơn `finally` tự viết?
