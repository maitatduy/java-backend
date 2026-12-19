# 3. Timeout và thư mục tạm

## Mục lục

1. [@Timeout](#31-timeout)
2. [@Timeout và assertTimeout](#32-timeout-và-asserttimeout)
3. [@TempDir](#33-tempdir)
4. [Thư mục tạm bị xóa sau test](#34-thư-mục-tạm-bị-xóa-sau-test)
5. [Câu hỏi ôn tập](#35-câu-hỏi-ôn-tập)

---

## 3.1 @Timeout

Giới hạn thời gian cho **cả phương thức test**:

```java
@Test @Timeout(value = 200, unit = TimeUnit.MILLISECONDS)
void tooSlow() throws Exception {
    Thread.sleep(500);
}
```

Kết quả thật:

```text
|   +-- tooSlow() [X] tooSlow() timed out after 200 milliseconds
=> java.util.concurrent.TimeoutException: tooSlow() timed out after 200 milliseconds
   Suppressed: java.lang.InterruptedException: sleep interrupted
```

- Đơn vị mặc định là **giây**: `@Timeout(5)` là 5 giây.
- Đặt trên lớp thì áp dụng cho mọi test trong lớp.
- JUnit **ngắt** luồng test khi hết giờ, nên `Thread.sleep` ném `InterruptedException`.

---

## 3.2 @Timeout và assertTimeout

| | `@Timeout` | `assertTimeout` ở phần 01 |
|---|---|---|
| Phạm vi | Cả phương thức, gồm cả vòng đời | Một đoạn code trong lambda |
| Khai báo | Annotation | Gọi phương thức |
| Dùng khi | Bảo vệ test khỏi bị treo | Kiểm tra hiệu năng một thao tác |

Đặt timeout quá sát dễ làm test **hỏng ngẫu nhiên** trên máy CI chậm hơn. Timeout là lưới an toàn chống treo, không phải bài đo hiệu năng.

---

## 3.3 @TempDir

Test cần ghi file thì dùng thư mục tạm do JUnit tạo:

```java
@Test void tempDir(@TempDir Path dir) throws Exception {
    Path f = dir.resolve("data.txt");
    Files.writeString(f, "xin chao");
    System.out.println("tempdir=" + dir.getFileName().toString().startsWith("junit") + " exists=" + Files.exists(f));
    assertEquals("xin chao", Files.readString(f));
}
```

Kết quả thật:

```text
tempdir=true exists=true
|   +-- tempDir(Path) [OK]
```

- Tên thư mục bắt đầu bằng `junit`, nằm trong thư mục tạm của hệ điều hành.
- Khai báo ở tham số, hoặc ở trường `@TempDir Path dir`.
- Kiểu có thể là `Path` hoặc `File`.

---

## 3.4 Thư mục tạm bị xóa sau test

```java
static Path saved;
@Test @Order(1) void write(@TempDir Path dir) throws Exception {
    saved = dir;
    Files.writeString(dir.resolve("a.txt"), "x");
    System.out.println("exists during=" + Files.exists(dir));
}
@Test @Order(2) void after() {
    System.out.println("exists after=" + Files.exists(saved));
}
```

Kết quả thật:

```text
exists during=true
exists after=false
```

JUnit xóa thư mục và mọi file bên trong sau test. Test không để lại rác, không ảnh hưởng nhau, không ghi vào thư mục dự án.

---

## 3.5 Câu hỏi ôn tập

1. Đơn vị mặc định của `@Timeout` là gì?
2. JUnit làm gì với luồng test khi hết giờ?
3. `@Timeout` khác `assertTimeout` thế nào?
4. Vì sao không nên đặt timeout quá sát?
5. `@TempDir` tạo thư mục ở đâu? Khai báo ở những chỗ nào?
6. Thư mục tạm còn tồn tại sau test không? Lợi ích là gì?
