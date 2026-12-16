# 1. Cơ bản về exception

## Mục lục

1. [Exception là gì](#11-exception-là-gì)
2. [Cây Throwable](#12-cây-throwable)
3. [Checked và unchecked](#13-checked-và-unchecked)
4. [Đọc stack trace](#14-đọc-stack-trace)
5. [Exception hay gặp](#15-exception-hay-gặp)
6. [Exception lan truyền thế nào](#16-exception-lan-truyền-thế-nào)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Exception là gì

**Exception**, ngoại lệ, là một **sự kiện bất thường** xảy ra khi chương trình chạy, làm gián đoạn luồng bình thường.

```java
int[] arr = new int[3];
arr[5] = 10;                    // ArrayIndexOutOfBoundsException
System.out.println("Xong");     // không bao giờ chạy tới
```

Khi lỗi xảy ra, Java **tạo một object exception** chứa thông tin lỗi rồi **ném** nó ra. Nếu không ai **bắt**, chương trình dừng và in stack trace.

Trước khi có exception, các ngôn ngữ như C báo lỗi bằng mã trả về như `-1`. Cách đó dễ bị quên kiểm tra và trộn lẫn lỗi với dữ liệu. Exception tách **luồng xử lý lỗi** khỏi **luồng chính**.

---

## 1.2 Cây Throwable

Mọi exception đều là object của class kế thừa từ `Throwable`:

```text
                    Throwable
                   /         \
               Error          Exception
              /     \         /         \
  OutOfMemoryError  ...   IOException   RuntimeException
  StackOverflowError      SQLException     /     |      \
                               NullPointerException  |  IllegalArgumentException
                                       ArithmeticException      |
                                                       NumberFormatException
```

| Nhánh | Ý nghĩa | Có nên bắt không |
|---|---|---|
| `Error` | Lỗi nghiêm trọng của JVM hoặc môi trường | **Không**, chương trình thường không cứu được |
| `Exception` không phải `RuntimeException` | Lỗi có thể lường trước từ bên ngoài như file, mạng, database | Có, xử lý hoặc báo lên |
| `RuntimeException` | Thường là **lỗi lập trình** như null, chỉ số sai, tham số sai | Sửa code thay vì bắt |

Mỗi exception có:

| Method | Trả về |
|---|---|
| `getMessage()` | Thông điệp lỗi |
| `getCause()` | Exception gốc gây ra nó, nếu có |
| `printStackTrace()` | In stack trace ra `System.err` |
| `getStackTrace()` | Mảng các khung gọi method |
| `getSuppressed()` | Exception bị nén, xem ghi chú 2 |

---

## 1.3 Checked và unchecked

| | Checked exception | Unchecked exception |
|---|---|---|
| Là | `Exception` trừ nhánh `RuntimeException` | `RuntimeException`, `Error` và class con |
| Trình biên dịch | **Bắt buộc** xử lý: `catch` hoặc khai báo `throws` | Không bắt buộc |
| Nguyên nhân thường gặp | Môi trường bên ngoài | Lỗi lập trình |
| Ví dụ | `IOException`, `SQLException`, `InterruptedException` | `NullPointerException`, `IllegalArgumentException` |

```java
void readConfig() {
    Files.readString(Path.of("app.conf"));
    // lỗi biên dịch: unreported exception IOException; must be caught or declared to be thrown
}
```

Hai cách sửa:

```java
void readConfig() throws IOException {          // cách 1: báo cho bên gọi lo
    Files.readString(Path.of("app.conf"));
}

void readConfig() {                             // cách 2: tự xử lý
    try {
        Files.readString(Path.of("app.conf"));
    } catch (IOException e) {
        System.out.println("Không đọc được cấu hình: " + e.getMessage());
    }
}
```

Bắt một checked exception mà khối `try` không thể ném cũng là lỗi biên dịch:

```text
exception IOException is never thrown in body of corresponding try statement
```

Checked exception gây tranh cãi: chúng buộc phải viết nhiều code xử lý. Các thư viện hiện đại như Spring hầu như chỉ dùng unchecked exception.

---

## 1.4 Đọc stack trace

```java
public class App {
    public static void main(String[] args) {
        new OrderService().place(null);
    }
}
class OrderService {
    void place(String userId) {
        validate(userId);
    }
    void validate(String userId) {
        if (userId.isBlank()) { }
    }
}
```

```text
Exception in thread "main" java.lang.NullPointerException: Cannot invoke "String.isBlank()" because "userId" is null
    at OrderService.validate(App.java:11)
    at OrderService.place(App.java:8)
    at App.main(App.java:3)
```

Cách đọc:

1. **Dòng đầu**: loại exception và thông điệp. Từ Java 14, NPE nói rõ biến nào là `null`. Tên biến chỉ hiện khi biên dịch có thông tin debug, như Maven và IDE mặc định làm. Chạy `javac` không có `-g` thì sẽ thấy `"<parameter1>"` thay cho `"userId"`.
2. **Dòng `at` đầu tiên**: nơi lỗi thực sự xảy ra, `App.java` dòng 11.
3. **Các dòng tiếp theo**: chuỗi lời gọi dẫn tới đó, đọc từ trên xuống là đi ngược về `main`.
4. Nếu có **`Caused by:`**, kéo xuống đọc phần đó: đó thường là nguyên nhân gốc.

Trong ứng dụng thật, stack trace rất dài vì có nhiều tầng thư viện. Hãy tìm dòng `at` đầu tiên thuộc **package của bạn**.

---

## 1.5 Exception hay gặp

| Exception | Khi nào |
|---|---|
| `NullPointerException` | Gọi method hoặc truy cập field trên `null` |
| `ArrayIndexOutOfBoundsException` | Chỉ số mảng ngoài phạm vi |
| `IndexOutOfBoundsException` | Chỉ số list ngoài phạm vi |
| `StringIndexOutOfBoundsException` | `charAt`, `substring` sai chỉ số |
| `ArithmeticException` | Chia số nguyên cho `0` |
| `NumberFormatException` | `Integer.parseInt("abc")` |
| `ClassCastException` | Ép kiểu sai |
| `IllegalArgumentException` | Tham số không hợp lệ, do code tự ném |
| `IllegalStateException` | Object ở trạng thái không cho phép thao tác |
| `UnsupportedOperationException` | Sửa list bất biến như `List.of` |
| `ConcurrentModificationException` | Sửa collection khi đang duyệt bằng for-each |
| `IOException`, `FileNotFoundException` | Lỗi đọc ghi file, checked |
| `StackOverflowError` | Đệ quy không có điểm dừng |
| `OutOfMemoryError` | Hết bộ nhớ heap |

---

## 1.6 Exception lan truyền thế nào

Khi exception được ném, JVM tìm khối `catch` phù hợp theo **chiều ngược** của chuỗi lời gọi:

```text
main()  gọi  place()  gọi  validate()  <- exception ném ở đây
                                         validate có catch không?  Không
                           place có catch không?  Không
main có catch không?  Không
-> chương trình dừng, in stack trace
```

```java
void a() { b(); System.out.println("a xong"); }
void b() { c(); System.out.println("b xong"); }
void c() { throw new IllegalStateException("lỗi ở c"); }

try {
    a();
} catch (IllegalStateException e) {
    System.out.println("Bắt được: " + e.getMessage());
}
```

```text
Bắt được: lỗi ở c
```

"a xong" và "b xong" không được in, vì phần còn lại của `a` và `b` bị bỏ qua khi exception đi qua.

---

## 1.7 Câu hỏi ôn tập

1. Exception là gì? Ưu điểm so với mã lỗi trả về?
2. Vẽ cây `Throwable` với ba nhánh chính.
3. Có nên bắt `Error` không? Vì sao?
4. Phân biệt checked và unchecked exception. Cho hai ví dụ mỗi loại.
5. Gọi method ném checked exception mà không xử lý thì sao? Có mấy cách sửa?
6. Đọc stack trace thế nào? `Caused by` nghĩa là gì?
7. Kể năm exception hay gặp và nguyên nhân.
8. Exception lan truyền qua các method thế nào?
