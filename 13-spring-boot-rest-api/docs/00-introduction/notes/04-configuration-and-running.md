# 4. Cấu hình và chạy ứng dụng

## Mục lục

1. [application.properties và application.yml](#41-applicationproperties-và-applicationyml)
2. [Tiếng Việt trong file properties](#42-tiếng-việt-trong-file-properties)
3. [Thứ tự ưu tiên của cấu hình](#43-thứ-tự-ưu-tiên-của-cấu-hình)
4. [Profile](#44-profile)
5. [Đọc cấu hình trong code](#45-đọc-cấu-hình-trong-code)
6. [Các cách chạy ứng dụng](#46-các-cách-chạy-ứng-dụng)
7. [Lỗi khởi động thường gặp](#47-lỗi-khởi-động-thường-gặp)
8. [Actuator](#48-actuator)
9. [Câu hỏi ôn tập](#49-câu-hỏi-ôn-tập)

---

## 4.1 application.properties và application.yml

Boot tự đọc `src/main/resources/application.properties` và `application.yml`. Hai cách viết cùng một cấu hình:

```properties
server.port=8080
spring.application.name=rest-api-lab
logging.level.org.springframework.web=DEBUG
```

```yaml
server:
  port: 8080
spring:
  application:
    name: rest-api-lab
logging:
  level:
    org.springframework.web: DEBUG
```

| | properties | YAML |
|---|---|---|
| Cú pháp | Một khóa đầy đủ mỗi dòng | Thụt lề theo cấp |
| Lỗi hay gặp | Gõ sai tên khóa | Thụt lề bằng tab, sai số khoảng trắng |
| Mã hóa ký tự | ISO-8859-1, xem mục 4.2 | UTF-8 |
| Danh sách | `app.hosts[0]=a` | Dấu `-` |

Chọn một kiểu và dùng thống nhất trong dự án. Có cả hai file thì cả hai đều được đọc, file properties thắng khi trùng khóa.

Một số thuộc tính hay dùng:

| Thuộc tính | Ý nghĩa |
|---|---|
| `server.port` | Cổng HTTP, mặc định 8080, đặt `0` để chọn cổng ngẫu nhiên |
| `server.servlet.context-path` | Tiền tố cho mọi đường dẫn, ví dụ `/api` |
| `spring.application.name` | Tên ứng dụng, hiện trong log |
| `logging.level.<package>` | Mức log cho từng package |
| `spring.profiles.active` | Profile đang bật |
| `debug` | In báo cáo điều kiện, ghi chú 3 |

---

## 4.2 Tiếng Việt trong file properties

Thí nghiệm: cùng một câu tiếng Việt đặt trong hai file, trả ra qua một endpoint để tránh ảnh hưởng của bảng mã cửa sổ dòng lệnh.

```properties
# application.properties, lưu bằng UTF-8
app.greeting=từ application.properties
```

```yaml
# application.yml
app:
  yaml-greeting: "từ application.yml"
```

Kết quả thật:

```text
> curl localhost:8080/lab00/greeting
tá»« application.properties | từ application.yml
```

Spring Boot đọc file `.properties` theo bảng mã **ISO-8859-1**, theo truyền thống của Java. File lưu bằng UTF-8 nên chữ `ừ` chiếm hai byte, bị đọc thành hai ký tự `á»`. File YAML luôn được đọc theo UTF-8 nên đúng.

Cách xử lý:

- Dùng YAML cho cấu hình có tiếng Việt.
- Hoặc viết mã Unicode trong properties: `app.greeting=từ application.properties`.
- Thông điệp cho người dùng nên đặt trong file `messages.properties` của Spring, file này có cấu hình mã hóa riêng, xem phần 03.

Lỗi này dễ bị che khuất: nếu chỉ in ra cửa sổ dòng lệnh Windows, hai lần sai bảng mã có thể triệt tiêu nhau và chữ trông vẫn đúng. Luôn kiểm tra qua HTTP.

---

## 4.3 Thứ tự ưu tiên của cấu hình

Cùng một khóa có thể được đặt ở nhiều nơi. Nguồn ở trên **thắng** nguồn ở dưới:

```text
1. Tham số dòng lệnh            --app.greeting=...
2. Biến môi trường              APP_GREETING=...
3. File profile                 application-dev.properties
4. File chung                   application.properties, application.yml
5. Giá trị mặc định trong code  @Value("${app.greeting:mặc định}")
```

Kết quả thật với khóa `app.greeting`:

| Chạy với | Giá trị nhận được |
|---|---|
| Chỉ có file | `từ application.properties`, bị lỗi mã hóa như mục 4.2 |
| Thêm biến môi trường `APP_GREETING=env-value` | `env-value` |
| Thêm cả `--app.greeting=cmd-value` | `cmd-value` |

Tên biến môi trường theo quy tắc **relaxed binding**: chữ hoa, dấu chấm và gạch ngang thành gạch dưới. `app.greeting` thành `APP_GREETING`, `spring.datasource.url` thành `SPRING_DATASOURCE_URL`.

Đây là cách triển khai một file jar lên nhiều môi trường: file trong jar chứa giá trị mặc định, môi trường thật ghi đè bằng biến môi trường. Mật khẩu **không bao giờ** nằm trong file cấu hình đưa lên Git.

---

## 4.4 Profile

File `application-{profile}.properties` chỉ được đọc khi profile đó bật:

```properties
# application-dev.properties
app.greeting=từ application-dev.properties
server.port=8081
```

Bật bằng `--spring.profiles.active=dev` hoặc biến môi trường `SPRING_PROFILES_ACTIVE=dev`. Kết quả thật:

```text
Tomcat started on port 8081 (http) with context path '/'
[LAB] profiles = [lab00, dev]
```

Bean có `@Profile("dev")` cũng chỉ được tạo khi profile `dev` bật, giống module 12. Cách dùng phổ biến:

| Profile | Dùng cho |
|---|---|
| Không có | Giá trị mặc định chung |
| `dev` | Máy lập trình: log chi tiết, cơ sở dữ liệu cục bộ |
| `test` | Chạy test tự động |
| `prod` | Môi trường thật, giá trị nhạy cảm lấy từ biến môi trường |

---

## 4.5 Đọc cấu hình trong code

Một giá trị lẻ dùng `@Value`, có giá trị mặc định sau dấu hai chấm:

```java
@Value("${app.greeting:mặc định trong code}")
private String greeting;
```

Một nhóm giá trị nên gom vào một record với `@ConfigurationProperties`:

```java
@ConfigurationProperties(prefix = "app.shop")
public record ShopProperties(String name, int maxPageSize, Duration cacheTtl) {}

@SpringBootApplication
@ConfigurationPropertiesScan
public class RestApiApplication { ... }
```

```yaml
app:
  shop:
    name: "Cửa hàng mẫu"
    max-page-size: 100
    cache-ttl: 5m
```

| | `@Value` | `@ConfigurationProperties` |
|---|---|---|
| Phù hợp | Một hai giá trị | Một nhóm giá trị liên quan |
| Kiểm tra kiểu | Lúc tiêm | Lúc khởi động, sai kiểu là dừng ngay |
| Tên linh hoạt | Phải ghi đúng tên | `max-page-size`, `maxPageSize`, `MAX_PAGE_SIZE` đều được |
| Kiểm tra giá trị | Không | Thêm `@Validated` và `@Min`, `@NotBlank` |

---

## 4.6 Các cách chạy ứng dụng

| Cách | Lệnh | Dùng khi |
|---|---|---|
| IntelliJ | Nút chạy cạnh `main` | Lập trình hằng ngày |
| Plugin Maven | `mvn spring-boot:run` | Không có IDE |
| File jar | `mvn package` rồi `java -jar target/*.jar` | Gần với môi trường thật nhất |

Truyền tham số khi chạy jar:

```powershell
java -jar target/spring-boot-rest-api-1.0-SNAPSHOT.jar --server.port=9090 --spring.profiles.active=dev
```

Với `mvn spring-boot:run`, tham số đi qua thuộc tính riêng:

```powershell
mvn spring-boot:run "-Dspring-boot.run.arguments=--server.port=9090"
```

---

## 4.7 Lỗi khởi động thường gặp

**Trùng cổng.** Chạy ứng dụng thứ hai khi ứng dụng thứ nhất vẫn chạy. Kết quả thật:

```text
***************************
APPLICATION FAILED TO START
***************************

Description:

Web server failed to start. Port 8080 was already in use.

Action:

Identify and stop the process that's listening on port 8080 or configure this application to listen on another port.
```

Thường do quên tắt lần chạy trước trong IDE. Tìm tiến trình đang giữ cổng trên Windows:

```powershell
netstat -ano | findstr :8080
```

Các lỗi khác:

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `Failed to configure a DataSource: 'url' attribute is not specified` | Có starter JPA hoặc JDBC nhưng chưa cấu hình cơ sở dữ liệu | Cấu hình `spring.datasource.url` |
| Endpoint trả 404 dù code đúng | Controller nằm ngoài package của lớp main | Ghi chú 2, mục 2.6 |
| `Could not resolve placeholder 'app.x'` | `@Value` trỏ tới khóa không tồn tại, không có giá trị mặc định | Thêm khóa hoặc thêm `:mặc định` |
| Chữ tiếng Việt bị lỗi | Đọc từ file properties | Mục 4.2 |
| `no main manifest attribute` | Thiếu `spring-boot-maven-plugin` | Ghi chú 2 |

Khi khởi động thất bại, đọc từ khối `APPLICATION FAILED TO START` trở xuống. Boot cố tình viết phần `Description` và `Action` cho người đọc.

---

## 4.8 Actuator

Starter `spring-boot-starter-actuator` thêm các endpoint để theo dõi ứng dụng đang chạy. Kết quả thật:

```text
> curl localhost:8080/actuator/health
{"status":"UP"}

> curl localhost:8080/actuator
{"_links":{"self":{...},"health":{"href":"http://localhost:8080/actuator/health",...},"health-path":{...}}}

> curl -o /dev/null -w "%{http_code}" localhost:8080/actuator/beans
404
```

Mặc định chỉ `health` được mở qua HTTP. Các endpoint khác như `beans`, `env`, `configprops` có thể lộ thông tin nhạy cảm nên phải bật rõ ràng:

```properties
management.endpoints.web.exposure.include=health,info,beans
```

Chỉ mở `beans`, `env` trên máy lập trình. Trên môi trường thật, `health` được hệ thống giám sát và cân bằng tải gọi định kỳ để biết ứng dụng còn sống. Module 22 và 23 dùng lại endpoint này.

---

## 4.9 Câu hỏi ôn tập

1. Vì sao chữ tiếng Việt trong `application.properties` bị lỗi còn trong `application.yml` thì không? Có những cách xử lý nào?
2. Sắp xếp theo thứ tự ưu tiên: biến môi trường, file chung, tham số dòng lệnh, file profile.
3. Biến môi trường nào ghi đè được khóa `spring.datasource.password`?
4. Khi nào dùng `@ConfigurationProperties` thay cho `@Value`?
5. Gặp thông báo `Port 8080 was already in use` thì làm gì?
6. Vì sao actuator không mở endpoint `env` qua HTTP theo mặc định?
