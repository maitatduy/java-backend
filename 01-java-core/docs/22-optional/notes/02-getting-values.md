# 2. Lấy giá trị

## Mục lục

1. [isPresent, isEmpty và get](#21-ispresent-isempty-và-get)
2. [orElse và orElseGet](#22-orelse-và-orelseget)
3. [orElseThrow](#23-orelsethrow)
4. [ifPresent và ifPresentOrElse](#24-ifpresent-và-ifpresentorelse)
5. [or](#25-or)
6. [Chọn method nào](#26-chọn-method-nào)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 isPresent, isEmpty và get

```java
Optional<User> opt = repo.findById(id);
opt.isPresent();        // true nếu có giá trị
opt.isEmpty();          // Java 11, ngược lại
opt.get();              // lấy giá trị, rỗng thì NoSuchElementException: No value present
```

Cách dùng **sai** phổ biến nhất:

```java
if (opt.isPresent()) {
    User u = opt.get();
    ...
}
```

Đoạn này không khác gì `if (u != null)`, chỉ dài hơn. Còn tệ hơn là gọi `get()` không kiểm tra, chẳng khác gì gọi method trên biến có thể `null`.

Các method dưới đây thay thế cặp `isPresent` và `get` trong hầu hết trường hợp. Từ Java 10, `orElseThrow()` không tham số làm đúng việc của `get()` nhưng tên rõ ý hơn, nên được khuyên dùng thay cho `get()`.

---

## 2.2 orElse và orElseGet

Trả về giá trị bên trong, hoặc giá trị mặc định khi rỗng:

```java
String name = opt.map(User::getName).orElse("Khách");
User user = opt.orElseGet(() -> userService.createGuest());
```

| | `orElse(value)` | `orElseGet(supplier)` |
|---|---|---|
| Tham số | Giá trị | `Supplier` |
| Tính giá trị mặc định | **Luôn luôn**, kể cả khi có giá trị | **Chỉ khi rỗng** |
| Dùng khi | Hằng số, giá trị có sẵn | Tạo object, gọi method, truy vấn |

Bẫy của `orElse`:

```java
static String make() { System.out.println("make called"); return "default"; }

Optional.of("An").orElse(make());           // in "make called", trả "An"
Optional.of("An").orElseGet(Op::make);      // không in gì, trả "An"
```

Tham số của `orElse` được tính **trước** khi gọi method, đúng quy tắc của Java. Nếu tham số là lời gọi tốn kém hoặc có tác dụng phụ, như ghi database, thì nó vẫn chạy dù không cần:

```java
User u = repo.findByEmail(email).orElse(repo.save(new User(email)));
// luôn lưu user mới, kể cả khi đã tìm thấy: lỗi nghiêm trọng

User u = repo.findByEmail(email).orElseGet(() -> repo.save(new User(email)));
// đúng: chỉ lưu khi không tìm thấy
```

`orElse(null)` hợp lệ khi phải trả `null` cho API cũ, nhưng nên hạn chế.

---

## 2.3 orElseThrow

Lấy giá trị, rỗng thì ném exception:

```java
User u = opt.orElseThrow();                                         // NoSuchElementException
User u = opt.orElseThrow(() -> new UserNotFoundException(id));      // exception nghiệp vụ
```

Mẫu rất phổ biến trong service Spring:

```java
public UserDto getUser(long id) {
    User user = userRepository.findById(id)
            .orElseThrow(() -> new ResourceNotFoundException("User", id));
    return mapper.toDto(user);
}
```

`@ControllerAdvice` chuyển exception này thành HTTP 404. Đây là cách dùng Optional tốt nhất ở tầng service: không có giá trị là **lỗi nghiệp vụ** rõ ràng.

---

## 2.4 ifPresent và ifPresentOrElse

Làm gì đó **nếu có** giá trị:

```java
opt.ifPresent(u -> mailService.sendWelcome(u));
opt.ifPresent(System.out::println);
```

Có cả nhánh rỗng, từ Java 9:

```java
opt.ifPresentOrElse(
        u -> log.info("Tìm thấy {}", u.getName()),
        () -> log.warn("Không tìm thấy user {}", id));
```

Dùng khi chỉ cần **tác dụng phụ**: in, log, gửi. Khi cần **giá trị** thì dùng `map` và `orElse`.

---

## 2.5 or

`or(Supplier<Optional<T>>)`, Java 9, thử nguồn khác khi rỗng, kết quả vẫn là Optional:

```java
Optional<User> user = cache.find(id)
        .or(() -> repo.findById(id))
        .or(() -> remoteService.fetch(id));
```

| Method | Khi rỗng trả về |
|---|---|
| `orElse(x)` | `T` |
| `orElseGet(sup)` | `T` |
| `or(sup)` | `Optional<T>`, nối tiếp được |

---

## 2.6 Chọn method nào

| Bạn muốn | Dùng |
|---|---|
| Giá trị hoặc mặc định cố định | `orElse(x)` |
| Giá trị hoặc mặc định tính tốn kém | `orElseGet(() -> ...)` |
| Giá trị, không có là lỗi | `orElseThrow(() -> new XxxException())` |
| Làm gì đó nếu có | `ifPresent` |
| Làm gì đó cả hai trường hợp | `ifPresentOrElse` |
| Thử nguồn khác | `or` |
| Kiểm tra có hay không, không cần giá trị | `isPresent`, `isEmpty` |
| `get()` | Gần như không bao giờ |

---

## 2.7 Câu hỏi ôn tập

1. Vì sao `if (opt.isPresent()) opt.get()` bị coi là cách dùng kém?
2. `orElse` và `orElseGet` khác nhau thế nào? Cho ví dụ `orElse` gây lỗi nghiêm trọng.
3. Viết method service lấy user theo id, không có thì ném `UserNotFoundException`.
4. Khi nào dùng `ifPresent`, khi nào dùng `map` với `orElse`?
5. `or` khác `orElseGet` ở kiểu trả về thế nào?
6. `get()` và `orElseThrow()` khác nhau thế nào?
