# 4. Dùng Optional đúng cách

## Mục lục

1. [Dùng Optional ở đâu](#41-dùng-optional-ở-đâu)
2. [Không dùng Optional ở đâu](#42-không-dùng-optional-ở-đâu)
3. [Anti-pattern](#43-anti-pattern)
4. [Optional trong Spring](#44-optional-trong-spring)
5. [Các cách khác để xử lý null](#45-các-cách-khác-để-xử-lý-null)
6. [Câu hỏi ôn tập](#46-câu-hỏi-ôn-tập)

---

## 4.1 Dùng Optional ở đâu

**Kiểu trả về** của method có thể không có kết quả, đó là mục đích chính:

```java
public interface UserRepository {
    Optional<User> findByEmail(String email);       // có thể không tìm thấy
}

public Optional<Coupon> findBestCoupon(Cart cart) { ... }

Optional<String> getHeader(String name);
```

Quy ước đặt tên trong nhiều dự án: `findXxx` trả Optional, `getXxx` trả giá trị hoặc ném exception.

---

## 4.2 Không dùng Optional ở đâu

| Vị trí | Vì sao không | Dùng thay |
|---|---|---|
| **Field** của class | Không `Serializable`, tốn bộ nhớ, JPA và Jackson không hỗ trợ tốt | Field có thể `null`, getter trả Optional nếu muốn |
| **Tham số** method | Người gọi phải bọc, vẫn có thể truyền `null` cho chính Optional | Overload, hoặc tham số có thể `null` có ghi chú |
| **Collection** | Collection rỗng đã nói "không có gì" | Trả `List.of()`, không trả `Optional<List<T>>` |
| Phần tử trong collection | `List<Optional<T>>` khó dùng | Lọc bỏ trước |
| Khóa hoặc giá trị Map | Rắc rối không cần thiết | `getOrDefault`, `containsKey` |
| Kiểu primitive | Boxing | `OptionalInt` hoặc giá trị đặc biệt |

Getter trả Optional cho field có thể `null`:

```java
@Entity
public class User {
    private String nickname;                    // field có thể null

    public Optional<String> getNickname() {     // getter nói rõ
        return Optional.ofNullable(nickname);
    }
}
```

Lưu ý: một số framework như Jackson, JPA cần getter chuẩn trả kiểu của field. Kiểm tra trước khi áp dụng cho entity và DTO.

Tham số Optional:

```java
// tránh
public List<Order> search(String keyword, Optional<LocalDate> from) { ... }
search("abc", Optional.empty());
search("abc", null);            // vẫn gọi được: NPE bên trong

// nên
public List<Order> search(String keyword) { ... }
public List<Order> search(String keyword, LocalDate from) { ... }
```

---

## 4.3 Anti-pattern

| Code | Vấn đề | Sửa |
|---|---|---|
| `return null;` trong method trả `Optional` | Phá vỡ hợp đồng, gây NPE | `return Optional.empty();` |
| `if (opt.isPresent()) return opt.get(); else return x;` | Dài dòng | `return opt.orElse(x);` |
| `opt.get()` không kiểm tra | NPE đổi tên thành `NoSuchElementException` | `orElseThrow(() -> ...)` |
| `orElse(repo.save(...))` | Luôn chạy | `orElseGet(() -> repo.save(...))` |
| `Optional.of(x)` khi `x` có thể `null` | NPE | `Optional.ofNullable(x)` |
| `Optional<List<T>>` | Hai cách nói "rỗng" | `List<T>` rỗng |
| `opt.map(...).isPresent()` để kiểm tra | Khó đọc | `opt.filter(...).isPresent()` hoặc `if` |
| `opt1.equals(opt2)` để so giá trị | Được nhưng tạo Optional không cần | So giá trị trực tiếp |
| `Optional.ofNullable(x).ifPresent(...)` chỉ một bước | Dài hơn `if (x != null)` | `if` |

---

## 4.4 Optional trong Spring

Spring Data JPA:

```java
public interface UserRepository extends JpaRepository<User, Long> {
    Optional<User> findByEmail(String email);       // tự sinh truy vấn
}

User user = userRepository.findById(id)
        .orElseThrow(() -> new ResourceNotFoundException("User", id));
```

Controller trả 404 khi không tìm thấy:

```java
@GetMapping("/users/{id}")
public ResponseEntity<UserDto> get(@PathVariable Long id) {
    return userService.findById(id)
            .map(mapper::toDto)
            .map(ResponseEntity::ok)
            .orElse(ResponseEntity.notFound().build());
}
```

Tham số request không bắt buộc, Spring hỗ trợ Optional ở tham số controller:

```java
@GetMapping("/orders")
public List<OrderDto> list(@RequestParam Optional<String> status) { ... }
// tương đương @RequestParam(required = false) String status
```

Đây là ngoại lệ hợp lý cho quy tắc "không dùng Optional làm tham số", vì framework gọi method chứ không phải code của bạn.

---

## 4.5 Các cách khác để xử lý null

Optional không phải công cụ duy nhất:

| Cách | Ví dụ |
|---|---|
| Kiểm tra sớm, ném lỗi rõ | `this.name = Objects.requireNonNull(name, "name");` |
| Giá trị mặc định | `Objects.requireNonNullElse(x, "default")` |
| Collection rỗng thay `null` | `return List.of();` |
| Null Object pattern | `NoDiscount` cài đặt `Discount`, trả 0 |
| Annotation | `@NonNull`, `@Nullable` cho IDE và công cụ phân tích cảnh báo |
| Bean Validation | `@NotNull` trên field DTO, học ở phần Spring |
| So sánh an toàn | `"ADMIN".equals(role)`, `Objects.equals(a, b)` |

Kết hợp hợp lý:

- **Đầu vào** của method: kiểm tra bằng `requireNonNull` hoặc `@NotNull`.
- **Đầu ra** có thể không có: trả `Optional`.
- **Đầu ra** là danh sách: trả collection rỗng.
- **Bên trong** class: dùng `null` cho field là bình thường, miễn getter rõ ràng.

---

## 4.6 Câu hỏi ôn tập

1. Optional được thiết kế để dùng ở vị trí nào?
2. Vì sao không dùng Optional làm field của entity, tham số method?
3. Method trả `Optional<List<Order>>` có vấn đề gì?
4. Nêu năm anti-pattern với Optional và cách sửa.
5. Viết controller trả 200 với DTO nếu tìm thấy, 404 nếu không.
6. `@RequestParam Optional<String>` có vi phạm quy tắc không dùng Optional làm tham số không?
7. Kể ba cách xử lý `null` ngoài Optional.
