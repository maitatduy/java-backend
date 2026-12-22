# 3. Auto-configuration

## Mục lục

1. [Auto-configuration là @Configuration có điều kiện](#31-auto-configuration-là-configuration-có-điều-kiện)
2. [Các loại điều kiện](#32-các-loại-điều-kiện)
3. [Đọc báo cáo điều kiện](#33-đọc-báo-cáo-điều-kiện)
4. [Bean của bạn thắng bean mặc định](#34-bean-của-bạn-thắng-bean-mặc-định)
5. [Cái giá của việc thay cả bean](#35-cái-giá-của-việc-thay-cả-bean)
6. [Chỉnh thay vì thay](#36-chỉnh-thay-vì-thay)
7. [Loại bỏ một auto-configuration](#37-loại-bỏ-một-auto-configuration)
8. [Tự viết bean có điều kiện](#38-tự-viết-bean-có-điều-kiện)
9. [Câu hỏi ôn tập](#39-câu-hỏi-ôn-tập)

---

## 3.1 Auto-configuration là @Configuration có điều kiện

`@EnableAutoConfiguration` trong `@SpringBootApplication` đọc danh sách lớp cấu hình ghi trong file sau của `spring-boot-autoconfigure.jar`:

```text
META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
```

Mỗi dòng là một lớp như `JacksonAutoConfiguration`, `DispatcherServletAutoConfiguration`. Mỗi lớp là một `@Configuration` bình thường, chỉ khác là kèm điều kiện. Dạng rút gọn của cấu hình Jackson:

```java
@AutoConfiguration
@ConditionalOnClass(ObjectMapper.class)                 // có Jackson trong classpath
public class JacksonAutoConfiguration {

    @Bean
    @Primary
    @ConditionalOnMissingBean                           // bạn chưa tự tạo ObjectMapper
    ObjectMapper jacksonObjectMapper(Jackson2ObjectMapperBuilder builder) {
        return builder.createXmlMapper(false).build();
    }
}
```

Không có phép màu nào ở đây. Đây vẫn là `@Bean` như ở module 12, chỉ thêm `@Conditional`.

---

## 3.2 Các loại điều kiện

| Điều kiện | Đúng khi | Ví dụ |
|---|---|---|
| `@ConditionalOnClass` | Có class trong classpath | Có `DispatcherServlet` thì cấu hình Spring MVC |
| `@ConditionalOnMissingClass` | Không có class | |
| `@ConditionalOnBean` | Đã có bean loại đó | Có `DataSource` thì tạo `JdbcTemplate` |
| `@ConditionalOnMissingBean` | Chưa có bean loại đó | Bạn chưa tạo `ObjectMapper` thì Boot tạo |
| `@ConditionalOnProperty` | Thuộc tính có giá trị phù hợp | `management.endpoint.health.enabled` |
| `@ConditionalOnWebApplication` | Ứng dụng là web | Cấu hình Tomcat |
| `@ConditionalOnResource` | Có file trong classpath | |

Hai điều kiện quan trọng nhất cho người dùng:

- `@ConditionalOnClass`: **thêm starter là bật tính năng**. Thêm `spring-boot-starter-data-jpa` thì Boot thử cấu hình cơ sở dữ liệu ngay, kể cả khi bạn chưa viết dòng nào.
- `@ConditionalOnMissingBean`: **bạn luôn thắng**. Khai báo bean cùng loại thì bean mặc định lùi lại.

---

## 3.3 Đọc báo cáo điều kiện

Chạy với tham số `--debug` hoặc thuộc tính `debug=true`, Boot in **báo cáo điều kiện**, condition evaluation report:

```powershell
java -jar target/spring-boot-rest-api-1.0-SNAPSHOT.jar --debug
```

Kết quả thật, các mục lớn của báo cáo:

```text
============================
CONDITIONS EVALUATION REPORT
============================

Positive matches:          192 lớp khớp điều kiện, đã áp dụng
-----------------
Negative matches:          331 lớp không khớp, bị bỏ qua
-----------------
Exclusions:                lớp bị loại bằng cấu hình
-----------
Unconditional classes:     lớp không có điều kiện
----------------------
```

Một mục khớp, kết quả thật:

```text
   DispatcherServletAutoConfiguration matched:
      - @ConditionalOnClass found required class 'org.springframework.web.servlet.DispatcherServlet' (OnClassCondition)
      - found 'session' scope (OnWebApplicationCondition)
```

Một mục không khớp vì thiếu thư viện JDBC, kết quả thật:

```text
   DataSourceAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.jdbc.datasource.embedded.EmbeddedDatabaseType' (OnClassCondition)
```

Khi nào đọc báo cáo này:

- Một tính năng bạn tưởng đã bật nhưng không chạy: tìm tên lớp auto-configuration trong mục **Negative matches** để xem điều kiện nào sai.
- Một bean lạ xuất hiện: tìm trong **Positive matches** để biết nó đến từ đâu.

---

## 3.4 Bean của bạn thắng bean mặc định

Thí nghiệm: tự khai báo một `ObjectMapper`.

```java
@Configuration
public class MapperConfig {
    @Bean
    public ObjectMapper myMapper() {
        return new ObjectMapper();
    }
}
```

Kết quả thật, tên các bean kiểu `ObjectMapper` trong context:

| Trường hợp | Bean |
|---|---|
| Không khai báo | `[jacksonObjectMapper]` |
| Có `MapperConfig` | `[myMapper]` |

Báo cáo điều kiện ghi rõ lý do, kết quả thật:

```text
   JacksonAutoConfiguration.JacksonObjectMapperConfiguration#jacksonObjectMapper:
      Did not match:
         - @ConditionalOnMissingBean (types: com.fasterxml.jackson.databind.ObjectMapper; SearchStrategy: all)
           found beans of type 'com.fasterxml.jackson.databind.ObjectMapper' myMapper (OnBeanCondition)
```

---

## 3.5 Cái giá của việc thay cả bean

Bean `ObjectMapper` mặc định của Boot không phải `new ObjectMapper()`. Nó được dựng qua `Jackson2ObjectMapperBuilder` và đã đăng ký sẵn các module, trong đó có module cho kiểu ngày giờ Java 8. Thay bằng `new ObjectMapper()` là **mất hết** cấu hình đó.

Endpoint trả về `LocalDate`:

```java
@GetMapping("/lab00/date")
public Map<String, Object> date() {
    return Map.of("today", LocalDate.of(2026, 12, 22));
}
```

Kết quả thật:

| Trường hợp | Kết quả |
|---|---|
| Dùng bean mặc định | `200 {"today":"2026-12-22"}` |
| Dùng `new ObjectMapper()` | `500 {"timestamp":1797904306812,"status":500,...}` |

Log của trường hợp lỗi, kết quả thật:

```text
InvalidDefinitionException: Java 8 date/time type `java.time.LocalDate` not supported by default:
add Module "com.fasterxml.jackson.datatype:jackson-datatype-jsr310" to enable handling
```

Để ý cả `timestamp` trong thân lỗi cũng đổi từ chuỗi ngày giờ thành một con số: trang lỗi mặc định cũng dùng chung `ObjectMapper` mới. Chỉ thêm một bean mà ảnh hưởng tới toàn bộ ứng dụng.

---

## 3.6 Chỉnh thay vì thay

Muốn đổi một chi tiết, hãy **chỉnh** bean mặc định thay vì thay cả bean. Thứ tự ưu tiên:

1. **Thuộc tính** trong `application.properties`, nếu Boot có sẵn:

```properties
spring.jackson.serialization.indent_output=true
```

Kết quả thật, JSON được in thụt lề:

```text
{
  "today" : "2026-12-22"
}
```

2. **Customizer**, khi không có thuộc tính phù hợp. Boot gọi mọi bean customizer khi dựng bean mặc định:

```java
@Bean
public Jackson2ObjectMapperBuilderCustomizer snakeCase() {
    return b -> b.propertyNamingStrategy(PropertyNamingStrategies.SNAKE_CASE);
}
```

Kết quả thật với record `Sample(String productName, int unitPrice)` nằm trong một `Map`:

```text
{"auditBeans":0,"sample":{"product_name":"Bàn phím","unit_price":450000}}
```

Tên trường của record đổi sang `snake_case`, còn khóa của `Map` như `auditBeans` thì **giữ nguyên**, vì chiến lược đặt tên chỉ áp dụng cho thuộc tính của đối tượng.

3. **Thay cả bean**, chỉ khi thật sự cần một cấu hình khác hoàn toàn, và khi đó tự đăng ký lại những gì cần.

Mẫu này lặp lại ở nhiều nơi: `WebMvcConfigurer` cho Spring MVC, `RestClientCustomizer` cho HTTP client, `TomcatConnectorCustomizer` cho Tomcat.

---

## 3.7 Loại bỏ một auto-configuration

Khi một auto-configuration gây phiền và không cần, loại nó đi:

```java
@SpringBootApplication(exclude = ErrorMvcAutoConfiguration.class)
```

hoặc bằng thuộc tính:

```properties
spring.autoconfigure.exclude=org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration
```

Thí nghiệm loại bỏ cấu hình trang lỗi, gọi một đường dẫn không tồn tại. Kết quả thật:

| Trường hợp | Thân phản hồi 404 |
|---|---|
| Mặc định | `{"timestamp":"...","status":404,"error":"Not Found","path":"/khong-ton-tai"}` |
| Loại `ErrorMvcAutoConfiguration` | `<!doctype html><html lang="en"><head><title>HTTP Status 404 – Not Found</title>...` |

Không còn cấu hình lỗi của Boot, Tomcat tự trả trang HTML của nó. Ví dụ này cho thấy JSON lỗi mà bạn thấy hằng ngày cũng là một auto-configuration. Phần 04 sẽ thay nó bằng định dạng lỗi riêng.

Trường hợp hay gặp hơn: thêm starter JPA nhưng chưa có cơ sở dữ liệu, ứng dụng không khởi động. Cách đúng là cấu hình cơ sở dữ liệu, loại `DataSourceAutoConfiguration` chỉ là cách tạm.

---

## 3.8 Tự viết bean có điều kiện

Các annotation điều kiện dùng được trong code của bạn:

```java
@Configuration
public class AuditConfig {
    @Bean
    @ConditionalOnProperty(name = "app.audit.enabled", havingValue = "true")
    public AuditLog auditLog() {
        return new AuditLog("audit đang bật");
    }
}
```

Kết quả thật, đếm số bean `AuditLog` được tiêm vào một `List`:

| Chạy với | Số bean |
|---|---|
| Không có thuộc tính | 0 |
| `--app.audit.enabled=true` | 1 |

So với `@Profile` ở module 12: `@Profile` bật theo nhóm môi trường như `dev`, `prod`. `@ConditionalOnProperty` bật theo từng công tắc tính năng, linh hoạt hơn.

---

## 3.9 Câu hỏi ôn tập

1. Auto-configuration khác `@Configuration` bạn tự viết ở điểm nào?
2. Vì sao thêm một starter có thể làm ứng dụng không khởi động được?
3. Làm sao biết một auto-configuration có được áp dụng hay không, và nếu không thì vì sao?
4. Bạn khai báo `new ObjectMapper()` làm bean. Endpoint trả về `LocalDate` bị gì? Vì sao?
5. Ba cách đổi cấu hình Jackson theo thứ tự nên thử là gì?
6. So sánh `@Profile` và `@ConditionalOnProperty`.
