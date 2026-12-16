# 4. Chọn abstract class hay interface

## Mục lục

1. [So sánh abstract class và interface](#41-so-sánh-abstract-class-và-interface)
2. [Khi nào dùng cái nào](#42-khi-nào-dùng-cái-nào)
3. [Kết hợp cả hai](#43-kết-hợp-cả-hai)
4. [Interface có sẵn của Java](#44-interface-có-sẵn-của-java)
5. [Thiết kế theo interface](#45-thiết-kế-theo-interface)
6. [Nguyên tắc tách interface](#46-nguyên-tắc-tách-interface)
7. [Câu hỏi ôn tập](#47-câu-hỏi-ôn-tập)

---

## 4.1 So sánh abstract class và interface

| Tiêu chí | Abstract class | Interface |
|---|---|---|
| Từ khóa | `abstract class`, `extends` | `interface`, `implements` |
| Số lượng một class dùng | Một | Nhiều |
| Field instance | Có | Không, chỉ hằng số |
| Constructor | Có | Không |
| Method có thân | Có | Có từ Java 8, qua `default`, `static`, `private` |
| Mức truy cập method | Tùy ý | Method công khai đều `public` |
| Quan hệ | is-a, cùng họ | can-do, khả năng |
| Giữ trạng thái chung | Được | Không |

---

## 4.2 Khi nào dùng cái nào

Chọn **interface** khi:

- Muốn định nghĩa **khả năng** mà các class không liên quan cùng có: `Comparable`, `Closeable`.
- Muốn một class mang nhiều vai trò.
- Muốn định nghĩa **hợp đồng** giữa các tầng: `UserRepository`, `PaymentGateway`.
- Không chắc thì chọn interface, vì linh hoạt hơn.

Chọn **abstract class** khi:

- Các class con **cùng họ** và chia sẻ **trạng thái** hoặc code chung: `BaseEntity` có `id`, `createdAt`.
- Cần constructor để kiểm tra dữ liệu chung.
- Cần method `protected` hoặc field không public.
- Dùng mẫu template method với các bước có thứ tự cố định.

Effective Java khuyên: **ưu tiên interface hơn abstract class**.

---

## 4.3 Kết hợp cả hai

Mẫu phổ biến trong thư viện Java: **interface định nghĩa hợp đồng, abstract class cung cấp cài đặt khung**, class cụ thể kế thừa abstract class.

```text
interface List<E>                     hợp đồng
     |
abstract class AbstractList<E>        cài đặt sẵn phần lớn method dựa trên get và size
     |
class ArrayList<E>                    chỉ cần cài đặt phần còn lại
```

```java
public interface Notifier {
    void send(String to, String message);
}

public abstract class AbstractNotifier implements Notifier {
    @Override
    public final void send(String to, String message) {
        if (to == null || to.isBlank()) throw new IllegalArgumentException("Thiếu người nhận");
        doSend(to, message.strip());
    }
    protected abstract void doSend(String to, String message);
}

public class EmailNotifier extends AbstractNotifier {
    @Override protected void doSend(String to, String message) { ... }
}
```

Lợi ích: bên dùng chỉ phụ thuộc `Notifier`. Ai muốn tự cài đặt hoàn toàn vẫn được, ai muốn dùng lại kiểm tra chung thì kế thừa `AbstractNotifier`.

---

## 4.4 Interface có sẵn của Java

| Interface | Method chính | Dùng để |
|---|---|---|
| `Comparable<T>` | `compareTo(T o)` | Thứ tự tự nhiên, cho `sort` |
| `Comparator<T>` | `compare(T a, T b)` | Thứ tự tùy chỉnh |
| `Iterable<T>` | `iterator()` | Dùng được trong vòng lặp for-each |
| `AutoCloseable` | `close()` | Dùng được trong try-with-resources, học ở phần 15 |
| `Runnable` | `run()` | Công việc chạy trên thread, học ở phần 25 |
| `Cloneable`, `Serializable` | Không có method | Interface đánh dấu, marker interface |

Ví dụ `Comparable`:

```java
public class Product implements Comparable<Product> {
    private final String name;
    private final double price;

    @Override
    public int compareTo(Product other) {
        return Double.compare(this.price, other.price);   // tăng dần theo giá
    }
}

List<Product> products = new ArrayList<>(...);
Collections.sort(products);                 // dùng compareTo
```

`compareTo` trả về số âm nếu `this` nhỏ hơn, `0` nếu bằng, số dương nếu lớn hơn. Dùng `Integer.compare` hoặc `Double.compare` thay vì phép trừ để tránh tràn số.

---

## 4.5 Thiết kế theo interface

Trong backend, các tầng giao tiếp qua interface:

```java
public interface UserRepository {
    Optional<User> findById(long id);
    User save(User user);
}

public class JdbcUserRepository implements UserRepository { ... }
public class InMemoryUserRepository implements UserRepository { ... }    // dùng khi test

public class UserService {
    private final UserRepository repo;          // chỉ biết interface
    public UserService(UserRepository repo) { this.repo = repo; }
}
```

Lợi ích:

| Lợi ích | Giải thích |
|---|---|
| Đổi cài đặt dễ | Đổi từ JDBC sang JPA không sửa `UserService` |
| Test dễ | Truyền `InMemoryUserRepository` thay vì kết nối database thật |
| Làm việc song song | Một người viết service dựa trên interface, người khác viết cài đặt |
| Giảm phụ thuộc | Đây là nguyên tắc đảo ngược phụ thuộc, chữ D trong SOLID |

Spring Data JPA đi xa hơn: bạn chỉ viết interface `UserRepository extends JpaRepository<User, Long>`, Spring tự tạo class cài đặt lúc chạy.

---

## 4.6 Nguyên tắc tách interface

**Interface Segregation Principle**, chữ I trong SOLID: **không ép class phụ thuộc vào method nó không dùng**.

```java
// interface quá lớn
interface Worker {
    void work();
    void eat();
    void attendMeeting();
}

class Robot implements Worker {
    public void eat() { throw new UnsupportedOperationException(); }    // dấu hiệu sai
    ...
}
```

Tách thành các interface nhỏ:

```java
interface Workable { void work(); }
interface Eatable { void eat(); }
interface MeetingAttendee { void attendMeeting(); }

class Human implements Workable, Eatable, MeetingAttendee { ... }
class Robot implements Workable { ... }
```

Interface nhỏ, tập trung một việc thì dễ cài đặt, dễ dùng lại và dễ mock khi test.

---

## 4.7 Câu hỏi ôn tập

1. So sánh abstract class và interface theo năm tiêu chí.
2. Khi nào chọn interface? Khi nào chọn abstract class?
3. Giải thích mẫu interface cộng abstract class khung như `List` và `AbstractList`.
4. `compareTo` trả về gì? Vì sao không nên dùng phép trừ?
5. Marker interface là gì? Cho ví dụ.
6. Vì sao service nên phụ thuộc vào interface repository thay vì class cụ thể?
7. Nguyên tắc tách interface là gì? Dấu hiệu vi phạm là gì?
