# 2. RestClient

## Mục lục

1. [Khi server là client](#21-khi-server-là-client)
2. [Ba client của Spring](#22-ba-client-của-spring)
3. [Tạo RestClient](#23-tạo-restclient)
4. [GET và POST](#24-get-và-post)
5. [Lỗi 4xx thành ngoại lệ](#25-lỗi-4xx-thành-ngoại-lệ)
6. [onStatus và exchange](#26-onstatus-và-exchange)
7. [Timeout](#27-timeout)
8. [Đặt client ở đâu](#28-đặt-client-ở-đâu)
9. [Câu hỏi ôn tập](#29-câu-hỏi-ôn-tập)

---

## 2.1 Khi server là client

Ứng dụng của bạn thường phải gọi API khác: cổng thanh toán, dịch vụ gửi email, API tỉnh thành, hay một service khác trong hệ thống microservice ở module 26. Lúc đó ứng dụng Spring Boot đóng vai **client**.

---

## 2.2 Ba client của Spring

| Client | Kiểu | Trạng thái |
|---|---|---|
| `RestTemplate` | Đồng bộ, API dạng method `getForObject` | Có từ Spring 3, theo tài liệu Spring 7 thì chuyển sang chế độ duy trì |
| `WebClient` | Bất đồng bộ, phản ứng, cần WebFlux | Dùng cho ứng dụng reactive |
| `RestClient` | Đồng bộ, API dạng chuỗi gọi liên tiếp | Có từ Spring 6.1, lựa chọn mặc định cho ứng dụng servlet |

Ghi chú này dùng `RestClient`. Phần 06 đã gặp nó trong test.

---

## 2.3 Tạo RestClient

Spring Boot tự cấu hình một bean `RestClient.Builder`, đã gắn sẵn bộ chuyển đổi Jackson với cùng cấu hình như phần 02. Tiêm builder rồi tạo client:

```java
@RestController
@RequestMapping("/client")
public class ClientController {
    private final RestClient client;

    public ClientController(RestClient.Builder builder) {
        this.client = builder.baseUrl("http://localhost:8080/api/v1/books").build();
    }
}
```

Dùng builder của Spring Boot thay vì `RestClient.create()`: nó mang theo cấu hình Jackson, và theo tài liệu Spring Boot là cả các thiết lập đo lường và theo dõi request của Micrometer.

Ví dụ gọi chính API sách trong cùng ứng dụng cho dễ thử. Trong thực tế `baseUrl` là địa chỉ của một dịch vụ khác, đặt trong `application.properties`.

---

## 2.4 GET và POST

```java
Book b = client.get().uri("/{id}", id).retrieve().body(Book.class);
```

Kết quả thật: `{"id":1,"title":"Lập trình Java","price":150000}`.

```java
ResponseEntity<Book> res = client.post()
        .body(Map.of("title", "Spring Boot", "price", 200000))
        .retrieve()
        .toEntity(Book.class);
```

Kết quả thật: `{"status":201,"body":{"id":2,"title":"Spring Boot","price":200000}}`.

| Method | Trả về |
|---|---|
| `.body(Book.class)` | Chỉ thân, đã đọc thành đối tượng |
| `.toEntity(Book.class)` | `ResponseEntity`: mã, header, thân |
| `.toBodilessEntity()` | Mã và header, bỏ thân |

`uri("/{id}", id)` tự mã hóa giá trị. Đừng ghép chuỗi `"/" + id` khi giá trị đến từ người dùng.

---

## 2.5 Lỗi 4xx thành ngoại lệ

Gọi một cuốn sách không tồn tại. Kết quả thật:

```text
error   : org.springframework.web.client.HttpClientErrorException$NotFound
message : 404 Not Found: [no body]
```

`retrieve()` ném ngoại lệ cho mọi mã 4xx và 5xx:

| Mã | Ngoại lệ |
|---|---|
| 4xx | `HttpClientErrorException`, có lớp con như `NotFound`, `BadRequest` |
| 5xx | `HttpServerErrorException` |
| Không kết nối được, hết thời gian | `ResourceAccessException` |

Nếu không bắt, ngoại lệ thoát khỏi controller của bạn và client của **bạn** nhận 500. Lỗi 404 từ dịch vụ bên ngoài thường cần được đổi thành một lỗi có nghĩa trong API của bạn, qua advice ở phần 04.

---

## 2.6 onStatus và exchange

Khi 404 là chuyện bình thường, ví dụ kiểm tra một mã giảm giá có tồn tại không:

```java
Book b = client.get().uri("/{id}", id).retrieve()
        .onStatus(s -> s.value() == 404, (req, res) -> {})   // không ném gì
        .body(Book.class);
```

Kết quả thật: `{"present":false}`, thân rỗng nên `body` trả `null`.

Muốn tự xử lý mọi thứ, dùng `exchange`:

```java
var info = client.get().uri("/{id}", id).exchange((req, res) ->
        Map.of("status", res.getStatusCode().value(),
               "contentType", String.valueOf(res.getHeaders().getContentType())));
```

Kết quả thật: `{"status":404,"contentType":"null"}`. `exchange` không ném ngoại lệ theo mã trạng thái, bạn đọc mã và thân tùy ý.

---

## 2.7 Timeout

Endpoint `/slow` ngủ 3 giây. Kết quả thật:

| Client | Kết quả | Thời gian |
|---|---|---|
| Builder mặc định | `"chậm"` | 3056 ms |
| `readTimeout` 1 giây | `ResourceAccessException: I/O error on GET request ...: Read timed out` | 1214 ms |

```java
SimpleClientHttpRequestFactory f = new SimpleClientHttpRequestFactory();
f.setConnectTimeout(Duration.ofSeconds(1));
f.setReadTimeout(Duration.ofSeconds(1));
RestClient fastClient = RestClient.builder().baseUrl("...").requestFactory(f).build();
```

Client mặc định đã chờ trọn 3 giây. Nếu dịch vụ kia treo hẳn, luồng xử lý request của bạn bị giữ mãi. Đủ nhiều request như vậy, toàn bộ luồng của Tomcat bị chiếm và ứng dụng **ngừng phục vụ**, dù chính nó không có lỗi gì. Một dịch vụ chậm kéo sập dịch vụ gọi nó.

Luôn đặt timeout cho mọi lời gọi ra ngoài:

| Timeout | Ý nghĩa |
|---|---|
| Connect | Chờ mở kết nối tới máy chủ |
| Read | Chờ dữ liệu sau khi đã kết nối |

Theo tài liệu Spring Boot 3.4 trở lên, có thể đặt chung bằng thuộc tính `spring.http.client.connect-timeout` và `spring.http.client.read-timeout` cho builder tự cấu hình. Ví dụ ở đây đặt bằng code nên chắc chắn có hiệu lực.

Thử lại khi lỗi, ngắt mạch khi dịch vụ kia hỏng liên tục là các chủ đề của module 26.

---

## 2.8 Đặt client ở đâu

Không gọi `RestClient` trực tiếp trong controller. Bọc nó trong một lớp riêng:

```java
@Component
public class PaymentClient {
    private final RestClient client;
    public PaymentClient(RestClient.Builder b, @Value("${payment.base-url}") String url) {
        this.client = b.baseUrl(url).build();
    }
    public PaymentResult charge(ChargeRequest r) { ... }
}
```

- Service gọi `paymentClient.charge(...)`, không biết gì về HTTP.
- Test của service mock `PaymentClient` bằng Mockito, như phần 06.
- Theo tài liệu Spring, có thể khai báo client bằng interface với `@HttpExchange` và để Spring sinh phần cài đặt.

---

## 2.9 Câu hỏi ôn tập

1. So sánh `RestTemplate`, `WebClient` và `RestClient`.
2. Vì sao nên tạo client từ `RestClient.Builder` của Spring Boot?
3. `body`, `toEntity`, `toBodilessEntity` khác nhau thế nào?
4. Gọi một tài nguyên không tồn tại bằng `retrieve()` thì sao? Làm sao để 404 không ném ngoại lệ?
5. Vì sao thiếu timeout có thể làm sập chính ứng dụng của bạn?
6. Vì sao nên bọc `RestClient` trong một lớp riêng?
