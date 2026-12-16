# 3. Hằng số và class tiện ích

## Mục lục

1. [Hằng số static final](#31-hằng-số-static-final)
2. [Hằng số lúc biên dịch](#32-hằng-số-lúc-biên-dịch)
3. [Đặt hằng số ở đâu](#33-đặt-hằng-số-ở-đâu)
4. [Class tiện ích](#34-class-tiện-ích)
5. [import static](#35-import-static)
6. [Singleton](#36-singleton)
7. [Câu hỏi ôn tập](#37-câu-hỏi-ôn-tập)

---

## 3.1 Hằng số static final

Hằng số trong Java là field **`static final`**:

- `static`: một bản cho cả class, không tốn bộ nhớ cho từng object.
- `final`: không gán lại được.

```java
public class OrderPolicy {
    public static final int MAX_ITEMS = 50;
    public static final double VAT_RATE = 0.1;
    public static final String DEFAULT_CURRENCY = "VND";
    public static final Duration PAYMENT_TIMEOUT = Duration.ofMinutes(15);
}

if (items.size() > OrderPolicy.MAX_ITEMS) { ... }
```

Quy tắc đặt tên: **UPPER_SNAKE_CASE**, chữ hoa nối bằng dấu gạch dưới.

Chỉ đặt tên kiểu hằng số khi giá trị **thật sự không đổi**. Field `static final` trỏ tới object thay đổi được như `ArrayList` không phải hằng số thật:

```java
public static final List<String> ROLES = new ArrayList<>();    // ai cũng add được: nguy hiểm
public static final List<String> ROLES = List.of("ADMIN", "USER");     // bất biến: đúng
```

Thay **số ma thuật** bằng hằng số có tên:

```java
if (password.length() < 8) { ... }                  // 8 là gì?
if (password.length() < MIN_PASSWORD_LENGTH) { ... } // rõ nghĩa, sửa một chỗ
```

---

## 3.2 Hằng số lúc biên dịch

Field `static final` kiểu primitive hoặc `String`, được gán bằng **biểu thức hằng**, là **hằng số lúc biên dịch**, compile-time constant:

```java
static final int MAX = 100;                     // hằng lúc biên dịch
static final String PREFIX = "ORD-" + MAX;      // hằng lúc biên dịch
static final long NOW = System.currentTimeMillis();     // KHÔNG: chỉ biết lúc chạy
static final Integer BOXED = 100;               // KHÔNG: kiểu wrapper
```

Trình biên dịch **chép thẳng giá trị** vào mọi chỗ dùng. Hệ quả:

- Đọc hằng số không làm class được khởi tạo, như ví dụ ở ghi chú 1.
- Dùng được làm nhãn `case` trong `switch` và giá trị trong annotation.
- **Bẫy**: nếu hằng số nằm ở thư viện khác và thư viện đổi giá trị, code của bạn vẫn giữ giá trị cũ cho tới khi biên dịch lại.

```java
switch (code) {
    case MAX: ...               // được vì MAX là hằng lúc biên dịch
}
```

---

## 3.3 Đặt hằng số ở đâu

| Cách | Đánh giá |
|---|---|
| Trong class dùng nó, để `private` | Tốt nhất khi chỉ một class dùng |
| Class `final` chuyên chứa hằng số của một chủ đề | Được, với constructor `private` |
| `enum` | Tốt nhất khi là tập giá trị có hạn như trạng thái, học ở phần 17 |
| Interface chỉ chứa hằng số | **Tránh**: class cài đặt bị lộ hằng số như một phần API |
| File cấu hình | Cho giá trị đổi theo môi trường như URL, mật khẩu, không hard code |

```java
public final class HttpHeaders {
    private HttpHeaders() { }
    public static final String AUTHORIZATION = "Authorization";
    public static final String CONTENT_TYPE = "Content-Type";
}
```

Không đặt mọi hằng số của dự án vào một class `Constants` khổng lồ. Nhóm theo chủ đề và đặt gần nơi dùng.

---

## 3.4 Class tiện ích

**Class tiện ích**, utility class, chỉ chứa method `static`, không có trạng thái:

```java
public final class StringUtils {

    private StringUtils() {                     // chặn tạo object
        throw new AssertionError("Không tạo object class tiện ích");
    }

    public static boolean isBlank(String s) {
        return s == null || s.isBlank();
    }

    public static String capitalize(String s) {
        if (isBlank(s)) return s;
        return Character.toUpperCase(s.charAt(0)) + s.substring(1);
    }
}

StringUtils.capitalize("java");     // "Java"
```

Ba đặc điểm:

1. Class `final`: không ai kế thừa.
2. Constructor `private`: không ai tạo object. Ném lỗi để chặn cả gọi từ bên trong class.
3. Mọi method `static`.

Ví dụ trong JDK: `Math`, `Arrays`, `Collections`, `Objects`.

Đừng lạm dụng: logic nghiệp vụ dùng dependency như repository thì nên là object được tiêm vào, không phải method `static`. Method `static` khó thay bằng bản giả khi test.

---

## 3.5 import static

`import static` cho phép dùng thành viên `static` **không cần ghi tên class**:

```java
import static java.lang.Math.PI;
import static java.lang.Math.sqrt;
import static java.util.Map.entry;

double area = PI * r * r;
double d = sqrt(x * x + y * y);
```

Dùng nhiều trong test:

```java
import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.mockito.Mockito.*;
```

Không nên lạm dụng `import static` với dấu `*` trong code thường: người đọc không biết `max` lấy từ đâu.

---

## 3.6 Singleton

**Singleton** là mẫu thiết kế đảm bảo class chỉ có **đúng một** object:

```java
public final class AppConfig {
    private static final AppConfig INSTANCE = new AppConfig();

    private final Properties props = new Properties();

    private AppConfig() {                       // không ai new được từ ngoài
        // đọc file cấu hình
    }

    public static AppConfig getInstance() {
        return INSTANCE;
    }
}

AppConfig.getInstance().get("db.url");
```

Cách viết trên an toàn với nhiều thread, vì JVM đảm bảo khởi tạo field `static` chỉ một lần.

Cách ngắn nhất là dùng `enum`, học ở phần 17:

```java
public enum AppConfig {
    INSTANCE;
    public String get(String key) { ... }
}
```

Nhược điểm của singleton tự viết: là trạng thái toàn cục, khó test, khó thay thế. Trong Spring, bean mặc định là **singleton do container quản lý**: một object cho cả ứng dụng nhưng vẫn được tiêm qua constructor, nên vẫn test được. Vì vậy trong ứng dụng Spring hầu như không cần tự viết singleton.

---

## 3.7 Câu hỏi ôn tập

1. Hằng số trong Java khai báo thế nào? Vì sao cần cả `static` và `final`?
2. `public static final List<String> ROLES = new ArrayList<>()` có vấn đề gì?
3. Hằng số lúc biên dịch là gì? Cho một ví dụ không phải hằng số lúc biên dịch.
4. Bẫy khi hằng số nằm ở thư viện khác là gì?
5. Vì sao không nên dùng interface chỉ để chứa hằng số?
6. Ba đặc điểm của class tiện ích là gì?
7. `import static` dùng khi nào?
8. Viết singleton bằng field `static final`. Vì sao trong Spring ít khi cần tự viết?
