# 2. Controller và mapping

## Mục lục

1. [@RestController và @Controller](#21-restcontroller-và-controller)
2. [@RequestMapping ở mức class](#22-requestmapping-ở-mức-class)
3. [Mapping theo phương thức](#23-mapping-theo-phương-thức)
4. [Đường dẫn cố định và biến đường dẫn](#24-đường-dẫn-cố-định-và-biến-đường-dẫn)
5. [Dấu gạch chéo ở cuối](#25-dấu-gạch-chéo-ở-cuối)
6. [Sai phương thức: 405](#26-sai-phương-thức-405)
7. [HEAD và OPTIONS có sẵn](#27-head-và-options-có-sẵn)
8. [Sai kiểu dữ liệu muốn nhận: 406](#28-sai-kiểu-dữ-liệu-muốn-nhận-406)
9. [Câu hỏi ôn tập](#29-câu-hỏi-ôn-tập)

---

## 2.1 @RestController và @Controller

```java
@RestController = @Controller + @ResponseBody trên mọi method
```

- `@Controller`: giá trị trả về là **tên view**, Spring đi tìm một trang HTML để hiển thị. Dùng cho ứng dụng web trả trang, module 16.
- `@ResponseBody`: giá trị trả về **là thân response**, được chuyển thành JSON hoặc chuỗi.
- `@RestController`: gộp hai thứ trên, dùng cho API.

Thí nghiệm: cùng trả về `"hello"`.

```java
@Controller
public class PageController {
    @GetMapping("/rest/plain-controller")
    public String hello() { return "hello"; }              // tên view

    @GetMapping("/rest/plain-controller-body")
    @ResponseBody
    public String helloBody() { return "hello"; }          // thân response
}
```

Kết quả thật:

```text
> curl -i localhost:8080/rest/plain-controller
HTTP/1.1 404
{"timestamp":"...","status":404,"error":"Not Found","path":"/rest/plain-controller"}

> curl -i localhost:8080/rest/plain-controller-body
HTTP/1.1 200
Content-Type: text/plain;charset=UTF-8
Content-Length: 5

hello
```

Method thứ nhất **có chạy**, nhưng Spring hiểu `"hello"` là tên một trang, đi tìm trang `hello`, không thấy và trả 404. Gặp 404 khó hiểu ở một endpoint mà bạn chắc chắn có, hãy kiểm tra annotation của class trước tiên.

---

## 2.2 @RequestMapping ở mức class

Đặt tiền tố chung một lần cho cả controller:

```java
@RestController
@RequestMapping("/rest/products")
public class ProductController {

    @GetMapping              // GET  /rest/products
    public List<Product> list() { ... }

    @GetMapping("/{id}")     // GET  /rest/products/{id}
    public ResponseEntity<Product> get(@PathVariable long id) { ... }

    @PostMapping             // POST /rest/products
    public ResponseEntity<Product> create(@RequestBody CreateProduct body) { ... }
}
```

Một controller thường ứng với **một loại tài nguyên**.

---

## 2.3 Mapping theo phương thức

| Annotation | Tương đương |
|---|---|
| `@GetMapping("/x")` | `@RequestMapping(path = "/x", method = GET)` |
| `@PostMapping` | `method = POST` |
| `@PutMapping` | `method = PUT` |
| `@PatchMapping` | `method = PATCH` |
| `@DeleteMapping` | `method = DELETE` |

Các thuộc tính hay dùng của mapping:

| Thuộc tính | Ví dụ | Ý nghĩa |
|---|---|---|
| `path` hoặc `value` | `"/{id}"` | Đường dẫn, có thể nhiều: `{"/a", "/b"}` |
| `params` | `params = "export"` | Chỉ khớp khi có tham số `export` |
| `headers` | `headers = "X-Api-Version=2"` | Chỉ khớp khi có header này |
| `consumes` | `MediaType.APPLICATION_JSON_VALUE` | Chỉ nhận thân kiểu này |
| `produces` | `MediaType.APPLICATION_JSON_VALUE` | Chỉ trả kiểu này |

Hai method có cùng đường dẫn và phương thức mà không phân biệt được bằng các thuộc tính trên thì ứng dụng **không khởi động**, với lỗi `Ambiguous mapping`.

---

## 2.4 Đường dẫn cố định và biến đường dẫn

Controller có cả `/{id}` và `/whoami`, `/search`, `/by-ids`. Gọi `/rest/products/whoami` thì khớp method nào? Kết quả thật:

```text
> curl -H "X-Request-Id: abc-123" localhost:8080/rest/products/whoami
HTTP/1.1 200
{"userAgent":"curl/8.22.0","requestId":"abc-123"}
```

Spring chọn mẫu **cụ thể hơn**: đường dẫn cố định thắng biến đường dẫn. Nhờ vậy không có lỗi `abc` không phải số. Thứ tự khai báo method trong class không quan trọng.

Một số mẫu đường dẫn:

| Mẫu | Khớp |
|---|---|
| `/products/{id}` | `/products/2` |
| `/products/{id:\\d+}` | Chỉ khi `id` là chữ số |
| `/files/{*path}` | `/files/a/b/c`, `path` là `/a/b/c` |
| `/products/*` | Một đoạn bất kỳ |

---

## 2.5 Dấu gạch chéo ở cuối

Kết quả thật:

```text
> curl -i localhost:8080/rest/products/2
HTTP/1.1 200

> curl -i localhost:8080/rest/products/2/
HTTP/1.1 404
{"timestamp":"...","status":404,"error":"Not Found","path":"/rest/products/2/"}
```

Từ Spring Framework 6, `/products/2/` và `/products/2` là **hai đường dẫn khác nhau**. Các bản Spring Boot 2 cũ coi chúng là một. Khi nâng cấp dự án cũ, client nào gửi kèm dấu `/` ở cuối sẽ bắt đầu nhận 404. Cách xử lý đúng là sửa client, không phải nới lỏng server.

---

## 2.6 Sai phương thức: 405

Đường dẫn `/rest/products/{id}` có `GET`, `PUT`, `DELETE` nhưng không có `PATCH`. Kết quả thật:

```text
> curl -i -X PATCH localhost:8080/rest/products/1
HTTP/1.1 405
Allow: DELETE, PUT, GET
{"timestamp":"...","status":405,"error":"Method Not Allowed","path":"/rest/products/1"}
```

Log phía server, kết quả thật:

```text
WARN ... Resolved [org.springframework.web.HttpRequestMethodNotSupportedException: Request method 'PATCH' is not supported]
```

Header `Allow` cho client biết những phương thức được hỗ trợ. Phân biệt:

- **404**: không có đường dẫn nào khớp.
- **405**: đường dẫn khớp, phương thức không khớp.

---

## 2.7 HEAD và OPTIONS có sẵn

Bạn không cần viết gì, Spring tự xử lý. Kết quả thật:

```text
> curl -i -X OPTIONS localhost:8080/rest/products/1
HTTP/1.1 200
Allow: DELETE,PUT,GET,HEAD,OPTIONS
Content-Length: 0

> curl -I localhost:8080/rest/products/1
HTTP/1.1 200
Content-Type: application/json
```

- `HEAD` chạy đúng method `GET` nhưng bỏ phần thân.
- `OPTIONS` liệt kê các phương thức. Trình duyệt dùng `OPTIONS` để hỏi trước khi gọi API từ một trang web khác tên miền, gọi là CORS, xem phần 07.

---

## 2.8 Sai kiểu dữ liệu muốn nhận: 406

Client yêu cầu XML trong khi ứng dụng chỉ có Jackson cho JSON. Kết quả thật:

```text
> curl -i -H "Accept: application/xml" localhost:8080/rest/products/1
HTTP/1.1 406
Accept: application/json, application/*+json, application/yaml
Content-Length: 0
```

Không có converter nào tạo được XML nên Spring trả 406, kèm danh sách kiểu nó tạo được. Kiểu `application/yaml` có mặt vì springdoc ở phần 07 kéo theo thư viện YAML của Jackson.

---

## 2.9 Câu hỏi ôn tập

1. `@RestController` khác `@Controller` thế nào? Dùng nhầm `@Controller` cho API thì nhận được gì?
2. Controller có `/{id}` và `/search`. Gọi `/search` thì method nào chạy? Thứ tự khai báo có ảnh hưởng không?
3. Gọi `/products/2/` trên Spring Boot 3 nhận được gì? Khác Spring Boot 2 thế nào?
4. Phân biệt 404 và 405. Header nào đi kèm 405?
5. Vì sao bạn không cần viết method cho `HEAD` và `OPTIONS`?
6. Khi nào gặp 406?
