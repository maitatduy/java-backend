# 1. Cấu hình bên ngoài

## Mục lục

1. [Vì sao tách cấu hình khỏi code](#11-vì-sao-tách-cấu-hình-khỏi-code)
2. [File properties](#12-file-properties)
3. [@PropertySource](#13-propertysource)
4. [@Value](#14-value)
5. [Khi thiếu key](#15-khi-thiếu-key)
6. [Tiêm vào constructor](#16-tiêm-vào-constructor)
7. [Gom cấu hình vào một class](#17-gom-cấu-hình-vào-một-class)
8. [Bí mật không để trong code](#18-bí-mật-không-để-trong-code)
9. [Câu hỏi ôn tập](#19-câu-hỏi-ôn-tập)

---

## 1.1 Vì sao tách cấu hình khỏi code

```java
public class MailClient {
    private final String host = "smtp.gmail.com";
    private final int port = 587;
    private final String password = "abc123";
}
```

Cấu hình viết thẳng vào code gây ra:

- **Phải build lại** mỗi khi đổi một con số.
- **Không chạy được nhiều môi trường:** máy dev, server test, production cần host khác nhau.
- **Lộ bí mật:** mật khẩu bị đẩy lên Git, ai đọc được repo đều thấy.

Nguyên tắc của **Twelve-Factor App**: cùng một bản build chạy ở mọi môi trường, chỉ khác cấu hình truyền từ bên ngoài.

---

## 1.2 File properties

Đặt trong `src/main/resources/app.properties`:

```properties
# Ứng dụng
app.name=Shop
app.page-size=20
app.features=search,cart,review

# Mail
mail.host=smtp.gmail.com
mail.port=587
mail.timeout=PT5S
```

- Mỗi dòng là một cặp `key=value`.
- Dòng bắt đầu bằng `#` là chú thích.
- Key thường đặt theo dạng chấm phân cấp, chữ thường, nối bằng gạch ngang.
- Mọi giá trị đều là chuỗi, Spring chuyển sang kiểu đích khi tiêm.

Từ Java 9, file `.properties` được đọc bằng UTF-8 khi dùng `ResourceBundle`, nhưng `@PropertySource` mặc định đọc theo ISO-8859-1. Có tiếng Việt thì khai báo `encoding = "UTF-8"`.

---

## 1.3 @PropertySource

Spring Framework **không tự nạp** file properties nào. Phải chỉ định:

```java
@Configuration
@PropertySource(value = "classpath:app.properties", encoding = "UTF-8")
public class AppConfig { }
```

| Cách viết | Ý nghĩa |
|---|---|
| `"classpath:app.properties"` | Tìm trong classpath, tức `src/main/resources` |
| `"file:/etc/shop/app.properties"` | Đường dẫn trên ổ đĩa |
| `ignoreResourceNotFound = true` | Không có file thì bỏ qua thay vì báo lỗi |
| Nhiều `@PropertySource` | Nạp nhiều file, file khai báo sau ghi đè key trùng |

Spring Boot khác: nó tự nạp `application.properties` và `application.yml` mà không cần annotation.

---

## 1.4 @Value

```java
@Component
public class MailClient {
    @Value("${mail.host}")
    private String host;

    @Value("${mail.port}")
    private int port;                          // chuỗi "587" thành int

    @Value("${mail.timeout}")
    private Duration timeout;                  // "PT5S" thành Duration, cần ConversionService

    @Value("${app.features}")
    private List<String> features;             // tách theo dấu phẩy, cần ConversionService
}
```

| Cú pháp | Ý nghĩa |
|---|---|
| `${key}` | Giá trị của key |
| `${key:mặc định}` | Dùng giá trị mặc định nếu thiếu key |
| `${key:}` | Mặc định là chuỗi rỗng |
| `${a.${b}}` | Lồng nhau, `${b}` được thay trước |
| `#{...}` | Biểu thức SpEL, ghi chú 2 |

Khả năng chuyển kiểu phụ thuộc vào việc context có bean tên `conversionService` hay không:

| Kiểu đích | Không có `conversionService` | Có `conversionService` |
|---|---|---|
| Số, `boolean`, `enum`, `String[]`, `Resource` | Được | Được |
| `List<String>` từ `a,b,c` | Ra danh sách **một phần tử** `"a,b,c"` | Tách thành ba phần tử |
| `Duration` | Lỗi `no matching editors or conversion strategy found` | Được với dạng ISO như `PT5S` |

Kết quả trên đã chạy thử với Spring 6.2. Để có đầy đủ khả năng chuyển kiểu, khai báo thêm bean:

```java
@Bean
static ConversionService conversionService() {
    return new DefaultFormattingConversionService();
}
```

Nếu không muốn thêm bean, có hai cách vẫn tách được danh sách: khai báo kiểu `String[]` thay cho `List<String>`, hoặc dùng SpEL `@Value("#{'${app.features}'.split(',')}")`, ghi chú 2.

Tên method phải đúng là `conversionService`, Spring tìm bean theo tên này. Dạng ngắn như `5s`, `10m` cho `Duration` là tính năng của Spring Boot, Spring Framework thuần chỉ hiểu dạng ISO.

Chuỗi không chuyển được, ví dụ `port=abc`, gây `TypeMismatchException` lúc khởi động.

---

## 1.5 Khi thiếu key

Đây là điểm hay gây bất ngờ. Kết quả phụ thuộc vào việc có bean `PropertySourcesPlaceholderConfigurer` hay không:

| Tình huống | Kết quả khi thiếu key |
|---|---|
| Không có `PropertySourcesPlaceholderConfigurer` | Tiêm nguyên chuỗi `"${app.missing}"`, không báo lỗi |
| Có `PropertySourcesPlaceholderConfigurer` | `IllegalArgumentException: Could not resolve placeholder 'app.missing'` lúc khởi động |
| Có giá trị mặc định `${app.missing:x}` | Tiêm `"x"` |

Trường hợp đầu nguy hiểm vì lỗi bị giấu đi. Khai báo bean này để Spring kiểm tra nghiêm ngặt:

```java
@Bean
static PropertySourcesPlaceholderConfigurer placeholderConfigurer() {
    return new PropertySourcesPlaceholderConfigurer();
}
```

Nhớ `static`, như đã học ở phần 03: đây là `BeanFactoryPostProcessor`. Spring Boot đã khai báo sẵn bean này.

---

## 1.6 Tiêm vào constructor

`@Value` trên field có cùng nhược điểm với field injection. Đặt nó lên tham số constructor:

```java
@Component
public class MailClient {
    private final String host;
    private final int port;

    public MailClient(@Value("${mail.host}") String host,
                      @Value("${mail.port:587}") int port) {
        this.host = host;
        this.port = port;
    }
}
```

Field được `final`, và test có thể tạo `new MailClient("localhost", 2525)` mà không cần file properties.

---

## 1.7 Gom cấu hình vào một class

Khi một nhóm có nhiều key, viết `@Value` ở khắp nơi sẽ rối. Gom lại thành một bean:

```java
@Component
public class MailProperties {
    private final String host;
    private final int port;
    private final Duration timeout;

    public MailProperties(@Value("${mail.host}") String host,
                          @Value("${mail.port}") int port,
                          @Value("${mail.timeout:PT10S}") Duration timeout) {
        this.host = host;
        this.port = port;
        this.timeout = timeout;
    }
    // getter
}
```

Các bean khác tiêm `MailProperties` thay vì từng `@Value`. Spring Boot có cách gọn hơn là `@ConfigurationProperties(prefix = "mail")` gán tự động theo tên field, sẽ học ở module Spring Boot.

---

## 1.8 Bí mật không để trong code

Mật khẩu, khóa API, chuỗi kết nối database **không bao giờ** được đưa lên Git:

```properties
# app.properties, được commit
db.url=jdbc:mysql://localhost:3306/shop
db.password=${DB_PASSWORD}
```

Giá trị thật truyền qua biến môi trường:

```powershell
$env:DB_PASSWORD = "matkhau-that"
java -jar shop.jar
```

Các cách quản lý bí mật theo mức độ:

| Môi trường | Cách thường dùng |
|---|---|
| Máy cá nhân | File `app-local.properties` có trong `.gitignore`, hoặc biến môi trường |
| Server | Biến môi trường do hệ thống triển khai đặt |
| Production lớn | Kho bí mật như HashiCorp Vault, AWS Secrets Manager |

Lỡ commit bí mật lên Git thì xóa file là không đủ, vì lịch sử vẫn còn. Phải **đổi ngay** mật khẩu hoặc khóa đó.

---

## 1.9 Câu hỏi ôn tập

1. Nêu ba vấn đề khi viết cấu hình thẳng vào code.
2. Spring Framework có tự nạp `application.properties` không?
3. Viết `@Value` lấy `app.page-size`, mặc định là 10 nếu thiếu.
4. Thiếu key mà không có `PropertySourcesPlaceholderConfigurer` thì chuyện gì xảy ra?
5. Vì sao nên đặt `@Value` trên tham số constructor thay vì field?
6. Lỡ đẩy mật khẩu lên Git thì phải làm gì?
