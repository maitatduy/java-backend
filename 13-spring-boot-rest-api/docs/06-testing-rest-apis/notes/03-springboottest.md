# 3. @SpringBootTest và máy chủ thật

## Mục lục

1. [@SpringBootTest](#31-springboottest)
2. [Cổng ngẫu nhiên](#32-cổng-ngẫu-nhiên)
3. [TestRestTemplate](#33-testresttemplate)
4. [Lỗi không làm TestRestTemplate ném ngoại lệ](#34-lỗi-không-làm-testresttemplate-ném-ngoại-lệ)
5. [RestClient ném ngoại lệ](#35-restclient-ném-ngoại-lệ)
6. [MockMvc trong @SpringBootTest](#36-mockmvc-trong-springboottest)
7. [Trạng thái dùng chung giữa các test](#37-trạng-thái-dùng-chung-giữa-các-test)
8. [Câu hỏi ôn tập](#38-câu-hỏi-ôn-tập)

---

## 3.1 @SpringBootTest

`@SpringBootTest` dựng **toàn bộ** ứng dụng như khi chạy thật: mọi bean, mọi cấu hình. Kết quả thật ở ghi chú 1: 349 bean so với 115 của `@WebMvcTest`.

| Thuộc tính `webEnvironment` | Máy chủ |
|---|---|
| `MOCK`, mặc định | Không có máy chủ thật, dùng MockMvc |
| `RANDOM_PORT` | Tomcat thật trên một cổng trống ngẫu nhiên |
| `DEFINED_PORT` | Tomcat thật trên cổng trong cấu hình, mặc định 8080 |
| `NONE` | Không có phần web |

Dùng khi muốn kiểm tra các tầng phối hợp với nhau: controller gọi service thật, service gọi repository thật.

---

## 3.2 Cổng ngẫu nhiên

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
class TestedControllerIT {
    @LocalServerPort int port;
    @Autowired TestRestTemplate rest;
    ...
}
```

Kết quả thật qua hai lần chạy: `PORT=52604`, rồi `PORT=52664`. Mỗi lần một cổng khác.

Vì sao không dùng 8080: ứng dụng có thể đang chạy ở 8080 trên máy lập trình, hoặc hai bộ test chạy song song trên máy CI. Cổng cố định là va chạm.

Hậu tố `IT`, integration test, là quy ước để phân biệt với test lát cắt. Theo tài liệu Maven, plugin Failsafe chạy riêng các lớp `*IT` ở pha `verify`, còn Surefire chạy các lớp `*Test` ở pha `test`. Ví dụ của khóa học chạy tất cả bằng Surefire cho đơn giản.

---

## 3.3 TestRestTemplate

`TestRestTemplate` là một HTTP client thật, Spring Boot tự cấu hình địa chỉ gốc trỏ vào cổng ngẫu nhiên:

```java
@Test
void createThenGet() {
    ResponseEntity<Map> created = rest.postForEntity("/t/products",
            Map.of("name", "Màn hình", "price", 3000000), Map.class);
    assertThat(created.getStatusCode()).isEqualTo(HttpStatus.CREATED);
    assertThat(created.getHeaders().getLocation().toString())
            .startsWith("http://localhost:" + port + "/t/products/");

    ResponseEntity<Map> got = rest.getForEntity(created.getHeaders().getLocation(), Map.class);
    assertThat(got.getBody()).containsEntry("name", "Màn hình");
}
```

Kết quả thật: qua, với `LOCATION=http://localhost:52604/t/products/1`.

Khác với MockMvc:

- Request đi qua **mạng thật**, qua Tomcat, qua mọi filter.
- Service là bean thật, dữ liệu thật được lưu. Test tạo rồi đọc lại, kiểm tra cả luồng.
- Kiểm tra bằng AssertJ `assertThat`, vì không có `andExpect`.

---

## 3.4 Lỗi không làm TestRestTemplate ném ngoại lệ

```java
@Test
void missingWithTestRestTemplateDoesNotThrow() {
    ResponseEntity<String> r = rest.getForEntity("/t/products/999", String.class);
    assertThat(r.getStatusCode().value()).isEqualTo(404);
}
```

Kết quả thật, thân nhận được:

```json
{"type":"about:blank","title":"Not Found","status":404,"detail":"Không tìm thấy sản phẩm 999",
 "instance":"/t/products/999","code":"PRODUCT_NOT_FOUND"}
```

`TestRestTemplate` được thiết kế cho test: response 4xx và 5xx được trả về bình thường để bạn kiểm tra, không ném ngoại lệ.

---

## 3.5 RestClient ném ngoại lệ

Cùng request bằng `RestClient`, client HTTP của Spring Framework 6.1 mà phần 07 sẽ dùng:

```java
RestClient client = RestClient.create("http://localhost:" + port);
client.get().uri("/t/products/999").retrieve().body(String.class);
```

Kết quả thật:

```text
RESTCLIENT EX=NotFound: 404 Not Found: "{"type":"about:blank","title":"Not Found","status":404,...}"
```

`retrieve()` ném `HttpClientErrorException.NotFound` cho 4xx. Đúng cho code chạy thật, nơi 404 thường là lỗi cần xử lý, nhưng trong test thì phải bắt ngoại lệ hoặc dùng `onStatus` để kiểm tra.

| Client | 4xx, 5xx | Hợp với |
|---|---|---|
| `TestRestTemplate` | Trả về bình thường | Test |
| `RestClient` với `retrieve()` | Ném ngoại lệ | Code thật, phần 07 |

Theo tài liệu Spring Boot, từ bản 3.4 có thể dùng `MockMvcTester` hoặc `WebTestClient` thay cho `TestRestTemplate`, và Spring Boot 4 bổ sung `RestTestClient`.

---

## 3.6 MockMvc trong @SpringBootTest

Muốn nạp toàn bộ ứng dụng nhưng không cần Tomcat thật:

```java
@SpringBootTest
@AutoConfigureMockMvc
class FullContextMockMvcTest {
    @Autowired MockMvc mvc;
}
```

Service thật, repository thật, nhưng request vẫn đi qua MockMvc. Viết test giống ghi chú 2, không cần mock.

---

## 3.7 Trạng thái dùng chung giữa các test

Nhìn lại kết quả thật: `LOCATION=.../t/products/1`. Sản phẩm đầu tiên có id 1 vì `createThenGet` là test duy nhất tạo dữ liệu. Nhưng `ProductService` là singleton, `ConcurrentHashMap` của nó sống suốt context, và context được **dùng lại** giữa các lớp test như ghi chú 4 cho thấy.

Hệ quả:

- Test tạo dữ liệu làm thay đổi kết quả của test khác: một test đếm `GET /t/products` có 0 phần tử sẽ đúng hay sai tùy thứ tự chạy.
- Đừng viết test dựa vào id cụ thể như `/t/products/1`. Dùng id từ `Location` như `createThenGet`.

Với cơ sở dữ liệu ở module 15, các cách phổ biến: xóa dữ liệu trong `@BeforeEach`, mỗi test tự tạo dữ liệu nó cần, hoặc theo tài liệu Spring, đánh dấu test `@Transactional` để tự hoàn tác sau mỗi test khi dùng MockMvc. Với `RANDOM_PORT`, request chạy trên luồng khác của Tomcat nên `@Transactional` trên test **không** hoàn tác được.

---

## 3.8 Câu hỏi ôn tập

1. Bốn giá trị của `webEnvironment` là gì?
2. Vì sao dùng cổng ngẫu nhiên thay vì 8080?
3. `TestRestTemplate` khác MockMvc ở những điểm nào?
4. Gọi một đường dẫn trả 404, `TestRestTemplate` và `RestClient` phản ứng khác nhau thế nào?
5. Vì sao test không nên dùng id cố định như `/t/products/1`?
6. Vì sao `@Transactional` trên test không hoàn tác được dữ liệu khi dùng `RANDOM_PORT`?
