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

Đặt code của phần này trong package `com.backend.javacore.exceptions`, chia thành hai package con:

```text
src/main/java/com/backend/javacore/
├── ...
├── staticfinal/
└── exceptions/
    ├── theory/
    │   ├── ExceptionBasics.java
    │   ├── TryCatchFinally.java
    │   ├── TryWithResources.java
    │   ├── CustomExceptions.java
    │   └── ExceptionChaining.java
    └── exercises/
        ├── Ex01SafeInput.java
        ├── Ex02Calculator.java
        ├── Ex03FinallyQuiz.java
        ├── Ex04BankAccount.java
        ├── Ex05ResourceOrder.java
        ├── Ex06FileSum.java
        ├── Ex07ExceptionHierarchy.java
        ├── Ex08Retry.java
        ├── Ex09Validator.java
        └── Ex10FindBug.java
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `ExceptionBasics.java` | Ghi chú 1 | Gây năm exception hay gặp, in tên class và thông điệp, ví dụ lan truyền qua ba method |
| `TryCatchFinally.java` | Ghi chú 2 | Nhiều `catch`, multi-catch, `finally` luôn chạy, ba bẫy `return` với `finally` |
| `TryWithResources.java` | Ghi chú 2 | Class tự viết cài đặt `AutoCloseable`, thứ tự đóng, suppressed exception |
| `CustomExceptions.java` | Ghi chú 3 | `InsufficientBalanceException` có field, ném và bắt riêng |
| `ExceptionChaining.java` | Ghi chú 3 | Bọc exception với `cause`, in stack trace có `Caused by` |

---

## 5.3 Lỗi thường gặp

| Lỗi | Nguyên nhân | Cách sửa |
|---|---|---|
| `unreported exception X; must be caught or declared to be thrown` | Không xử lý checked exception | `try-catch` hoặc `throws` |
| `exception X has already been caught` | `catch` class cha đứng trước class con | Đảo thứ tự |
| `exception X is never thrown in body of corresponding try statement` | Bắt checked exception không thể xảy ra | Bỏ `catch` đó |
| `Alternatives in a multi-catch statement cannot be related by subclassing` | Multi-catch có kiểu cha con | Chỉ giữ kiểu cha |
| `unreachable statement` | Có code ngay sau `throw` | Xóa code đó |
| `overridden method does not throw X` | Method ghi đè ném checked exception rộng hơn | Ném kiểu hẹp hơn hoặc unchecked |
| Lỗi biến mất không dấu vết | `catch` rỗng hoặc `return` trong `finally` | Ghi log, ném lại |
| Mất nguyên nhân gốc | Ném exception mới không truyền `cause` | Truyền `e` vào constructor |
| Log không có stack trace | Ghi `e.getMessage()` thay vì `e` | `log.error("...", e)` |
| Tài nguyên không được đóng | Quên `close` khi có exception | try-with-resources |

---

## 5.4 Thử nhanh với jshell

Mở `jshell` rồi đoán kết quả trước khi chạy:

```text
jshell> Integer.parseInt("12a")
jshell> 10 / 0
jshell> 10.0 / 0
jshell> "abc".charAt(5)
jshell> java.util.List.of(1, 2).add(3)
jshell> int f() { try { return 1; } finally { System.out.println("finally"); } }
jshell> f()
jshell> int g() { try { throw new RuntimeException("x"); } finally { return 2; } }
jshell> g()
jshell> class R implements AutoCloseable { String n; R(String n) { this.n = n; } public void close() { System.out.println("đóng " + n); } }
jshell> try (R a = new R("A"); R b = new R("B")) { System.out.println("thân"); }
jshell> new RuntimeException("ngoài", new java.io.IOException("gốc")).getCause()
```

`10.0 / 0` không ném exception mà cho `Infinity`, vì chỉ phép chia **số nguyên** cho `0` mới ném `ArithmeticException`.

---

## 5.5 Bài tập

1. **Nhập an toàn**: method `readInt(Scanner sc, String prompt)` hỏi lại cho tới khi người dùng nhập đúng số nguyên.

2. **Máy tính**: đọc biểu thức dạng `a op b`, xử lý riêng từng lỗi: thiếu phần, không phải số, toán tử lạ, chia cho `0`.

3. **Đố finally**: viết năm method kết hợp `try`, `catch`, `finally` với `return` và `throw`. Dự đoán kết quả từng method trước khi chạy.

4. **Tài khoản ngân hàng**: `withdraw` ném `IllegalArgumentException` với số tiền âm và `InsufficientBalanceException` tự định nghĩa khi không đủ tiền. Chương trình chính bắt riêng từng loại.

5. **Thứ tự đóng tài nguyên**: viết class `Resource` cài đặt `AutoCloseable`, in khi mở và đóng. Mở ba tài nguyên trong một try-with-resources, ném exception ở thân và ở `close`, in các suppressed exception.

6. **Tổng số trong file**: đọc file mỗi dòng một số, bỏ qua dòng không hợp lệ nhưng ghi lại số dòng lỗi. Xử lý trường hợp file không tồn tại.

7. **Cây exception nghiệp vụ**: tạo `BusinessException` có `errorCode`, các class con `NotFoundException`, `ConflictException`, `ValidationException`. Viết method chuyển exception thành mã HTTP.

8. **Thử lại**: method `retry(int times, Supplier<T> action)` thử lại khi gặp exception, ném exception cuối cùng nếu hết số lần, giữ các lần lỗi trước làm suppressed.

9. **Validator**: method `validateUser` kiểm tra tên, email, tuổi. Thu thập **tất cả** lỗi vào một list rồi ném một `ValidationException` chứa list đó, thay vì dừng ở lỗi đầu tiên.

10. **Tìm bug**: đoạn code sau có năm chỗ sai hoặc cách làm không tốt, hãy tìm và sửa:

```java
public int readAge(String path) {
    BufferedReader r = null;
    try {
        r = new BufferedReader(new FileReader(path));
        return Integer.parseInt(r.readLine());
    } catch (Exception e) {
    } catch (IOException e) {
        throw new RuntimeException("Lỗi đọc file");
    } finally {
        r.close();
        return -1;
    }
}
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Cây `Throwable`, `Error` khác `Exception` thế nào.
- Checked và unchecked exception, quy tắc bắt buộc xử lý.
- Đọc stack trace, tìm `Caused by`.
- `try`, nhiều `catch`, multi-catch, `finally`.
- Các bẫy `return` với `finally`.
- try-with-resources, thứ tự đóng, suppressed exception.
- `throw`, `throws`, exception tự định nghĩa, nối `cause`.
- Không nuốt lỗi, bắt cụ thể, fail fast, ghi log đúng.
- Xử lý exception tập trung trong Spring.
