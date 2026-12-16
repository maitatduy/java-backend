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

Đặt code của phần này trong package `com.backend.javacore.encapsulation`. Để thử access modifier giữa các package, phần `theory` có thêm hai package con `bank` và `client`:

```text
src/main/java/com/backend/javacore/
├── ...
├── classes/
└── encapsulation/
    ├── theory/
    │   ├── bank/
    │   │   ├── Account.java
    │   │   └── AuditLog.java
    │   ├── client/
    │   │   └── AccessDemo.java
    │   ├── Student.java
    │   ├── GetterSetterDemo.java
    │   ├── Money.java
    │   └── ImmutableDemo.java
    └── exercises/
        ├── Ex01Person.java
        ├── Ex02BankAccount.java
        ├── Ex03Temperature.java
        ├── Ex04Product.java
        ├── Ex05Classroom.java
        ├── Ex06ImmutablePoint.java
        ├── Ex07Period.java
        ├── Ex08Password.java
        ├── Ex09MoneyRecord.java
        └── Ex10FindBug.java
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `bank/Account.java`, `bank/AuditLog.java` | Ghi chú 1 | Field `private`, method mặc định, `protected` và `public`. `AuditLog` không `public`, chỉ dùng trong package `bank` |
| `client/AccessDemo.java` | Ghi chú 1, 2 | Import `Account`, thử truy cập từng thành viên, ghi chú lại dòng nào lỗi biên dịch và vì sao |
| `Student.java`, `GetterSetterDemo.java` | Ghi chú 3 | Setter kiểm tra dữ liệu, getter `isActive`, getter trả list chỉ đọc, constructor dùng setter |
| `Money.java`, `ImmutableDemo.java` | Ghi chú 4 | Class `final`, field `final`, method `add` trả object mới, sao chép phòng vệ với list |

---

## 5.3 Lỗi thường gặp

| Lỗi | Nguyên nhân | Cách sửa |
|---|---|---|
| `x has private access in Y` | Truy cập field `private` từ class khác | Dùng getter hoặc method nghiệp vụ |
| `Y is not public in pkg; cannot be accessed from outside package` | Class mặc định dùng ở package khác | Thêm `public` nếu thật sự cần |
| `cannot find symbol` với class ở package khác | Quên `import` | Thêm `import` hoặc dùng tên đầy đủ |
| `a type with the same simple name is already defined` | Import hai class trùng tên | Import một, viết tên đầy đủ cho cái còn lại |
| File biên dịch được nhưng IDE báo package sai | Dòng `package` không khớp thư mục | Sửa dòng `package` hoặc di chuyển file |
| Setter không gán được | Thiếu `this.` | `this.age = age;` |
| `variable might not have been initialized` | Field `final` chưa gán trong constructor | Gán trong mọi constructor |
| `cannot assign a value to final variable` | Gán lại field `final` | Bỏ setter, tạo object mới |
| Object bất biến bị sửa từ bên ngoài | Giữ chung tham chiếu list hoặc mảng | Sao chép phòng vệ khi nhận và trả |
| Jackson bỏ qua field | Getter đặt sai tên | Theo quy ước `getX`, `isX` |

---

## 5.4 Thử nhanh với jshell

Mở `jshell` rồi đoán kết quả trước khi chạy:

```text
jshell> class A { private int x = 1; int peek(A o) { return o.x; } }
jshell> new A().peek(new A())
jshell> new A().x
jshell> final java.util.List<String> l = new java.util.ArrayList<>()
jshell> l.add("ok")
jshell> var ro = java.util.List.copyOf(l)
jshell> ro.add("x")
jshell> var d = java.time.LocalDate.of(2024, 1, 31)
jshell> d.plusMonths(1)
jshell> d
jshell> record M(long amount) { M { if (amount < 0) throw new IllegalArgumentException(); } }
jshell> new M(-1)
```

`peek` đọc được `o.x` của object khác vì cùng class, còn `new A().x` từ bên ngoài báo `x has private access in A`. `d.plusMonths(1)` cho `2024-02-29` nhưng `d` vẫn là `2024-01-31`, vì `LocalDate` bất biến.

---

## 5.5 Bài tập

1. **Person**: field `private` gồm tên, email, năm sinh. Setter chuẩn hóa tên, kiểm tra email có `@`, năm sinh không ở tương lai. Getter `getAge` tính từ năm sinh.

2. **Tài khoản ngân hàng**: không có `setBalance`. Chỉ có `deposit`, `withdraw`, `getBalance`. Thêm danh sách giao dịch `private`, getter trả về danh sách chỉ đọc. Thử gọi `getTransactions().add(...)` và quan sát exception.

3. **Nhiệt độ**: class `Temperature` lưu độ C bên trong. Có `getCelsius`, `getFahrenheit`, `setCelsius`, `setFahrenheit`. Sau đó đổi cách lưu sang độ F mà `main` không phải sửa gì.

4. **Sản phẩm**: `Product` có `id` chỉ đọc, `price` phải dương, `stock` chỉ đổi qua `importStock` và `sell`. `sell` ném `IllegalStateException` khi không đủ hàng.

5. **Lớp học**: `Classroom` có danh sách `Student`. Viết `addStudent`, `removeStudent`, `getStudents` trả list chỉ đọc, `averageGpa`. Đảm bảo không ai thêm sinh viên trùng mã.

6. **Điểm bất biến**: `ImmutablePoint` với `x`, `y`, method `move(dx, dy)` trả về điểm mới. Chứng minh điểm cũ không đổi.

7. **Khoảng thời gian**: class bất biến `DateRange` nhận hai `LocalDate`, từ chối ngày kết thúc trước ngày bắt đầu, method `contains(LocalDate)`, `days()`, `overlaps(DateRange)`.

8. **Mật khẩu**: class `User` lưu mật khẩu dạng băm. Không có getter cho mật khẩu. Method `changePassword(String oldPw, String newPw)` và `checkPassword(String pw)`. Dùng `String.valueOf(pw.hashCode())` làm băm giả cho bài tập, ghi chú rằng thực tế phải dùng BCrypt.

9. **Record tiền**: viết lại `Money` bằng `record` với compact constructor kiểm tra dữ liệu, method `add`, `multiply`. So sánh số dòng với bản class.

10. **Tìm bug**: class sau được khai báo là bất biến nhưng có bốn lỗ hổng, hãy tìm và sửa:

```java
public class Order {
    private final List<String> items;
    private final Date createdAt;
    public double total;

    public Order(List<String> items, Date createdAt) {
        this.items = items;
        this.createdAt = createdAt;
    }
    public List<String> getItems() { return items; }
    public Date getCreatedAt() { return createdAt; }
}
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Bốn mức truy cập và bảng phạm vi của chúng.
- Modifier nào dùng được cho class cấp cao nhất.
- Khai báo package, quy tắc đặt tên, cấu trúc thư mục, `import` và static import.
- Đóng gói là gì, vì sao field nên `private`.
- Viết getter và setter đúng quy ước JavaBeans, kiểm tra dữ liệu trong setter.
- Vì sao không sinh setter cho mọi field, tell don't ask.
- Năm quy tắc viết class bất biến và sao chép phòng vệ.
- `final` ngăn gán lại biến nhưng không ngăn sửa object.
