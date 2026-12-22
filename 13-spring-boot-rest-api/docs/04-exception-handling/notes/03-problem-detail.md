# 3. ProblemDetail

## Mục lục

1. [RFC 9457](#31-rfc-9457)
2. [Bật bằng một thuộc tính](#32-bật-bằng-một-thuộc-tính)
3. [Những gì thuộc tính chưa làm](#33-những-gì-thuộc-tính-chưa-làm)
4. [ResponseEntityExceptionHandler](#34-responseentityexceptionhandler)
5. [Trả ProblemDetail cho ngoại lệ của bạn](#35-trả-problemdetail-cho-ngoại-lệ-của-bạn)
6. [Thêm danh sách lỗi validation](#36-thêm-danh-sách-lỗi-validation)
7. [Lưới an toàn và bẫy @ResponseStatus](#37-lưới-an-toàn-và-bẫy-responsestatus)
8. [ErrorResponseException](#38-errorresponseexception)
9. [Câu hỏi ôn tập](#39-câu-hỏi-ôn-tập)

---

## 3.1 RFC 9457

Mỗi nhóm tự nghĩ ra một định dạng lỗi như `ApiError` ở ghi chú 2: người dùng `message`, người dùng `error`, người dùng `msg`. RFC 9457, bản kế nhiệm RFC 7807, chuẩn hóa định dạng này với kiểu nội dung `application/problem+json`:

| Trường | Ý nghĩa |
|---|---|
| `type` | URI định danh **loại** lỗi. Mặc định `about:blank`, nghĩa là không có gì thêm ngoài mã trạng thái |
| `title` | Tóm tắt ngắn của loại lỗi, giống nhau cho mọi lần xảy ra |
| `status` | Mã trạng thái HTTP |
| `detail` | Giải thích cho **lần** xảy ra này |
| `instance` | URI của lần xảy ra, Spring điền đường dẫn của request |

Chuẩn cho phép thêm trường tùy ý, gọi là extension member, như `code` hay `errors`.

Spring Framework 6 có lớp `ProblemDetail` mô tả định dạng này, và mọi ngoại lệ chuẩn của Spring MVC đều biết tự tạo `ProblemDetail` của mình.

---

## 3.2 Bật bằng một thuộc tính

```properties
spring.mvc.problemdetails.enabled=true
```

Kết quả thật, cùng loạt request ở ghi chú 1:

| Request | Thân | Mã |
|---|---|---|
| Thân sai validation | `{"type":"about:blank","title":"Bad Request","status":400,"detail":"Invalid request content.","instance":"/err/products"}` | 400 |
| JSON hỏng | `"detail":"Failed to read request"` | 400 |
| `@Min(1)` với `0` | `"detail":"Validation failure"` | 400 |
| Sai kiểu tham số | `"detail":"Failed to convert 'id' with value: 'abc'"` | 400 |
| Đường dẫn không tồn tại | `"detail":"No static resource err/khong-co."` | 404 |
| Sai phương thức | `"detail":"Method 'DELETE' is not supported."` | 405 |
| `ResponseStatusException` | `"detail":"Không tìm thấy sản phẩm 9"` | 404 |

Kiểu nội dung là `application/problem+json`. Một dòng cấu hình, mọi lỗi chuẩn của Spring MVC có chung một định dạng chuẩn.

Với `ResponseStatusException`, lý do bạn truyền vào trở thành `detail`. Trong thân mặc định ở ghi chú 1 nó bị ẩn đi.

---

## 3.3 Những gì thuộc tính chưa làm

Kết quả thật, vẫn với thuộc tính đó:

| Request | Kết quả |
|---|---|
| `ProductNotFoundException` của bạn | Thân mặc định `timestamp, status, error, path`, **500** |
| `@ResponseStatus(CONFLICT)` | Thân mặc định, 409 |
| `IllegalStateException` | Thân mặc định, 500 |

Thuộc tính chỉ áp dụng cho ngoại lệ chuẩn của Spring MVC. Ngoại lệ của bạn vẫn đi đường cũ. Lỗi validation có ProblemDetail nhưng chỉ ghi `"Invalid request content."`, **không** cho biết trường nào sai.

Theo tài liệu Spring Boot, thuộc tính này hoạt động bằng cách đăng ký sẵn một `@ControllerAdvice` kế thừa `ResponseEntityExceptionHandler`. Khi bạn tự viết một advice như vậy, bean có sẵn không được tạo nữa, nên không cần thuộc tính này.

---

## 3.4 ResponseEntityExceptionHandler

`ResponseEntityExceptionHandler` là một lớp cơ sở của Spring, đã có sẵn `@ExceptionHandler` cho mọi ngoại lệ chuẩn của Spring MVC, mỗi loại gọi một method `protected` có thể ghi đè:

| Ngoại lệ | Method ghi đè được |
|---|---|
| `MethodArgumentNotValidException` | `handleMethodArgumentNotValid` |
| `HandlerMethodValidationException` | `handleHandlerMethodValidationException` |
| `HttpMessageNotReadableException` | `handleHttpMessageNotReadable` |
| `HttpRequestMethodNotSupportedException` | `handleHttpRequestMethodNotSupported` |
| `NoResourceFoundException` | `handleNoResourceFoundException` |
| Mọi loại, điểm chung cuối cùng | `handleExceptionInternal` |

Kế thừa nó trong advice của bạn:

```java
@RestControllerAdvice
public class GlobalExceptionHandler extends ResponseEntityExceptionHandler {
    // thêm handler cho ngoại lệ của bạn, ghi đè method khi cần
}
```

Đây là cách giải quyết vấn đề ở mục 2.5 của ghi chú 2: mọi ngoại lệ chuẩn đã được bắt và trả ProblemDetail, bạn chỉ thêm phần của mình.

Không viết thêm `@ExceptionHandler(MethodArgumentNotValidException.class)` trong lớp con: lớp cơ sở đã có handler cho nó. Kết quả thật, ứng dụng không khởi động được:

```text
BeanCreationException: Error creating bean with name 'handlerExceptionResolver' ...
Ambiguous @ExceptionHandler method mapped for [ExceptionHandler{exceptionType=...MethodArgumentNotValidException, ...}]
```

Muốn đổi cách xử lý, ghi đè method `protected` tương ứng.

---

## 3.5 Trả ProblemDetail cho ngoại lệ của bạn

```java
@ExceptionHandler(ProductNotFoundException.class)
public ProblemDetail notFound(ProductNotFoundException ex) {
    ProblemDetail pd = ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
    pd.setType(URI.create("https://api.example.com/problems/product-not-found"));
    pd.setTitle("Không tìm thấy sản phẩm");
    pd.setProperty("code", "PRODUCT_NOT_FOUND");
    return pd;
}
```

Kết quả thật:

```json
{"type":"https://api.example.com/problems/product-not-found","title":"Không tìm thấy sản phẩm","status":404,
 "detail":"Không tìm thấy sản phẩm 9","instance":"/err/products/9","code":"PRODUCT_NOT_FOUND"}
```

- Trả thẳng `ProblemDetail` từ handler, Spring tự lấy `status` làm mã của response và tự điền `instance`.
- `setProperty` thêm trường mở rộng, ở đây là `code`.
- `type` nên là một URI ổn định. Theo RFC, nếu nó là một địa chỉ mở được thì nên trỏ tới trang tài liệu giải thích lỗi.

---

## 3.6 Thêm danh sách lỗi validation

Ghi đè `handleMethodArgumentNotValid`:

```java
@Override
protected ResponseEntity<Object> handleMethodArgumentNotValid(MethodArgumentNotValidException ex,
        HttpHeaders headers, HttpStatusCode status, WebRequest request) {
    ProblemDetail pd = ex.getBody();
    pd.setTitle("Dữ liệu không hợp lệ");
    List<Map<String, String>> errors = new ArrayList<>();
    ex.getBindingResult().getFieldErrors().forEach(e ->
            errors.add(Map.of("field", e.getField(), "code", e.getCode(), "message", e.getDefaultMessage())));
    pd.setProperty("errors", errors);
    return ResponseEntity.status(status).headers(headers).body(pd);
}
```

Kết quả thật:

```json
{"type":"about:blank","title":"Dữ liệu không hợp lệ","status":400,"detail":"Invalid request content.",
 "instance":"/err/products",
 "errors":[{"code":"NotBlank","message":"must not be blank","field":"name"},
           {"code":"Positive","message":"must be greater than 0","field":"price"}]}
```

- `ex.getBody()` là ProblemDetail Spring đã dựng sẵn, chỉ việc bổ sung.
- Mỗi lỗi có `field` để tô đỏ ô nhập, `code` là tên constraint để giao diện xử lý bằng code, `message` để hiển thị. Đúng yêu cầu ở mục 4.7 của phần 03.
- Danh sách thay cho `Map` để một trường có nhiều lỗi vẫn giữ đủ.

Làm tương tự với `handleHandlerMethodValidationException` cho lỗi của tham số. Với cấu hình này, kết quả thật của `@Min(1)` với `0` vẫn chỉ là `"detail":"Validation failure"` vì chưa ghi đè method đó.

---

## 3.7 Lưới an toàn và bẫy @ResponseStatus

Thêm lưới an toàn vào cùng advice:

```java
private static final Logger log = LoggerFactory.getLogger(GlobalExceptionHandler.class);

@ExceptionHandler(Exception.class)
public ProblemDetail unexpected(Exception ex) {
    log.error("Lỗi không mong đợi", ex);
    ProblemDetail pd = ProblemDetail.forStatusAndDetail(HttpStatus.INTERNAL_SERVER_ERROR,
            "Đã có lỗi xảy ra, vui lòng thử lại sau");
    pd.setTitle("Lỗi hệ thống");
    return pd;
}
```

Kết quả thật với advice hoàn chỉnh:

| Request | Kết quả |
|---|---|
| `IllegalStateException` có mật khẩu trong thông điệp | `"title":"Lỗi hệ thống","detail":"Đã có lỗi xảy ra..."`, 500, log có ERROR kèm stack trace |
| `ProductNotFoundException` | ProblemDetail riêng, 404 |
| Thân sai validation | ProblemDetail có `errors`, 400 |
| JSON hỏng, sai kiểu, 404, 405 | ProblemDetail chuẩn, mã đúng |
| `@ResponseStatus(CONFLICT)` | `"title":"Lỗi hệ thống"`, **500** |

Dòng cuối: lớp cơ sở chỉ bắt ngoại lệ chuẩn của Spring MVC. Ngoại lệ có `@ResponseStatus` không có handler riêng, nên rơi vào lưới `Exception` và mất mã 409. Hai cách sửa:

- Viết handler riêng cho nó, hoặc
- Không dùng `@ResponseStatus` nữa: cho ngoại lệ kế thừa `ErrorResponseException` ở mục 3.8. Lớp cơ sở có sẵn handler cho `ErrorResponseException`.

---

## 3.8 ErrorResponseException

Ngoại lệ tự mang ProblemDetail của mình:

```java
public static class OutOfStockException extends ErrorResponseException {
    public OutOfStockException(String sku) {
        super(HttpStatus.UNPROCESSABLE_ENTITY,
              ProblemDetail.forStatusAndDetail(HttpStatus.UNPROCESSABLE_ENTITY, "Sản phẩm " + sku + " đã hết hàng"),
              null);
        getBody().setTitle("Hết hàng");
    }
}
```

Kết quả thật khi bật ProblemDetail:

```json
{"type":"about:blank","title":"Hết hàng","status":422,"detail":"Sản phẩm KB-01 đã hết hàng","instance":"/err2/orders"}
```

Không cần viết handler nào. Khi **chưa** bật ProblemDetail và không có advice, kết quả thật là thân mặc định với mã 422: mã vẫn đúng, chỉ thân là dạng cũ.

| Cách | Mã | Thân | Cần handler |
|---|---|---|---|
| `extends RuntimeException` | 500 | Mặc định | Có |
| `@ResponseStatus` | Đúng, trừ khi bị lưới `Exception` bắt | Mặc định | Không |
| `ResponseStatusException` | Đúng | ProblemDetail, `detail` là lý do | Không |
| `extends ErrorResponseException` | Đúng | ProblemDetail đầy đủ | Không |
| `extends RuntimeException` và handler trả `ProblemDetail` | Đúng | Tùy ý | Có |

Hai cách cuối đều tốt. Cách thứ tư gắn ngoại lệ với HTTP. Cách cuối giữ ngoại lệ nghiệp vụ sạch, phần HTTP nằm cả ở advice, hợp khi ngoại lệ được ném từ service.

---

## 3.9 Câu hỏi ôn tập

1. Năm trường chuẩn của ProblemDetail là gì? `title` và `detail` khác nhau thế nào?
2. `spring.mvc.problemdetails.enabled=true` làm được gì và chưa làm được gì?
3. Vì sao nên kế thừa `ResponseEntityExceptionHandler`?
4. Viết handler trả ProblemDetail có trường mở rộng `code` cho `ProductNotFoundException`.
5. Làm sao để lỗi validation trả về danh sách trường sai trong ProblemDetail?
6. Vì sao ngoại lệ `@ResponseStatus(CONFLICT)` lại trả 500 khi có lưới `Exception`? Sửa thế nào?
