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

Đặt code của phần này trong package `com.backend.javacore.optional`, chia thành hai package con:

```text
src/main/java/com/backend/javacore/
├── ...
├── streams/
└── optional/
    ├── theory/
    │   ├── NullProblem.java
    │   ├── CreatingOptional.java
    │   ├── GettingValues.java
    │   ├── Transforming.java
    │   └── AntiPatterns.java
    └── exercises/
        ├── Ex01Repository.java
        ├── Ex02OrElseTrap.java
        ├── Ex03NestedIfs.java
        ├── Ex04ConfigReader.java
        ├── Ex05FlatMapChain.java
        ├── Ex06FirstMatch.java
        ├── Ex07CacheFallback.java
        ├── Ex08FilterEmpty.java
        ├── Ex09Refactor.java
        └── Ex10FindBug.java
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `NullProblem.java` | Ghi chú 1 | Chuỗi getter gây NPE, `if` lồng nhau |
| `CreatingOptional.java` | Ghi chú 1 | `of`, `ofNullable`, `empty`, `of(null)` ném NPE |
| `GettingValues.java` | Ghi chú 2 | `orElse` và `orElseGet` với method có lệnh in, `orElseThrow`, `ifPresentOrElse`, `or` |
| `Transforming.java` | Ghi chú 3 | `map` trả `null`, `map` và `flatMap`, `filter`, `stream` |
| `AntiPatterns.java` | Ghi chú 4 | Mỗi anti-pattern kèm bản sửa |

---

## 5.3 Lỗi thường gặp

| Lỗi | Nguyên nhân | Cách sửa |
|---|---|---|
| `NoSuchElementException: No value present` | `get()` hoặc `orElseThrow()` trên Optional rỗng | Kiểm tra bằng `orElse`, `orElseThrow` với exception rõ nghĩa |
| `NullPointerException` tại `Optional.of` | Truyền `null` vào `of` | `ofNullable` |
| `NullPointerException` khi gọi method trên Optional | Method trả `Optional` lại trả `null` | Luôn trả `Optional.empty()` |
| `incompatible types: Optional<Optional<X>>` | `map` với hàm trả Optional | `flatMap` |
| Dữ liệu bị tạo hoặc lưu thừa | `orElse(expensiveCall())` | `orElseGet` |
| `incompatible types: Optional<User> cannot be converted to User` | Quên mở hộp | `orElseThrow`, `orElse` |
| Jackson trả JSON lạ cho field Optional | Dùng Optional làm field DTO | Field thường |
| `cannot find symbol: method map` | Gọi `map` trên `OptionalInt` | `boxed` trước hoặc xử lý giá trị cuối |

---

## 5.4 Thử nhanh với jshell

Mở `jshell` rồi đoán kết quả trước khi chạy:

```text
jshell> Optional.of(null)
jshell> Optional.ofNullable(null)
jshell> Optional.empty().get()
jshell> String make() { System.out.println("make called"); return "d"; }
jshell> Optional.of("An").orElse(make())
jshell> Optional.of("An").orElseGet(() -> make())
jshell> Optional.of("An").map(String::length)
jshell> Optional.of("An").map(s -> (String) null)
jshell> Optional.of("An").map(s -> Optional.of(s.length()))
jshell> Optional.of("An").flatMap(s -> Optional.of(s.length()))
jshell> Optional.of("An").filter(s -> s.startsWith("B"))
jshell> Optional.empty().or(() -> Optional.of("backup"))
jshell> java.util.stream.Stream.of(Optional.of(1), Optional.empty()).flatMap(Optional::stream).toList()
```

---

## 5.5 Bài tập

1. **Repository**: viết `InMemoryUserRepository` với `Optional<User> findById`, `findByEmail`. Viết `UserService.getById` ném `UserNotFoundException` khi không có.

2. **Bẫy orElse**: viết `findOrCreate(String email)` bằng `orElse` và bằng `orElseGet`, đếm số lần method `create` được gọi trong hai trường hợp có và không có user.

3. **If lồng nhau**: cho đoạn code bốn tầng `if (x != null)`, viết lại bằng chuỗi `map`, `filter`, `orElse`.

4. **Đọc cấu hình**: method `Optional<String> get(String key)` đọc từ `Properties`. Viết `getInt(key, default)`, `getBoolean(key)` trả `Optional<Boolean>`, và `getRequired(key)` ném exception rõ nghĩa.

5. **Chuỗi flatMap**: `User.getDepartment()`, `Department.getManager()` đều trả Optional. Lấy email của quản lý, không có thì trả `"hr@company.com"`.

6. **Tìm phần tử đầu tiên**: từ `List<Product>`, tìm sản phẩm rẻ nhất còn hàng thuộc danh mục cho trước, trả Optional.

7. **Cache dự phòng**: tìm cấu hình theo thứ tự biến môi trường, file, giá trị mặc định bằng `or`.

8. **Lọc rỗng**: cho danh sách id, gọi `findById` cho từng id, trả về danh sách user tìm thấy và danh sách id không tìm thấy.

9. **Sửa thiết kế**: cho class có field `Optional<String>`, method nhận tham số `Optional<LocalDate>`, method trả `Optional<List<Order>>`. Thiết kế lại theo ghi chú 4.

10. **Tìm bug**: đoạn code sau có năm chỗ sai, hãy tìm và sửa:

```java
public Optional<User> findByEmail(String email) {
    User u = map.get(email);
    if (u == null) return null;
    return Optional.of(u);
}

Optional<String> nick = Optional.of(user.getNickname());

User guest = repo.findByEmail(e).orElse(repo.save(new User(e)));

if (opt.isPresent()) {
    System.out.println(opt.get().getName());
}

Optional<Optional<Address>> addr = repo.findById(1L).map(User::getAddress);
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Vấn đề của `null`, Optional giải quyết điều gì.
- `of`, `ofNullable`, `empty`.
- `orElse` và `orElseGet`, `orElseThrow` với exception nghiệp vụ.
- `ifPresent`, `ifPresentOrElse`, `or`.
- `map`, `flatMap`, `filter`, `stream`, nối chuỗi thay `if` lồng nhau.
- Dùng Optional làm kiểu trả về, không làm field, tham số, collection.
- Các anti-pattern và cách sửa.
- Optional trong Spring Data và controller.
