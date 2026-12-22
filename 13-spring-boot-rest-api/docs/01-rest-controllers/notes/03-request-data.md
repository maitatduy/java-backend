# 3. Lấy dữ liệu từ request

## Mục lục

1. [Bốn nguồn dữ liệu](#31-bốn-nguồn-dữ-liệu)
2. [@PathVariable](#32-pathvariable)
3. [@RequestParam](#33-requestparam)
4. [Tham số dạng danh sách](#34-tham-số-dạng-danh-sách)
5. [@RequestHeader](#35-requestheader)
6. [@RequestBody](#36-requestbody)
7. [Thân request hỏng](#37-thân-request-hỏng)
8. [Trường thừa và trường thiếu](#38-trường-thừa-và-trường-thiếu)
9. [Bảng lỗi khi đọc request](#39-bảng-lỗi-khi-đọc-request)
10. [Câu hỏi ôn tập](#310-câu-hỏi-ôn-tập)

---

## 3.1 Bốn nguồn dữ liệu

```text
POST /rest/products/7/reviews?notify=true HTTP/1.1
          └────────┬──────────┘ └───┬────┘
             @PathVariable     @RequestParam
X-Request-Id: abc-123          ◄── @RequestHeader
Content-Type: application/json

{"stars":5,"text":"Tốt"}        ◄── @RequestBody
```

| Nguồn | Dùng cho |
|---|---|
| Đường dẫn | Định danh tài nguyên: id |
| Chuỗi truy vấn | Lọc, sắp xếp, phân trang, tùy chọn |
| Header | Thông tin kỹ thuật: xác thực, mã theo dõi, ngôn ngữ |
| Thân | Dữ liệu của tài nguyên khi tạo hoặc sửa |

---

## 3.2 @PathVariable

```java
@GetMapping("/{id}")
public ResponseEntity<Product> get(@PathVariable long id) { ... }
```

- Tên biến trong `{id}` trùng tên tham số thì không cần ghi `@PathVariable("id")`. Điều này cần cờ biên dịch `-parameters`, đã được `spring-boot-starter-parent` bật sẵn.
- Spring tự đổi chuỗi sang kiểu của tham số: `long`, `UUID`, `LocalDate`, enum.

Gửi chữ cho tham số kiểu `long`. Kết quả thật:

```text
> curl -i localhost:8080/rest/products/abc
HTTP/1.1 400
{"timestamp":"...","status":400,"error":"Bad Request","path":"/rest/products/abc"}
```

Log phía server, kết quả thật:

```text
Resolved [MethodArgumentTypeMismatchException: Method parameter 'id': Failed to convert value of type
'java.lang.String' to required type 'long'; For input string: "abc"]
```

Thân response mặc định **không** nói lý do. Lý do chỉ có trong log. Phần 04 sẽ trả lý do này về cho client.

---

## 3.3 @RequestParam

```java
@GetMapping
public List<Product> list(@RequestParam(required = false) String category,
                          @RequestParam(defaultValue = "0") long minPrice) { ... }
```

| Cách khai báo | Thiếu tham số thì |
|---|---|
| `@RequestParam String q` | 400, vì mặc định `required = true` |
| `@RequestParam(required = false) String category` | `null` |
| `@RequestParam(defaultValue = "0") long minPrice` | `0`, và tự thành không bắt buộc |
| `@RequestParam Optional<String> category` | `Optional.empty()` |

Kết quả thật:

```text
> curl "localhost:8080/rest/products?category=audio"
[{"id":2,"name":"Tai nghe","price":750000,"category":"audio"}]

> curl "localhost:8080/rest/products?minPrice=500000"
[{"id":2,"name":"Tai nghe",...},{"id":3,"name":"Màn hình",...}]

> curl -i localhost:8080/rest/products/search
HTTP/1.1 400
```

Log của lần gọi cuối, kết quả thật:

```text
Resolved [MissingServletRequestParameterException: Required request parameter 'q' for method parameter type String is not present]
```

Cạm bẫy: khai báo `@RequestParam(required = false) long page` với kiểu nguyên thủy `long`. Kết quả thật khi gọi không kèm `page`:

```text
> curl -i localhost:8080/rest/trap
HTTP/1.1 500

ERROR ... IllegalStateException: Optional long parameter 'page' is present but cannot be translated
into a null value due to being declared as a primitive type.
```

Lỗi là **500**, không phải 400: Spring coi đây là lỗi lập trình của server, vì không gán được `null` vào `long`. Gọi kèm `?page=3` thì chạy bình thường, nên lỗi dễ lọt qua khi chỉ thử trường hợp đẹp. Dùng `Long`, `Optional` hoặc `defaultValue`.

---

## 3.4 Tham số dạng danh sách

```java
@GetMapping("/by-ids")
public List<Product> byIds(@RequestParam List<Long> ids) { ... }
```

Hai cách gửi đều được. Kết quả thật:

```text
> curl "localhost:8080/rest/products/by-ids?ids=1,3"
[{"id":1,...},{"id":3,...}]

> curl "localhost:8080/rest/products/by-ids?ids=1&ids=2"
[{"id":1,...},{"id":2,...}]
```

Cần cả bộ tham số mà không biết trước tên, khai báo `@RequestParam Map<String, String> all`.

---

## 3.5 @RequestHeader

```java
@GetMapping("/whoami")
public Map<String, String> whoami(@RequestHeader("User-Agent") String ua,
                                  @RequestHeader(value = "X-Request-Id", required = false) String rid) { ... }
```

Kết quả thật:

```text
> curl -H "X-Request-Id: abc-123" localhost:8080/rest/products/whoami
{"userAgent":"curl/8.22.0","requestId":"abc-123"}
```

Tên header không phân biệt chữ hoa chữ thường. Header có dấu gạch ngang nên phải ghi tên rõ ràng, vì tên tham số Java không chứa được dấu `-`.

---

## 3.6 @RequestBody

```java
public record CreateProduct(String name, long price, String category) {}

@PostMapping
public ResponseEntity<Product> create(@RequestBody CreateProduct body) { ... }
```

Jackson đọc thân JSON và tạo record. Kết quả thật, gửi thân từ file `body-create.json`:

```text
> curl -i -X POST localhost:8080/rest/products -H "Content-Type: application/json" --data-binary @body-create.json
HTTP/1.1 201
Location: http://localhost:8080/rest/products/4
Content-Type: application/json

{"id":4,"name":"Chuột không dây","price":250000,"category":"accessory"}
```

- Mỗi method chỉ có **một** `@RequestBody`, vì thân request chỉ đọc được một lần.
- `@RequestBody` không có trên `GET`. Dữ liệu lọc của `GET` đi qua `@RequestParam`.
- Record là lựa chọn tốt cho thân request: gọn, bất biến, Jackson hỗ trợ sẵn.

Cạm bẫy trên Windows: gõ thẳng JSON có dấu trong lệnh, ví dụ `-d '{"name":"Chuột"}'`, cửa sổ dòng lệnh có thể gửi chữ theo bảng mã của Windows thay vì UTF-8. Kết quả thật khi gửi `"Bàn phím cơ"` theo cách đó:

```text
HTTP/1.1 400
Resolved [HttpMessageNotReadableException: JSON parse error: Invalid UTF-8 middle byte 0x6e]
```

Lỗi ở cách gửi, không phải ở server. Lưu thân vào file UTF-8 và gửi bằng `--data-binary @file.json`, hoặc dùng Postman, file `.http` của IntelliJ.

---

## 3.7 Thân request hỏng

Kết quả thật cho từng trường hợp:

| Gửi | Mã | Log phía server |
|---|---|---|
| Không có thân | 400 | `Required request body is missing` |
| JSON bị cắt: `{"name":"Chuột",` | 400 | `JSON parse error: Unexpected end-of-input within/between Object entries` |
| Chữ cho trường số: `"price":"rẻ"` | 400 | `Cannot deserialize value of type long from String` |
| `Content-Type: text/plain` | 415 | `Content-Type 'text/plain;charset=UTF-8' is not supported` |

Response 415 kèm header cho biết server nhận được kiểu nào, kết quả thật:

```text
HTTP/1.1 415
Accept: application/json, application/yaml, application/*+json
```

Quên header `Content-Type: application/json` khi gọi bằng `curl -d` là nguyên nhân hay gặp nhất của 415, vì `curl -d` mặc định gửi kiểu `application/x-www-form-urlencoded`.

---

## 3.8 Trường thừa và trường thiếu

Kết quả thật:

```text
> curl -X POST ... -d '{"name":"Loa","price":990000,"color":"đen"}'
HTTP/1.1 201
{"id":5,"name":"Loa","price":990000,"category":null}

> curl -X POST ... -d '{"name":"Loa"}'
HTTP/1.1 201
{"id":6,"name":"Loa","price":0,"category":null}
```

- **Trường thừa** `color` bị bỏ qua lặng lẽ. Spring Boot tắt `FAIL_ON_UNKNOWN_PROPERTIES` của Jackson để client cũ và mới cùng dùng được API. Hệ quả: client gõ sai tên trường, ví dụ `"prise"`, cũng không bị báo lỗi.
- **Trường thiếu** nhận giá trị mặc định của Java: `null` cho đối tượng, `0` cho `long`. Một sản phẩm giá 0 đồng đã được tạo thành công.

Cả hai đều là lỗ hổng dữ liệu. Phần 03 dùng Bean Validation để chặn chúng. Muốn phân biệt "không gửi" với "gửi 0", dùng kiểu bọc `Long` thay vì `long`.

---

## 3.9 Bảng lỗi khi đọc request

| Exception trong log | Mã | Nguyên nhân |
|---|---|---|
| `MethodArgumentTypeMismatchException` | 400 | Tham số đường dẫn hoặc truy vấn sai kiểu |
| `MissingServletRequestParameterException` | 400 | Thiếu `@RequestParam` bắt buộc |
| `MissingRequestHeaderException` | 400 | Thiếu `@RequestHeader` bắt buộc, kết quả thật: `Required request header 'X-Tenant' for method parameter type String is not present` |
| `HttpMessageNotReadableException` | 400 | Thân thiếu, JSON hỏng, sai kiểu trường |
| `HttpMediaTypeNotSupportedException` | 415 | `Content-Type` không đọc được |
| `HttpRequestMethodNotSupportedException` | 405 | Sai phương thức |
| `HttpMediaTypeNotAcceptableException` | 406 | `Accept` không đáp ứng được |
| `NoResourceFoundException` | 404 | Không có đường dẫn nào khớp |

Spring ghi các lỗi này ở mức `WARN` với chữ `Resolved`, nghĩa là đã xử lý xong và trả về mã phù hợp. Gặp 400 mà không rõ lý do, việc đầu tiên là đọc dòng `Resolved` trong log. Riêng 404 do không có đường dẫn khớp thì không được ghi ở mức `WARN`, để log không bị ngập bởi các lần dò đường dẫn ngẫu nhiên.

Ngoài bảng trên, lỗi do code của server như `IllegalStateException` ở mục 3.3 hay `NullPointerException` cho ra 500 và được ghi ở mức `ERROR` kèm stack trace.

---

## 3.10 Câu hỏi ôn tập

1. Bốn nguồn dữ liệu của request là gì? Mỗi nguồn hợp cho loại dữ liệu nào?
2. Khai báo `@RequestParam(required = false) long page` có vấn đề gì?
3. Hai cách gửi một danh sách id qua chuỗi truy vấn là gì?
4. Vì sao một method không thể có hai `@RequestBody`?
5. Gửi `{"name":"Loa","color":"đen"}` vào record `CreateProduct` thì nhận được gì? Có những lỗ hổng nào?
6. Gọi API bằng `curl -d '{...}'` mà nhận 415. Nguyên nhân thường gặp nhất?
7. Server trả 400 không kèm lý do. Tìm lý do ở đâu?
