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

Đặt code của phần này trong package `com.backend.springbootrestapi.ops`. API công khai vẫn ở `/api/v1`, client thử nghiệm ở `/client`.

```text
src/main/java/com/backend/springbootrestapi/
└── ops/
    ├── theory/
    │   ├── config/
    │   │   ├── OpenApiConfig.java
    │   │   └── CorsConfig.java
    │   ├── book/
    │   │   └── BookController.java
    │   └── client/
    │       ├── BookClient.java
    │       └── ClientDemoController.java
    └── exercises/
        ├── Ex01...java
        └── Ex10BrokenOpsConfig.java

src/main/resources/
├── application.properties
├── application-dev.properties
└── application-prod.properties
```

Quy tắc đặt tên và tổ chức:

- Cấu hình hạ tầng như OpenAPI, CORS đặt trong package `config`, mỗi việc một lớp.
- Client gọi ra ngoài đặt tên theo dịch vụ được gọi: `BookClient`, `PaymentClient`.
- Thiết lập khác nhau giữa môi trường đặt trong `application-dev.properties` và `application-prod.properties`, không sửa code.

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `OpenApiConfig.java` | Ghi chú 1 | Bean `OpenAPI` với tiêu đề, phiên bản, mô tả |
| `BookController.java` | Ghi chú 1 | `@Tag`, `@Operation`, `@ApiResponse` có nội dung ProblemDetail cho lỗi |
| `BookClient.java` | Ghi chú 2 | `RestClient` từ builder, timeout, đổi 404 thành `Optional.empty()` |
| `CorsConfig.java` | Ghi chú 3 | Nguồn đọc từ thuộc tính, `exposedHeaders` cho `Location`, `ETag` |
| `application-prod.properties` | Ghi chú 4 | Tắt Swagger UI, actuator chỉ `health` và `info`, nén, `graceful` |

Gợi ý khi viết:

- Đọc danh sách nguồn CORS bằng `@Value("${app.cors.origins}") String[] origins` để mỗi môi trường một giá trị.
- Sau mỗi thay đổi annotation springdoc, mở `/v3/api-docs` và tìm đúng phần vừa sửa để kiểm tra.

---

## 5.3 Lỗi thường gặp khi chạy

| Thông báo hoặc hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `/swagger-ui.html` trả 404 | Thiếu dependency, hoặc đã tắt bằng thuộc tính | Ghi chú 1, 4 |
| Tài liệu có cả endpoint nội bộ | Chưa lọc đường dẫn | `springdoc.paths-to-match` |
| Response lỗi trong tài liệu có kiểu của response thành công | springdoc dùng kiểu trả về cho mọi mã | Khai báo `content` trong `@ApiResponse` |
| `HttpClientErrorException$NotFound` làm API của bạn trả 500 | `retrieve()` ném ngoại lệ cho 4xx | `onStatus` hoặc bắt ngoại lệ |
| Request treo rất lâu rồi mới lỗi | Không có timeout | Ghi chú 2 |
| `ResourceAccessException: ... Read timed out` | Dịch vụ kia chậm hơn timeout | Tăng timeout hợp lý hoặc xử lý lỗi |
| Trình duyệt báo lỗi CORS dù tab Network thấy 200 | Thiếu `Access-Control-Allow-Origin` | Ghi chú 3 |
| `403 Invalid CORS request` cho `OPTIONS` | Preflight bị từ chối | Thêm nguồn, phương thức, header vào cấu hình |
| Giao diện không đọc được `Location` | Thiếu `exposedHeaders` | Ghi chú 3 |
| `/actuator/env` trả 404 | Đúng, endpoint chưa được mở | Chỉ mở khi thật sự cần, và không trên môi trường thật |

---

## 5.4 Cách chạy

Chạy ứng dụng như phần 00, rồi mở `http://localhost:8080/swagger-ui.html` trong trình duyệt.

Giả lập preflight của trình duyệt:

```powershell
curl.exe -s -D - -o NUL -X OPTIONS localhost:8080/api/v1/books/1 -H "Origin: http://localhost:5173" -H "Access-Control-Request-Method: PUT"
```

Kiểm tra nén:

