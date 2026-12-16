# 3. Profile

## Mục lục

1. [Profile là gì](#31-profile-là-gì)
2. [@Profile](#32-profile)
3. [Bật profile](#33-bật-profile)
4. [Biểu thức profile](#34-biểu-thức-profile)
5. [Profile mặc định](#35-profile-mặc-định)
6. [File properties theo profile](#36-file-properties-theo-profile)
7. [Kiểm tra profile trong code](#37-kiểm-tra-profile-trong-code)
8. [Thiết kế với profile](#38-thiết-kế-với-profile)
9. [Câu hỏi ôn tập](#39-câu-hỏi-ôn-tập)

---

## 3.1 Profile là gì

**Profile** là tên đặt cho một nhóm bean. Nhóm đó chỉ được tạo khi profile được bật.

Bài toán điển hình: cùng một ứng dụng, mỗi môi trường cần cài đặt khác nhau.

| Bean | `dev` | `prod` |
|---|---|---|
| `DataSource` | H2 trong bộ nhớ | MySQL thật |
| `EmailSender` | In ra console | Gửi SMTP thật |
| `Cache` | Tắt | Redis |

Code nghiệp vụ chỉ phụ thuộc interface `EmailSender`, không biết và không cần biết đang chạy môi trường nào.

Tên profile do bạn tự đặt. Các tên phổ biến: `dev`, `test`, `staging`, `prod`, `local`.

---

## 3.2 @Profile

Đặt trên class `@Component`:

```java
@Component
@Profile("dev")
public class ConsoleEmailSender implements EmailSender {
    public void send(String to, String body) {
        System.out.println("Gửi tới " + to + ": " + body);
    }
}

@Component
@Profile("prod")
public class SmtpEmailSender implements EmailSender { ... }
```

Trên class cấu hình, áp dụng cho mọi `@Bean` bên trong:

```java
@Configuration
@Profile("dev")
public class DevConfig {
    @Bean DataSource dataSource() { /* H2 */ }
}

@Configuration
@Profile("prod")
public class ProdConfig {
    @Bean DataSource dataSource() { /* MySQL */ }
}
```

Hoặc trên từng method `@Bean`:

```java
@Bean @Profile("dev")
EmailSender consoleSender() { return new ConsoleEmailSender(); }
```

Hai class cùng khai báo bean kiểu `DataSource`, nhưng mỗi lần chạy chỉ một class được bật, nên không có xung đột.

---

## 3.3 Bật profile

**Bằng code**, phải đặt **trước** `refresh`:

```java
var ctx = new AnnotationConfigApplicationContext();
ctx.getEnvironment().setActiveProfiles("dev");
ctx.register(AppConfig.class);
ctx.refresh();
```

Nếu dùng constructor `new AnnotationConfigApplicationContext(AppConfig.class)`, context đã refresh xong ngay trong constructor, đặt profile sau đó là quá muộn.

**Bằng property `spring.profiles.active`**, không cần sửa code:

```powershell
java "-Dspring.profiles.active=dev" -jar shop.jar
```

```powershell
$env:SPRING_PROFILES_ACTIVE = "prod"
java -jar shop.jar
```

Bật nhiều profile cùng lúc, ngăn cách bằng dấu phẩy: `-Dspring.profiles.active=prod,metrics`.

Trong IntelliJ, đặt `-Dspring.profiles.active=dev` ở ô VM options của cấu hình chạy.

---

## 3.4 Biểu thức profile

| Viết | Bean được tạo khi |
|---|---|
| `@Profile("dev")` | Bật `dev` |
| `@Profile("!prod")` | Không bật `prod` |
| `@Profile({"dev", "test"})` | Bật `dev` hoặc `test` |
| `@Profile("dev \| test")` | Bật `dev` hoặc `test` |
| `@Profile("prod & cloud")` | Bật cả `prod` và `cloud` |
| `@Profile("prod & !cloud")` | Bật `prod` nhưng không bật `cloud` |

Khi trộn `&` và `|` phải dùng ngoặc tròn trong chuỗi, ví dụ `"prod & (us | eu)"`.

`@Profile("!prod")` rất hữu ích cho bean chỉ dùng khi phát triển, như bean tạo dữ liệu giả: chắc chắn không bao giờ chạy trên production.

**Bean không có `@Profile` luôn được tạo**, bất kể profile nào đang bật.

---

## 3.5 Profile mặc định

Khi **không bật profile nào**, Spring coi như profile `default` đang bật:

```java
@Component
@Profile("default")
public class InMemoryCache implements Cache { }
```

Bean này chỉ được tạo khi chạy mà không chỉ định profile. Bật bất kỳ profile nào, kể cả `dev`, thì `default` không còn được tính.

Có thể đổi tên profile mặc định bằng `spring.profiles.default=dev`, khi đó không bật gì thì `dev` được dùng. Cách này tiện cho máy cá nhân, nhưng production phải luôn bật profile tường minh.

---

## 3.6 File properties theo profile

Spring Framework **không tự nạp** file theo profile. Có thể tự ghép tên file bằng placeholder:

```java
@Configuration
@PropertySource("classpath:app.properties")
@PropertySource("classpath:app-${spring.profiles.active:dev}.properties")
public class AppConfig { }
```

```text
src/main/resources/
├── app.properties        giá trị chung
├── app-dev.properties    ghi đè cho dev
└── app-prod.properties   ghi đè cho prod
```

Placeholder trong `@PropertySource` chỉ đọc được từ các nguồn đã có sẵn, như system property và biến môi trường. Nó **không** đọc được profile bật bằng `setActiveProfiles` trong code.

Spring Boot làm việc này tự động: bật profile `dev` thì `application-dev.properties` được nạp và ghi đè `application.properties`.

---

## 3.7 Kiểm tra profile trong code

```java
env.getActiveProfiles();                         // ["dev"]
env.getDefaultProfiles();                        // ["default"]
env.acceptsProfiles(Profiles.of("dev"));         // true
env.acceptsProfiles(Profiles.of("prod | test")); // false
```

Có thể dùng để in ra lúc khởi động, giúp xác nhận đang chạy đúng môi trường. Nhưng hạn chế viết `if` theo profile trong code nghiệp vụ:

```java
// không nên
if (env.acceptsProfiles(Profiles.of("prod"))) sendSmtp(); else printConsole();
```

Thay vào đó, tách thành hai bean có `@Profile` như ở mục 3.2.

---

## 3.8 Thiết kế với profile

- **Profile chọn cài đặt, properties chọn giá trị.** Cùng một class `MySqlDataSource` ở staging và prod thì không cần hai profile bean, chỉ cần hai file properties khác URL.
- **Đừng tạo quá nhiều profile.** Mỗi profile thêm vào là một tổ hợp cần kiểm thử.
- **Test nên dùng profile riêng** `test`, để bean thật như gửi email không bao giờ chạy trong test.
- **Production không dựa vào profile mặc định.** Luôn bật tường minh để tránh chạy nhầm cấu hình dev.

---

## 3.9 Câu hỏi ôn tập

1. Profile giải quyết bài toán gì?
2. `@Profile` đặt được ở những vị trí nào?
3. Vì sao `setActiveProfiles` phải gọi trước `refresh`?
4. Viết `@Profile` cho bean chỉ chạy khi bật `prod` mà không bật `cloud`.
5. Bean không có `@Profile` được tạo khi nào?
6. Profile `default` được bật khi nào?
7. Khi nào nên dùng profile, khi nào chỉ cần đổi properties?
