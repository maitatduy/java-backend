# 1. Vì sao cần Optional

## Mục lục

1. [Vấn đề của null](#11-vấn-đề-của-null)
2. [Optional là gì](#12-optional-là-gì)
3. [Tạo Optional](#13-tạo-optional)
4. [Optional là một hộp](#14-optional-là-một-hộp)
5. [Optional ở đâu trong JDK](#15-optional-ở-đâu-trong-jdk)
6. [Câu hỏi ôn tập](#16-câu-hỏi-ôn-tập)

---

## 1.1 Vấn đề của null

`null` nghĩa là "không có giá trị". Vấn đề là **kiểu dữ liệu không cho biết** một biến có thể `null` hay không:

```java
User findByEmail(String email);     // trả null khi không tìm thấy? hay ném exception?
```

Người gọi phải đọc tài liệu hoặc đoán. Quên kiểm tra là gặp `NullPointerException`, lỗi phổ biến nhất trong Java:

```java
String city = findByEmail(email).getAddress().getCity().toUpperCase();
// bất kỳ mắt xích nào null đều gây NPE
```

Cách phòng thủ cũ dẫn tới `if` lồng nhau:

```java
User user = findByEmail(email);
if (user != null) {
    Address address = user.getAddress();
    if (address != null) {
        String city = address.getCity();
        if (city != null) {
            return city.toUpperCase();
        }
    }
}
return "UNKNOWN";
```

Tony Hoare, người tạo ra tham chiếu `null` năm 1965, gọi nó là "sai lầm tỉ đô" của mình.

---

## 1.2 Optional là gì

`java.util.Optional<T>`, có từ Java 8, là một **hộp chứa** có thể **có một giá trị** hoặc **rỗng**.

```java
Optional<User> findByEmail(String email);
```

Chữ ký method giờ **nói rõ**: kết quả có thể không có. Trình biên dịch buộc người gọi phải "mở hộp", không thể vô tình gọi `getAddress()` trên kết quả.

Đoạn code ở trên viết lại:

```java
return findByEmail(email)
        .map(User::getAddress)
        .map(Address::getCity)
        .map(String::toUpperCase)
        .orElse("UNKNOWN");
```

| | `null` | `Optional` |
|---|---|---|
| Kiểu có nói "có thể không có" | Không | **Có** |
| Quên kiểm tra | NPE khi chạy | Không gọi thẳng method được |
| Xử lý chuỗi | `if` lồng nhau | `map` nối chuỗi |
| Giá trị mặc định | Toán tử ba ngôi | `orElse` |

Mục tiêu thiết kế của Optional theo Brian Goetz, kiến trúc sư Java: làm **kiểu trả về** cho method có thể "không có kết quả". Không phải để thay thế mọi `null`.

---

## 1.3 Tạo Optional

| Method | Khi nào | Truyền `null` |
|---|---|---|
| `Optional.of(value)` | Chắc chắn có giá trị | Ném `NullPointerException` |
| `Optional.ofNullable(value)` | Giá trị có thể `null` | Trả `Optional.empty()` |
| `Optional.empty()` | Không có giá trị | |

```java
Optional<String> a = Optional.of("An");
Optional<String> b = Optional.ofNullable(map.get("key"));     // có thể rỗng
Optional<String> c = Optional.empty();

Optional.of(null);                  // NullPointerException
Optional.ofNullable(null);          // Optional.empty
```

Dùng `of` khi giá trị chắc chắn không `null`: nếu sai, lỗi lộ ra **ngay** tại chỗ tạo chứ không trôi đi xa.

Bọc API cũ trả `null`:

```java
public Optional<User> findById(long id) {
    return Optional.ofNullable(cache.get(id));
}
```

---

## 1.4 Optional là một hộp

```text
Optional.of("An")       Optional.empty()
 +---------+             +---------+
 |  "An"   |             |         |
 +---------+             +---------+
```

Đặc điểm:

- **Bất biến**: không đổi được giá trị bên trong. `map`, `filter` trả Optional mới.
- **Không bao giờ** tự nó là `null` nếu dùng đúng: method trả `Optional` không được trả `null`.
- `toString`: `Optional[An]` hoặc `Optional.empty`.
- `equals`: hai Optional bằng nhau nếu cùng rỗng hoặc giá trị bên trong `equals`.
- **Không** `Serializable`: không dùng làm field của entity hay DTO gửi qua mạng.
- Là value-based class: không dùng `==` và không `synchronized` trên nó.

---

## 1.5 Optional ở đâu trong JDK

| API | Trả về |
|---|---|
| `stream.findFirst()`, `findAny()` | `Optional<T>` |
| `stream.max(c)`, `min(c)`, `reduce(op)` | `Optional<T>` |
| `IntStream.max()`, `average()` | `OptionalInt`, `OptionalDouble` |
| `ProcessHandle.parent()` | `Optional<ProcessHandle>` |
| Spring Data `repository.findById(id)` | `Optional<T>` |

```java
Optional<Order> biggest = orders.stream().max(Comparator.comparing(Order::getTotal));
Optional<User> user = userRepository.findById(42L);
```

---

## 1.6 Câu hỏi ôn tập

1. Vì sao `null` gây nhiều lỗi? Kiểu `User` cho biết gì về khả năng `null`?
2. Optional giải quyết vấn đề gì?
3. `Optional.of` và `Optional.ofNullable` khác nhau thế nào? Khi nào dùng cái nào?
4. Optional có thay đổi được giá trị bên trong không?
5. Vì sao không dùng Optional làm field của entity?
6. Kể ba API trong JDK hoặc Spring trả về Optional.