```powershell
curl.exe -s -o NUL -w "%{size_download}" localhost:8080/api/v1/books/big
curl.exe -s -o NUL -w "%{size_download}" -H "Accept-Encoding: gzip" localhost:8080/api/v1/books/big
```

Chạy với cấu hình môi trường thật:

```powershell
java -jar target/spring-boot-rest-api-1.0-SNAPSHOT.jar --spring.profiles.active=prod
```

---

## 5.5 Bài tập

1. **Swagger UI:** thêm springdoc vào project, mở Swagger UI và gọi thử `GET`, `POST` của API sản phẩm ở phần 05 ngay trên trang. Tải `/v3/api-docs.yaml` về và đọc cấu trúc.
2. **Mô tả đầy đủ:** thêm `@Tag`, `@Operation` với `operationId` rõ ràng, `@Parameter`, `@Schema` có `example` cho mọi endpoint và DTO của API sản phẩm. Kiểm tra trong đặc tả rằng `@NotBlank`, `@Size` đã thành `required`, `maxLength`.
3. **Lỗi trong tài liệu:** khai báo response 400, 404, 412 với `application/problem+json` và schema `ProblemDetail`. So sánh đặc tả trước và sau.
4. **Lọc và thông tin chung:** đặt `springdoc.paths-to-match=/api/**` và bean `OpenAPI` có tiêu đề, phiên bản. Đếm số đường dẫn trước và sau.
5. **BookClient:** viết `BookClient` gọi API sách, có `findById` trả `Optional<Book>` với 404 thành rỗng, và `create` trả `Book`. Service dùng `BookClient`, controller không gọi `RestClient` trực tiếp.
6. **Timeout:** cho một endpoint ngủ 5 giây. Gọi bằng client không có timeout và có `readTimeout` 2 giây, ghi lại thời gian và ngoại lệ. Đổi `ResourceAccessException` thành ProblemDetail 504 qua advice của phần 04.
7. **CORS:** không cấu hình gì, gửi preflight và `GET` đơn giản bằng `curl` với `Origin`, ghi lại kết quả. Sau đó cấu hình CORS toàn cục với nguồn đọc từ thuộc tính, lặp lại với một nguồn được phép và một nguồn không được phép.
8. **Thử bằng trình duyệt:** tạo một file HTML đơn giản gọi `fetch` tới API, mở bằng một máy chủ tĩnh ở cổng khác. Quan sát lỗi CORS trong console khi chưa cấu hình, rồi đọc được `Location` sau khi khai báo `exposedHeaders`.
9. **Môi trường thật:** viết `application-prod.properties` theo danh sách kiểm tra ở ghi chú 4. Chạy với profile `prod` và xác nhận Swagger UI trả 404, `/actuator` chỉ có `health` và `info`, response lớn có `Content-Encoding: gzip`.
10. **Tìm lỗi:** đoạn cấu hình dưới đây có đúng năm lỗi. Tìm và sửa cả năm.

```java
@Configuration
public class Ex10BrokenOpsConfig implements WebMvcConfigurer {
    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/api/**")
                .allowedOrigins("*")
                .allowedMethods("GET", "POST");
    }

    @Bean
    RestClient paymentClient() {
        return RestClient.create("https://payment.example.com");
    }
}
```

```properties
# application-prod.properties
management.endpoints.web.exposure.include=*
```

Gợi ý: nguồn CORS, phương thức và header cần cho `PUT`, `PATCH` cùng `If-Match`, header giao diện cần đọc, client và timeout, endpoint actuator được mở.

---

## 5.6 Tự kiểm tra

Sau khi hoàn thành, bạn nên tự trả lời được mà không cần xem tài liệu:

- OpenAPI, Swagger UI, springdoc là gì, và cách làm cho tài liệu sinh ra đúng với hành vi thật của API.
- Cách gọi API khác bằng `RestClient`, xử lý 4xx, và vì sao timeout là bắt buộc.
- Chính sách cùng nguồn, preflight, và cách cấu hình CORS an toàn.
- Những endpoint actuator nào được mở, vì sao nén response, tắt tài liệu và tắt máy nhẹ nhàng trên môi trường thật.
- Danh sách kiểm tra trước khi đưa một REST API ra môi trường thật.
