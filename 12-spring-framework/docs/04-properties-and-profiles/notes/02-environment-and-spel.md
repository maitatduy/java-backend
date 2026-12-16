# 2. Environment và SpEL

## Mục lục

1. [Environment là gì](#21-environment-là-gì)
2. [Đọc giá trị bằng Environment](#22-đọc-giá-trị-bằng-environment)
3. [PropertySource và thứ tự ưu tiên](#23-propertysource-và-thứ-tự-ưu-tiên)
4. [Tên key với biến môi trường](#24-tên-key-với-biến-môi-trường)
5. [SpEL](#25-spel)
6. [Phân biệt ${} và #{}](#26-phân-biệt--và-)
7. [Resource](#27-resource)
8. [Câu hỏi ôn tập](#28-câu-hỏi-ôn-tập)

---

## 2.1 Environment là gì

`Environment` là interface đại diện cho môi trường mà ứng dụng đang chạy. Nó quản lý hai thứ:

| Thứ | Ý nghĩa |
|---|---|
| **Property** | Mọi cặp key, value từ file, biến môi trường, tham số JVM |
| **Profile** | Các profile đang bật, ghi chú 3 |

`@Value("${...}")` thực chất cũng hỏi `Environment` để lấy giá trị.

---

## 2.2 Đọc giá trị bằng Environment

```java
@Component
public class FeatureFlags {
    private final Environment env;

    public FeatureFlags(Environment env) { this.env = env; }

    public void print() {
        String name = env.getProperty("app.name");                       // null nếu thiếu
        int size = env.getProperty("app.page-size", Integer.class, 10);  // có mặc định
        String host = env.getRequiredProperty("mail.host");              // lỗi nếu thiếu
        boolean has = env.containsProperty("app.beta");
    }
}
```

| `@Value` | `Environment` |
|---|---|
| Đọc một lần lúc tạo bean | Đọc bất cứ lúc nào |
| Key cố định trong annotation | Key có thể tính lúc chạy |
| Gọn khi chỉ cần vài giá trị | Hợp khi cần đọc động hoặc kiểm tra có key không |

Ví dụ cần key động:

```java
String limit = env.getProperty("limit." + customerTier);   // limit.gold, limit.silver
```

---

## 2.3 PropertySource và thứ tự ưu tiên

Bên trong, `Environment` giữ một danh sách **PropertySource**. Khi tìm một key, nó duyệt từ đầu danh sách, nguồn nào có key trước thì thắng.

Với `AnnotationConfigApplicationContext`, thứ tự mặc định từ cao xuống thấp:

```text
1. System properties của JVM     java -Dmail.host=x
2. Biến môi trường của hệ điều hành  MAIL_HOST=x
3. Các file @PropertySource       file khai báo sau đứng trước file khai báo trước
```

Nghĩa là: cùng key `mail.host`, giá trị từ `-D` thắng biến môi trường, biến môi trường thắng file. Nhờ vậy file trong code chứa giá trị mặc định, còn khi triển khai chỉ cần ghi đè từ bên ngoài.

Xem danh sách thật:

```java
var env = (ConfigurableEnvironment) ctx.getEnvironment();
env.getPropertySources().forEach(ps -> System.out.println(ps.getName()));
```

Có thể tự thêm nguồn bằng code, ví dụ cho test:

```java
env.getPropertySources().addFirst(new MapPropertySource("test", Map.of("mail.host", "localhost")));
```

Spring Boot có danh sách dài hơn nhiều, với tham số dòng lệnh `--mail.host=x` đứng gần đầu.

---

## 2.4 Tên key với biến môi trường

Tên biến môi trường thường không chứa dấu chấm hay gạch ngang. Spring tự chuyển đổi khi tìm trong biến môi trường:

| Key trong code | Spring thử tìm |
|---|---|
| `mail.host` | `mail.host`, `mail_host`, `MAIL.HOST`, `MAIL_HOST` |

Vì vậy `@Value("${mail.host}")` đọc được biến môi trường `MAIL_HOST`. Với key có gạch ngang như `app.page-size`, Spring Framework thuần thay gạch ngang bằng gạch dưới: `APP_PAGE_SIZE`. Spring Boot có quy tắc linh hoạt hơn gọi là relaxed binding.

---

## 2.5 SpEL

**SpEL**, Spring Expression Language, là ngôn ngữ biểu thức nhỏ, viết trong `#{...}`:

```java
@Value("#{2 * 60}")                               int seconds;      // 120
@Value("#{T(java.lang.Math).random() * 100}")     double rand;      // gọi static method
@Value("#{systemProperties['user.home']}")        String home;      // đọc system property
@Value("#{mailClient.port}")                      int port;         // thuộc tính của bean khác
@Value("#{'${app.features}'.split(',')}")         String[] list;    // kết hợp ${} và #{}
@Value("#{${app.page-size} > 50 ? 50 : ${app.page-size}}") int size; // toán tử điều kiện
```

| Cú pháp SpEL | Ý nghĩa |
|---|---|
| `T(Class)` | Tham chiếu tới class để gọi static |
| `beanName.prop` | Đọc thuộc tính của bean, cần getter |
| `a ?: b` | Toán tử Elvis, dùng `b` nếu `a` là `null` |
| `obj?.prop` | Truy cập an toàn, trả `null` nếu `obj` là `null` |
| `list.?[x > 5]` | Lọc collection |

SpEL mạnh nhưng khó đọc và không được kiểm tra lúc biên dịch. Dùng cho những trường hợp đơn giản, logic phức tạp nên viết bằng Java trong method `@Bean`.

SpEL còn xuất hiện ở nhiều nơi khác trong hệ sinh thái Spring: `@PreAuthorize("hasRole('ADMIN')")` của Spring Security, `@Cacheable(key = "#id")`, `@ConditionalOnExpression` của Spring Boot.

---

## 2.6 Phân biệt ${} và #{}

| | `${...}` | `#{...}` |
|---|---|---|
| Là gì | Placeholder thay bằng property | Biểu thức SpEL được tính toán |
| Ai xử lý | `Environment`, `PropertySourcesPlaceholderConfigurer` | Bộ tính SpEL |
| Làm được | Chỉ lấy giá trị theo key | Tính toán, gọi method, đọc bean |
| Ví dụ | `${mail.port}` | `#{mail.port * 2}` |

Khi lồng nhau như `#{'${app.features}'.split(',')}`, `${...}` được thay **trước**, sau đó SpEL mới tính. Dấu nháy đơn quanh `${app.features}` biến giá trị thành chuỗi trong SpEL.

---

## 2.7 Resource

`Resource` là abstraction của Spring cho mọi loại tài nguyên đọc được:

```java
@Component
public class SeedLoader {
    private final Resource seed;

    public SeedLoader(@Value("classpath:data/seed.json") Resource seed) {
        this.seed = seed;
    }

    public String read() throws IOException {
        try (var in = seed.getInputStream()) {
            return new String(in.readAllBytes(), StandardCharsets.UTF_8);
        }
    }
}
```

| Tiền tố | Đọc từ |
|---|---|
| `classpath:` | Classpath, gồm cả bên trong file jar |
| `file:` | Ổ đĩa |
| `https:` | URL |
| `classpath*:` | Mọi file trùng tên trong tất cả jar, dùng với `ResourcePatternResolver` |

Lưu ý: file trong jar **không có đường dẫn thật trên ổ đĩa**. `resource.getFile()` chạy được trong IDE nhưng lỗi khi đóng gói thành jar. Luôn đọc bằng `getInputStream()`.

---

## 2.8 Câu hỏi ôn tập

1. `Environment` quản lý hai thứ gì?
2. Khi nào nên dùng `Environment` thay cho `@Value`?
3. Cùng key `mail.host` có trong file, biến môi trường và `-D`. Giá trị nào thắng?
4. Biến môi trường tên gì sẽ được `@Value("${mail.host}")` đọc?
5. Phân biệt `${...}` và `#{...}`. Trong `#{'${a}'}`, phần nào được xử lý trước?
6. Vì sao không nên dùng `resource.getFile()` với file trong classpath?
