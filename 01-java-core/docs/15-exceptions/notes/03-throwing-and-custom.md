# 3. throw, throws và exception tự định nghĩa

## Mục lục

1. [throw](#31-throw)
2. [throws](#32-throws)
3. [Tạo exception riêng](#33-tạo-exception-riêng)
4. [Nối nguyên nhân](#34-nối-nguyên-nhân)
5. [Bắt rồi ném lại](#35-bắt-rồi-ném-lại)
6. [Override và exception](#36-override-và-exception)
7. [Câu hỏi ôn tập](#37-câu-hỏi-ôn-tập)

---

## 3.1 throw

`throw` **ném** một object exception:

```java
public void withdraw(double amount) {
    if (amount <= 0) {
        throw new IllegalArgumentException("Số tiền phải dương: " + amount);
    }
    if (amount > balance) {
        throw new IllegalStateException("Số dư không đủ");
    }
    balance -= amount;
}
```

Sau `throw`, method dừng ngay, giống như `return`. Code ngay sau `throw` trong cùng khối là lỗi biên dịch `unreachable statement`.

Exception có sẵn nên dùng:

| Exception | Dùng khi |
|---|---|
| `IllegalArgumentException` | Tham số sai |
| `IllegalStateException` | Object đang ở trạng thái không cho phép |
| `NullPointerException` | Tham số `null` không được phép, thường qua `Objects.requireNonNull` |
| `UnsupportedOperationException` | Thao tác không hỗ trợ |
| `IndexOutOfBoundsException` | Chỉ số sai |

```java
this.name = Objects.requireNonNull(name, "name không được null");
```

---

## 3.2 throws

`throws` **khai báo** method có thể ném exception, để bên gọi biết và xử lý:

```java
public String loadTemplate(String name) throws IOException {
    return Files.readString(Path.of("templates", name));
}
```

| | `throw` | `throws` |
|---|---|---|
| Vị trí | Trong thân method | Ở chữ ký method |
| Theo sau là | Một object | Một hoặc nhiều tên class |
| Làm gì | Thực sự ném | Khai báo có thể ném |

`throws` **bắt buộc** với checked exception không tự xử lý. Với unchecked exception, `throws` không bắt buộc nhưng có thể ghi để làm tài liệu.

`main` cũng có thể `throws Exception`, tiện khi viết thử nghiệm, nhưng không nên dùng trong code thật.

---

## 3.3 Tạo exception riêng

Tạo exception riêng khi cần **mang ý nghĩa nghiệp vụ** và để bắt riêng:

```java
public class InsufficientBalanceException extends RuntimeException {

    private final double required;
    private final double available;

    public InsufficientBalanceException(double required, double available) {
        super(String.format("Cần %.0f nhưng chỉ có %.0f", required, available));
        this.required = required;
        this.available = available;
    }

    public double getRequired() { return required; }
    public double getAvailable() { return available; }
}
```

Chọn class cha:

| Kế thừa | Kết quả |
|---|---|
| `RuntimeException` | Unchecked, phổ biến nhất hiện nay, Spring cũng theo cách này |
| `Exception` | Checked, chỉ khi thật sự muốn ép bên gọi xử lý |

Quy tắc đặt tên và thiết kế:

- Tên kết thúc bằng `Exception`.
- Có constructor nhận `message`, và constructor nhận `message` cùng `cause`.
- Thông điệp rõ ràng, có dữ liệu cụ thể để dễ tìm lỗi.
- Có thể thêm field như mã lỗi, id của đối tượng.

Ví dụ cây exception nghiệp vụ trong backend:

```text
RuntimeException
   └── BusinessException          (có errorCode)
          ├── NotFoundException
          │      └── OrderNotFoundException
          ├── ConflictException
          └── ValidationException
```

---

## 3.4 Nối nguyên nhân

Khi bắt một exception kỹ thuật và ném exception khác, **luôn giữ exception gốc** làm `cause`:

```java
public User loadUser(long id) {
    try {
        return jdbc.query(...);
    } catch (SQLException e) {
        throw new DataAccessException("Không tải được user " + id, e);   // e là cause
    }
}
```

Stack trace sẽ có cả hai:

```text
DataAccessException: Không tải được user 42
    at UserRepository.loadUser(...)
    ...
Caused by: java.sql.SQLException: Connection refused
    at ...
```

Nếu viết `new DataAccessException("...")` mà bỏ `e`, nguyên nhân gốc **mất hoàn toàn**, rất khó tìm lỗi.

Lý do chuyển đổi exception: tầng trên không nên phụ thuộc vào chi tiết tầng dưới. Service không cần biết đó là `SQLException` hay lỗi của MongoDB. Spring làm đúng việc này với `DataAccessException`.

---

## 3.5 Bắt rồi ném lại

```java
try {
    process(order);
} catch (PaymentException e) {
    log.error("Thanh toán thất bại cho đơn {}", order.getId(), e);
    throw e;                            // ném lại chính nó
}
```

Chỉ bắt rồi ném lại khi **có thêm giá trị**: ghi log kèm ngữ cảnh, dọn dẹp, chuyển đổi kiểu. Bắt chỉ để ném lại không làm gì thì đừng bắt.

Tránh ghi log **ở mọi tầng** rồi ném lại: cùng một lỗi sẽ xuất hiện nhiều lần trong log. Quy ước chung là ghi log ở **một chỗ**, thường là tầng ngoài cùng.

---

## 3.6 Override và exception

Method ghi đè **không được ném checked exception rộng hơn hoặc mới hơn** method gốc:

```java
class Reader {
    void read() throws IOException { }
}

class FileReader2 extends Reader {
    @Override void read() throws FileNotFoundException { }     // được: hẹp hơn
}

class BadReader extends Reader {
    @Override void read() throws Exception { }                 // lỗi: rộng hơn
}

class NoThrowReader extends Reader {
    @Override void read() { }                                  // được: không ném gì
}
```

Lý do: code gọi qua kiểu cha `Reader r` chỉ chuẩn bị xử lý `IOException`. Nếu class con ném `Exception`, code đó không bắt được. Đây là nguyên tắc Liskov đã học ở phần 11.

Unchecked exception không bị ràng buộc này.

---

## 3.7 Câu hỏi ôn tập

1. Phân biệt `throw` và `throws`.
2. Khi nào dùng `IllegalArgumentException`, khi nào dùng `IllegalStateException`?
3. Exception tự định nghĩa nên kế thừa `RuntimeException` hay `Exception`? Vì sao?
4. Một exception tự định nghĩa tốt cần những gì?
5. Vì sao phải truyền exception gốc làm `cause`? Bỏ đi thì sao?
6. Khi nào nên bắt rồi ném lại?
7. Method ghi đè có được ném checked exception rộng hơn không? Vì sao?
