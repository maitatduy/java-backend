# 1. Spring Boot là gì

## Mục lục

1. [Spring thuần cần làm những gì](#11-spring-thuần-cần-làm-những-gì)
2. [Spring Boot giải quyết thế nào](#12-spring-boot-giải-quyết-thế-nào)
3. [Starter](#13-starter)
4. [Auto-configuration](#14-auto-configuration)
5. [Server nhúng](#15-server-nhúng)
6. [File jar chạy được](#16-file-jar-chạy-được)
7. [Spring Framework và Spring Boot](#17-spring-framework-và-spring-boot)
8. [Câu hỏi ôn tập](#18-câu-hỏi-ôn-tập)

---

## 1.1 Spring thuần cần làm những gì

Muốn viết một API web chỉ bằng Spring Framework như ở module 12, bạn phải tự lo:

| Việc | Cụ thể |
|---|---|
| Chọn thư viện | `spring-webmvc`, `jackson-databind`, thư viện log, servlet API, mỗi thứ một phiên bản và phải hợp nhau |
| Cấu hình MVC | `@EnableWebMvc`, khai báo `DispatcherServlet`, bộ chuyển đổi JSON |
| Server | Cài Tomcat riêng, đóng gói ứng dụng thành file `war`, chép vào thư mục `webapps` |
| Cấu hình chung | Log, cổng, mã hóa ký tự, trang lỗi |

Việc nào cũng không khó, nhưng gộp lại thì mất cả buổi trước khi viết được dòng code nghiệp vụ đầu tiên. Lỗi lệch phiên bản giữa các thư viện là chuyện thường gặp.

---

## 1.2 Spring Boot giải quyết thế nào

Spring Boot **không thay** Spring Framework. Nó là lớp nằm trên, dùng chính IoC container, chính `@Component`, `@Bean` bạn đã học, và thêm bốn thứ:

```text
┌──────────────────────── Spring Boot ────────────────────────┐
│ Starter            một phụ thuộc kéo về cả bộ thư viện hợp nhau │
│ Auto-configuration tự tạo bean mặc định dựa trên classpath     │
│ Server nhúng       Tomcat chạy bên trong ứng dụng              │
│ Cấu hình ngoài     application.properties, profile, biến môi trường │
└──────────────────────────────────────────────────────────────┘
                 ▼ dùng
┌──────────────────── Spring Framework ───────────────────────┐
│ IoC container, bean, AOP, Spring MVC, ...                    │
└──────────────────────────────────────────────────────────────┘
```

Ý tưởng chung gọi là **quy ước thay cho cấu hình**, convention over configuration: Boot chọn sẵn giá trị mặc định hợp lý cho hầu hết ứng dụng. Bạn chỉ cấu hình chỗ nào muốn khác mặc định.

---

## 1.3 Starter

**Starter** là một phụ thuộc Maven gần như rỗng, chỉ dùng để kéo về một nhóm thư viện đã được kiểm tra là chạy tốt với nhau. Khai báo đúng một dòng:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

Kết quả thật của `mvn dependency:tree`, rút gọn:

```text
+- org.springframework.boot:spring-boot-starter-web:jar:3.5.16
|  +- org.springframework.boot:spring-boot-starter:jar:3.5.16
|  |  +- org.springframework.boot:spring-boot:jar:3.5.16
|  |  +- org.springframework.boot:spring-boot-autoconfigure:jar:3.5.16
|  |  +- org.springframework.boot:spring-boot-starter-logging:jar:3.5.16
|  |  |  \- ch.qos.logback:logback-classic:jar:1.5.34
|  |  \- org.yaml:snakeyaml:jar:2.4
|  +- org.springframework.boot:spring-boot-starter-json:jar:3.5.16
|  |  +- com.fasterxml.jackson.core:jackson-databind:jar:2.21.4
|  |  +- com.fasterxml.jackson.datatype:jackson-datatype-jsr310:jar:2.21.4
|  |  \- ...
|  +- org.springframework.boot:spring-boot-starter-tomcat:jar:3.5.16
|  |  \- org.apache.tomcat.embed:tomcat-embed-core:jar:10.1.55
|  +- org.springframework:spring-web:jar:6.2.19
|  \- org.springframework:spring-webmvc:jar:6.2.19
```

Lưu ý dòng `<dependency>` ở trên **không có** `<version>`. Phiên bản do `spring-boot-starter-parent` quản lý, xem ghi chú 2.

Các starter hay dùng trong khóa học:

| Starter | Kéo về | Dùng ở module |
|---|---|---|
| `spring-boot-starter-web` | Spring MVC, Tomcat, Jackson | 13 |
| `spring-boot-starter-validation` | Hibernate Validator | 13 |
| `spring-boot-starter-test` | JUnit 5, Mockito, AssertJ, MockMvc | 13 |
| `spring-boot-starter-actuator` | Endpoint theo dõi sức khỏe ứng dụng | 13 |
| `spring-boot-starter-jdbc` | `JdbcTemplate`, HikariCP | 14 |
| `spring-boot-starter-data-jpa` | Hibernate, Spring Data JPA | 15 |
| `spring-boot-starter-security` | Spring Security | 17 |

Quy tắc đặt tên: starter chính thức là `spring-boot-starter-*`. Starter của bên thứ ba đặt tên ngược lại, ví dụ `springdoc-openapi-starter-webmvc-ui`.

---

## 1.4 Auto-configuration

Có thư viện trong classpath chưa đủ, còn phải tạo bean. **Auto-configuration** là các lớp `@Configuration` có sẵn trong `spring-boot-autoconfigure`, mỗi lớp kèm **điều kiện**:

```text
Có class DispatcherServlet trong classpath?   ─► có ─► tạo bean DispatcherServlet
Có class ObjectMapper trong classpath?        ─► có ─► bạn đã tự tạo ObjectMapper chưa?
                                                          ├─ chưa ─► tạo ObjectMapper mặc định
                                                          └─ rồi  ─► lùi lại, dùng bean của bạn
Có class DataSource của JDBC?                 ─► không ─► bỏ qua cấu hình cơ sở dữ liệu
```

Kết quả thật với dự án mẫu chỉ có starter web, validation, actuator và springdoc:

| Số liệu | Giá trị |
|---|---|
| Số bean trong context | 325 |
| Trong đó bean có class thuộc `org.springframework.boot` | 219 |
| Lớp auto-configuration khớp điều kiện | 192 |
| Lớp auto-configuration không khớp | 331 |

Bạn chỉ viết một lớp main và một controller, nhưng context có hơn ba trăm bean. Phần lớn do auto-configuration tạo. Ghi chú 3 trình bày cách đọc và điều khiển cơ chế này.

---

## 1.5 Server nhúng

Spring thuần đóng gói ứng dụng thành `war` rồi chép vào Tomcat. Spring Boot làm ngược lại: **Tomcat nằm trong ứng dụng**, là một thư viện như mọi thư viện khác.

```text
Cách cũ                              Spring Boot
┌───────── Tomcat ─────────┐         ┌────────── app.jar ──────────┐
│  webapps/                │         │  code của bạn               │
│   ├─ app1.war            │         │  Spring, Jackson, ...       │
│   └─ app2.war            │         │  tomcat-embed-core          │
└──────────────────────────┘         └─────────────────────────────┘
cài, cấu hình Tomcat riêng            java -jar app.jar
```

Kết quả thật khi khởi động, rút gọn:

```text
o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat started on port 8080 (http) with context path '/'
c.b.s.RestApiApplication                 : Started RestApiApplication in ... seconds
```

Muốn đổi sang Jetty hoặc Undertow: loại `spring-boot-starter-tomcat` khỏi starter web rồi thêm starter của server khác. Hầu hết dự án giữ Tomcat.

---

## 1.6 File jar chạy được

`mvn package` tạo ra một file jar chứa **mọi thứ**, gọi là fat jar hoặc uber jar. Kết quả thật với dự án mẫu:

| Thông tin | Giá trị |
|---|---|
| Kích thước | Khoảng 30 MB |
| Số thư viện trong `BOOT-INF/lib` | 53 |
| Code của bạn | Nằm trong `BOOT-INF/classes` |

Kết quả thật khi xem `META-INF/MANIFEST.MF`:

```text
Main-Class: org.springframework.boot.loader.launch.JarLauncher
Start-Class: com.backend.springbootrestapi.RestApiApplication
Spring-Boot-Version: 3.5.16
```

Java gọi `JarLauncher` trước. Lớp này biết cách nạp các jar lồng bên trong `BOOT-INF/lib`, rồi mới gọi lớp main của bạn ghi trong `Start-Class`. Nhờ vậy chỉ cần một lệnh:

```powershell
java -jar target/spring-boot-rest-api-1.0-SNAPSHOT.jar
```

Máy chạy chỉ cần cài Java. Không cần Maven, không cần Tomcat. Đây cũng là lý do Spring Boot hợp với Docker ở module 22.

---

## 1.7 Spring Framework và Spring Boot

| | Spring Framework | Spring Boot |
|---|---|---|
| Là gì | Framework: IoC, AOP, MVC, ... | Công cụ dựng ứng dụng trên Spring Framework |
| Chọn thư viện | Tự chọn từng thư viện và phiên bản | Starter và parent quản lý |
| Cấu hình | Tự khai báo mọi bean hạ tầng | Auto-configuration, bạn chỉ ghi đè |
| Server | Tomcat cài ngoài, file `war` | Tomcat nhúng, file `jar` |
| Cấu hình ngoài | Tự đọc file properties | `application.properties`, YAML, profile có sẵn |

Câu hỏi phỏng vấn hay gặp: "Spring Boot có phải framework mới không?" Trả lời: không, nó **dùng** Spring Framework và tự động hóa phần cấu hình. Mọi kiến thức ở module 12 vẫn đúng: bean, scope, `@Configuration`, profile, AOP.

---

## 1.8 Câu hỏi ôn tập

1. Liệt kê bốn thứ Spring Boot thêm vào Spring Framework.
2. Starter là gì? Vì sao khai báo starter không cần ghi phiên bản?
3. Auto-configuration quyết định tạo bean dựa trên những điều kiện nào? Cho ví dụ với `ObjectMapper`.
4. Server nhúng khác cách triển khai file `war` truyền thống ở điểm nào?
5. Trong fat jar, `Main-Class` và `Start-Class` khác nhau thế nào?
6. Vì sao nói mọi kiến thức về IoC ở module 12 vẫn dùng được trong Spring Boot?
