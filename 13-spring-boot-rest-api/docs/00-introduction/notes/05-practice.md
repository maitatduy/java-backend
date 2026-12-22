# 5. Thực hành

## Mục lục

1. [Cấu trúc code gợi ý](#51-cấu-trúc-code-gợi-ý)
2. [Nội dung từng file](#52-nội-dung-từng-file)
3. [Lỗi thường gặp khi chạy](#53-lỗi-thường-gặp-khi-chạy)
4. [Cách chạy](#54-cách-chạy)
5. [Bài tập](#55-bài-tập)
6. [Tự kiểm tra](#56-tự-kiểm-tra)

---

## 5.1 Cấu trúc code gợi ý

Cả module 13 dùng **một** ứng dụng Spring Boot duy nhất trong thư mục `13-spring-boot-rest-api`, với lớp main ở package gốc `com.backend.springbootrestapi`. Mỗi phần là một package con, nhờ vậy mọi controller đều được quét. Mỗi phần chia hai package:

- `theory` chứa code gõ lại lý thuyết.
- `exercises` chứa lời giải bài tập ở mục 5.5.

```text
13-spring-boot-rest-api/
├── pom.xml
└── src/main/
    ├── java/com/backend/springbootrestapi/
    │   ├── RestApiApplication.java
    │   └── introduction/
    │       ├── theory/
    │       │   ├── HelloController.java
    │       │   ├── StartupReport.java
    │       │   ├── GreetingController.java
    │       │   ├── ShopProperties.java
    │       │   └── FeatureConfig.java
    │       └── exercises/
    │           ├── Ex01HealthController.java
    │           ├── ...
    │           └── Ex10BrokenStartup.java
    └── resources/
        ├── application.yml
        └── application-dev.yml
```

Quy tắc đặt tên và tổ chức:

- Đường dẫn của mỗi phần có tiền tố riêng để không trùng nhau: phần này dùng `/intro/...`, phần 01 dùng `/rest/...`.
- File bài tập bắt đầu bằng `Ex01` tới `Ex10` theo đúng số bài.
- Bean chỉ dùng cho một thí nghiệm thì gắn `@Profile` hoặc `@ConditionalOnProperty` để không ảnh hưởng các phần khác.

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `RestApiApplication.java` | Ghi chú 2 | `@SpringBootApplication`, `@ConfigurationPropertiesScan` |
| `HelloController.java` | Ghi chú 2 | `GET /intro/hello` trả về chuỗi tiếng Việt |
| `StartupReport.java` | Ghi chú 1, 3 | `CommandLineRunner` in số bean, tên bean `ObjectMapper`, profile đang bật |
| `GreetingController.java` | Ghi chú 4 | `@Value` có giá trị mặc định, trả về qua HTTP để kiểm tra mã hóa |
| `ShopProperties.java` | Ghi chú 4 | Record `@ConfigurationProperties` với `String`, `int`, `Duration` |
| `FeatureConfig.java` | Ghi chú 3 | Bean `@ConditionalOnProperty` và một `Jackson2ObjectMapperBuilderCustomizer` |
| `application.yml` | Ghi chú 4 | Tên ứng dụng, nhóm `app.shop`, câu tiếng Việt |
| `application-dev.yml` | Ghi chú 4 | Cổng 8081, mức log DEBUG cho `org.springframework.web` |

Gợi ý khi viết:

- In mọi dòng thí nghiệm với tiền tố `[LAB]` để lọc log bằng `findstr` hoặc `grep`.
- Muốn thấy chữ tiếng Việt đúng trong cửa sổ dòng lệnh Windows khi chạy bằng Java 17, thêm tùy chọn JVM `-Dsun.stdout.encoding=UTF-8`. Kiểm tra chắc chắn nhất vẫn là qua HTTP.

---

## 5.3 Lỗi thường gặp khi chạy

| Thông báo hoặc hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `Port 8080 was already in use` | Lần chạy trước chưa tắt | Tắt nó, hoặc đổi `server.port` |
| 404 cho endpoint vừa viết | Lớp nằm ngoài package gốc, hoặc thiếu `@RestController` | Ghi chú 2 |
| `no main manifest attribute, in ...jar` | Thiếu `spring-boot-maven-plugin` | Thêm plugin vào `pom.xml` |
| `Could not resolve placeholder` | `@Value` trỏ tới khóa không có | Thêm khóa hoặc giá trị mặc định |
| `Failed to bind properties under 'app.shop.max-page-size'` | Giá trị không đổi được sang kiểu của record, ví dụ chữ cho `int` | Sửa giá trị trong file cấu hình |
| Chữ `á»` thay cho chữ có dấu | Tiếng Việt trong file `.properties` | Chuyển sang YAML hoặc dùng mã `\u` |
| `java.time.LocalDate not supported by default` | Tự tạo `new ObjectMapper()` làm bean | Dùng thuộc tính `spring.jackson.*` hoặc customizer |

---

## 5.4 Cách chạy

Chạy trong IntelliJ bằng nút cạnh method `main`, hoặc bằng Maven từ thư mục `13-spring-boot-rest-api`:

```powershell
mvn spring-boot:run
```

Đóng gói và chạy file jar, bật profile `dev`:

```powershell
mvn -q package -DskipTests
java -jar target/spring-boot-rest-api-1.0-SNAPSHOT.jar --spring.profiles.active=dev
```

Gọi thử bằng `curl`. Trên PowerShell 5.1, `curl` là bí danh của `Invoke-WebRequest`, nên gõ `curl.exe` để dùng đúng chương trình curl:

```powershell
curl.exe -i localhost:8080/intro/hello
```

---

## 5.5 Bài tập

1. **Endpoint sức khỏe tự viết:** viết `GET /intro/ping` trả về chuỗi `pong` và thời điểm hiện tại. So sánh với `/actuator/health`.
2. **Đếm bean:** viết `CommandLineRunner` in tổng số bean, số bean thuộc `org.springframework.boot`, và năm tên bean đầu tiên theo thứ tự chữ cái. Sau đó bỏ starter actuator và chạy lại, ghi lại số bean giảm bao nhiêu.
3. **Báo cáo điều kiện:** chạy với `--debug`, tìm trong báo cáo ba lớp auto-configuration khớp và ba lớp không khớp. Với mỗi lớp không khớp, ghi lại điều kiện nào sai.
4. **Package sai chỗ:** tạo controller ở package `com.backend.other`, xác nhận nhận 404. Sửa bằng cách chuyển package. Thử thêm cách `scanBasePackages` và giải thích vì sao không nên dùng mặc định.
5. **Thay và chỉnh ObjectMapper:** tạo bean `new ObjectMapper()` dưới `@Profile("raw-mapper")`, gọi endpoint trả `LocalDate` và ghi lại lỗi. Sau đó bỏ bean đó, dùng `spring.jackson.serialization.indent_output=true` và một customizer để đạt kết quả mong muốn mà không mất module ngày giờ.
6. **Thứ tự ưu tiên:** đặt khóa `app.greeting` ở cả năm nguồn trong mục 4.3 của ghi chú 4, rồi bỏ dần từng nguồn từ trên xuống. Ghi lại giá trị nhận được ở mỗi bước.
7. **Tiếng Việt trong cấu hình:** đặt cùng một câu có dấu trong file properties và YAML, trả ra qua HTTP. Sửa file properties bằng mã `\u`.
8. **ConfigurationProperties:** viết `ShopProperties` với `name`, `maxPageSize`, `cacheTtl`. Thêm `@Validated` và `@Min(1) @Max(500)` cho `maxPageSize`. Cố ý đặt `maxPageSize: 0` và `maxPageSize: abc`, ghi lại thông báo lỗi của hai trường hợp.
9. **Profile và cổng:** tạo profile `dev` chạy cổng 8081 và profile `prod` chạy cổng 8080 với mức log `WARN`. Chạy hai bản cùng lúc với hai profile khác nhau.
10. **Tìm lỗi:** một ứng dụng nhỏ chạy riêng, với lớp main và file cấu hình riêng `ex10.properties`, nạp bằng tham số `--spring.config.name=ex10`. Nó có đúng năm lỗi khiến ứng dụng không khởi động được hoặc endpoint không trả về câu chào đúng. Tìm và sửa cả năm.

```java
// File 1
package com.backend.broken;

@SpringBootApplication
public class Ex10BrokenStartup {
    public static void main(String[] args) {
        SpringApplication.run(Ex10BrokenStartup.class, args);
    }
}
```

```java
// File 2
package com.backend.springbootrestapi.introduction.exercises;

@Controller
public class WelcomeController {
    @Value("${app.shop.welcom}")
    private String welcome;

    @GetMapping("/intro/welcome")
    public String welcome() {
        return welcome;
    }
}
```

```properties
# ex10.properties, lưu bằng UTF-8
server.port=80 80
app.shop.welcome=Chào mừng tới cửa hàng
```

Gợi ý: vị trí package, loại controller, tên khóa, giá trị cổng, bảng mã của file. Sửa xong một lỗi thì chạy lại để lộ ra lỗi tiếp theo.

---

## 5.6 Tự kiểm tra

Sau khi hoàn thành, bạn nên tự trả lời được mà không cần xem tài liệu:

- Spring Boot thêm gì vào Spring Framework, và vì sao không phải là framework mới.
- Starter, parent và `spring-boot-maven-plugin` mỗi thứ lo việc gì.
- Auto-configuration quyết định tạo bean thế nào, cách đọc báo cáo điều kiện, và vì sao nên chỉnh thay vì thay bean mặc định.
- Thứ tự ưu tiên của các nguồn cấu hình, cách dùng profile, và cái bẫy mã hóa của file properties.
- Đọc được khối `APPLICATION FAILED TO START` và sửa được các lỗi khởi động thường gặp.
