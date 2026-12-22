# 2. @ExceptionHandler và @RestControllerAdvice

## Mục lục

1. [@ExceptionHandler](#21-exceptionhandler)
2. [@RestControllerAdvice](#22-restcontrolleradvice)
3. [Một thân lỗi riêng](#23-một-thân-lỗi-riêng)
4. [Trả danh sách lỗi validation](#24-trả-danh-sách-lỗi-validation)
5. [Những gì advice chưa bắt](#25-những-gì-advice-chưa-bắt)
6. [Bẫy bắt Exception](#26-bẫy-bắt-exception)
7. [Thứ tự chọn handler](#27-thứ-tự-chọn-handler)
8. [Câu hỏi ôn tập](#28-câu-hỏi-ôn-tập)

---

## 2.1 @ExceptionHandler

Method có `@ExceptionHandler` được gọi khi một method trong **cùng controller** ném ngoại lệ phù hợp:

```java
@RestController
@RequestMapping("/err2")
public class LocalController {
    @GetMapping("/products/{id}")
    public String p(@PathVariable long id) { throw new ProductNotFoundException(id); }

    @ExceptionHandler(ProductNotFoundException.class)
    public ResponseEntity<Map<String, String>> local(ProductNotFoundException ex) {
        return ResponseEntity.status(404).body(Map.of("from", "handler trong controller"));
    }
}
```

Kết quả thật: `404`, thân `{"from":"handler trong controller"}`.

Handler nhận ngoại lệ làm tham số, có thể nhận thêm `HttpServletRequest`, `WebRequest`, và trả về bất cứ thứ gì một method controller trả được: đối tượng, `ResponseEntity`, `ProblemDetail`.

Đặt handler trong từng controller thì phải chép lại ở mọi controller. Cần một chỗ chung.

---

## 2.2 @RestControllerAdvice

`@RestControllerAdvice` là một bean chứa các `@ExceptionHandler` áp dụng cho **mọi controller**. Tên gọi giống `@RestController`: nó là `@ControllerAdvice` cộng `@ResponseBody`, nên giá trị trả về được ghi thành JSON.

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ProductNotFoundException.class)
    public ResponseEntity<ApiError> notFound(ProductNotFoundException ex, HttpServletRequest req) {
        return ResponseEntity.status(404)
                .body(new ApiError(404, "PRODUCT_NOT_FOUND", ex.getMessage(), req.getRequestURI(), null));
    }
}
```

Có thể giới hạn phạm vi bằng `@RestControllerAdvice(basePackages = "...")` hoặc `assignableTypes`, khi một ứng dụng có hai nhóm API với hai định dạng lỗi khác nhau.

---

## 2.3 Một thân lỗi riêng

```java
public record ApiError(int status, String code, String message, String path, Map<String, String> fields) {}
```

Kết quả thật khi gọi `/err/products/9`, trước và sau khi có advice:

```text
trước : {"timestamp":"...","status":500,"error":"Internal Server Error","path":"/err/products/9"}   [500]
sau   : {"status":404,"code":"PRODUCT_NOT_FOUND","message":"Không tìm thấy sản phẩm 9",
         "path":"/err/products/9","fields":null}                                                [404]
```

Mã đúng, có thông điệp an toàn do bạn viết, có `code` ổn định để giao diện xử lý bằng code. Và không còn dòng ERROR kèm stack trace trong log cho một tình huống bình thường.

Thông điệp ở đây là do **bạn** viết trong constructor ngoại lệ, nên biết chắc nó không chứa gì nhạy cảm. Khác với mục 1.7 của ghi chú 1, nơi thông điệp của mọi ngoại lệ đều bị đưa ra.

---

## 2.4 Trả danh sách lỗi validation

```java
@ExceptionHandler(MethodArgumentNotValidException.class)
@ResponseStatus(HttpStatus.BAD_REQUEST)
public ApiError invalid(MethodArgumentNotValidException ex, HttpServletRequest req) {
    Map<String, String> fields = new TreeMap<>();
    ex.getBindingResult().getFieldErrors().forEach(e -> fields.put(e.getField(), e.getDefaultMessage()));
    return new ApiError(400, "VALIDATION_FAILED", "Dữ liệu không hợp lệ", req.getRequestURI(), fields);
}
```

Kết quả thật:

```json
{"status":400,"code":"VALIDATION_FAILED","message":"Dữ liệu không hợp lệ","path":"/err/products",
 "fields":{"name":"must not be blank","price":"must be greater than 0"}}
```

Đây chính là đoạn code `BindingResult` ở phần 03, nhưng viết **một lần** cho cả ứng dụng. Controller giữ nguyên `@Valid`, không cần `BindingResult`.

Lưu ý: dùng `Map` thì một trường có hai lỗi chỉ giữ được một. Ghi chú 3 dùng danh sách.

---

## 2.5 Những gì advice chưa bắt

Advice ở trên chỉ có hai handler. Kết quả thật với các request khác:

| Request | Kết quả |
|---|---|
| `/err/products/9` | Thân `ApiError`, 404 |
| Thân sai validation | Thân `ApiError`, 400 |
| JSON hỏng | Thân mặc định `timestamp, status, error, path`, 400 |
| `ResponseStatusException` | Thân mặc định, 404 |
| `IllegalStateException` | Thân mặc định, 500 |

Client nhận **hai định dạng lỗi khác nhau** tùy theo loại lỗi. Phần 03 đã liệt kê ba ngoại lệ validation, cộng thêm JSON hỏng, sai kiểu tham số, 404, 405, 415. Bắt đủ tất cả bằng tay là rất nhiều code. Ghi chú 3 giải quyết việc này bằng `ResponseEntityExceptionHandler`.

---

## 2.6 Bẫy bắt Exception

Cách "nhanh" để mọi lỗi có cùng định dạng:

```java
@RestControllerAdvice
public class CatchAllAdvice {
    @ExceptionHandler(Exception.class)
    public ResponseEntity<Map<String, Object>> all(Exception ex) {
        return ResponseEntity.status(500).body(Map.of("status", 500, "message", "Lỗi hệ thống"));
    }
}
```

Kết quả thật:

| Request | Trước | Sau |
|---|---|---|
| Không tìm thấy, `ResponseStatusException` | 404 | **500** |
| `@ResponseStatus(CONFLICT)` | 409 | **500** |
| Thân sai validation | 400 | **500** |
| JSON hỏng | 400 | **500** |
| `@Min(1)` với `0` | 400 | **500** |
| Sai kiểu tham số | 400 | **500** |
| Đường dẫn không tồn tại | 404 | **500** |
| Sai phương thức | 405 | **500** |

Mọi lỗi của client biến thành lỗi của server. Tệ hơn, log **không có dòng ERROR nào** cho `IllegalStateException`: handler đã "xử lý" ngoại lệ mà không ghi gì. Lỗi thật của hệ thống biến mất không dấu vết.

Vì sao: `@ExceptionHandler` được hỏi **trước** mọi resolver khác ở mục 1.1 của ghi chú 1. Bắt `Exception` là bắt luôn mọi ngoại lệ chuẩn của Spring MVC và mọi ngoại lệ có `@ResponseStatus`.

Một handler bắt `Exception` vẫn nên có, như lưới an toàn cuối cùng, nhưng phải:

1. Đứng cùng với các handler cụ thể cho mọi ngoại lệ chuẩn, cách dễ nhất là ghi chú 3.
2. **Ghi log** mức ERROR kèm stack trace.
3. Trả thông điệp chung, không đưa `ex.getMessage()` ra ngoài.

---

## 2.7 Thứ tự chọn handler

Khi nhiều handler có thể khớp:

| Quy tắc | Ví dụ |
|---|---|
| Handler trong controller thắng handler trong advice | Kết quả thật ở mục 2.1: có advice bắt `ProductNotFoundException` cho toàn ứng dụng, nhưng `LocalController` vẫn trả `{"from":"handler trong controller"}` |
| Trong cùng một nơi, kiểu ngoại lệ gần nhất thắng | Có cả handler cho `ProductNotFoundException` và `Exception`, ném `ProductNotFoundException` thì handler cụ thể được gọi |
| Nhiều advice | Theo tài liệu Spring, sắp theo `@Order`, advice có thứ tự cao hơn được hỏi trước |

Quy tắc thứ hai là lý do lưới an toàn `Exception` không nuốt mất những ngoại lệ đã có handler riêng. Nhưng ngoại lệ **không có** handler riêng, như `@ResponseStatus(CONFLICT)` ở mục 2.6, vẫn rơi vào lưới. Ghi chú 3 cho thấy điều này xảy ra cả với cách làm chuẩn.

---

## 2.8 Câu hỏi ôn tập

1. `@ExceptionHandler` trong controller và trong `@RestControllerAdvice` khác nhau thế nào?
2. Viết handler đổi `ProductNotFoundException` thành 404 với thân lỗi riêng.
3. Viết handler trả danh sách lỗi validation theo trường.
4. Advice chỉ có vài handler cụ thể thì client gặp vấn đề gì?
5. Handler bắt `Exception` gây ra những vấn đề nào? Vì sao nó bắt được cả lỗi 405?
6. Một lưới an toàn `Exception` đúng cách cần ba điều gì?
