# 1. Xử lý lỗi mặc định

## Mục lục

1. [Khi một ngoại lệ thoát khỏi controller](#11-khi-một-ngoại-lệ-thoát-khỏi-controller)
2. [Thân lỗi mặc định](#12-thân-lỗi-mặc-định)
3. [Ngoại lệ nào thành mã nào](#13-ngoại-lệ-nào-thành-mã-nào)
4. [Ngoại lệ của bạn luôn là 500](#14-ngoại-lệ-của-bạn-luôn-là-500)
5. [ResponseStatusException](#15-responsestatusexception)
6. [@ResponseStatus trên lớp ngoại lệ](#16-responsestatus-trên-lớp-ngoại-lệ)
7. [Các thuộc tính server.error.include](#17-các-thuộc-tính-servererrorinclude)
8. [Trang Whitelabel](#18-trang-whitelabel)
9. [Câu hỏi ôn tập](#19-câu-hỏi-ôn-tập)

---

## 1.1 Khi một ngoại lệ thoát khỏi controller

```text
Controller ném ngoại lệ
   │
   ▼
DispatcherServlet hỏi các HandlerExceptionResolver theo thứ tự:
   1. ExceptionHandlerExceptionResolver   : có @ExceptionHandler phù hợp không?   ghi chú 2
   2. ResponseStatusExceptionResolver     : ngoại lệ có @ResponseStatus, là ResponseStatusException?
   3. DefaultHandlerExceptionResolver     : ngoại lệ chuẩn của Spring MVC, ví dụ 405, 415
   │
   └── không ai xử lý: ngoại lệ lên tới Tomcat, Tomcat chuyển tiếp sang /error
                                                   │
                                     BasicErrorController của Spring Boot dựng thân lỗi
```

Hai đường khác nhau:

- Resolver xử lý được: đặt mã trạng thái rồi chuyển sang `/error` để dựng thân, **không** ghi log mức ERROR. Nhiều trường hợp có một dòng WARN như đã thấy ở phần 03.
- Không ai xử lý: Tomcat ghi log mức ERROR kèm stack trace, client nhận 500.

---

## 1.2 Thân lỗi mặc định

Mọi lỗi đều có cùng một dạng thân, do `BasicErrorController` dựng. Kết quả thật:

```json
{"timestamp":"2026-12-22T02:57:27.217+00:00","status":500,"error":"Internal Server Error","path":"/err/boom"}
```

| Trường | Ý nghĩa |
|---|---|
| `timestamp` | Thời điểm lỗi |
| `status` | Mã trạng thái, lặp lại mã của response |
| `error` | Tên chuẩn của mã trạng thái |
| `path` | Đường dẫn của request |

Không có `message`, không có danh sách lỗi validation. Đây là cố ý: mặc định an toàn, không lộ gì. Mục 1.7 cho thấy cái giá của việc bật thêm.

---

## 1.3 Ngoại lệ nào thành mã nào

Kết quả thật với cấu hình mặc định:

| Request | Ngoại lệ | Mã |
|---|---|---|
| Method ném `IllegalStateException` | Không ai xử lý | 500 |
| Thân sai validation | `MethodArgumentNotValidException` | 400 |
| JSON hỏng `{"name":` | `HttpMessageNotReadableException` | 400 |
| `@PathVariable @Min(1)` với `0` | `HandlerMethodValidationException` | 400 |
| `/err/num/abc` cho `long id` | `MethodArgumentTypeMismatchException` | 400 |
| Đường dẫn không tồn tại | `NoResourceFoundException` | 404 |
| `DELETE` lên endpoint chỉ có `GET` | `HttpRequestMethodNotSupportedException` | 405 |

Mọi ngoại lệ của Spring MVC đều đã có mã đúng. Chỉ có ngoại lệ **của bạn** mới cần quyết định.

---

## 1.4 Ngoại lệ của bạn luôn là 500

```java
public static class ProductNotFoundException extends RuntimeException {
    public ProductNotFoundException(long id) { super("Không tìm thấy sản phẩm " + id); }
}

@GetMapping("/products/{id}")
public String product(@PathVariable long id) {
    if (id == 1) return "Bàn phím";
    throw new ProductNotFoundException(id);
}
```

Kết quả thật khi gọi `/err/products/9`:

```text
{"timestamp":"...","status":500,"error":"Internal Server Error","path":"/err/products/9"}

ERROR ... Servlet.service() for servlet [dispatcherServlet] ... threw exception
[Request processing failed: com.backend...ProductNotFoundException: Không tìm thấy sản phẩm 9]
```

Client hỏi một sản phẩm không có, nhận **500**, như thể server hỏng. Log đầy stack trace cho một tình huống hoàn toàn bình thường. Spring không thể biết `ProductNotFoundException` nghĩa là 404. Bạn phải nói cho nó biết bằng một trong ba cách: mục 1.5, mục 1.6, hoặc ghi chú 2.

---

## 1.5 ResponseStatusException

Ném ngoại lệ có sẵn của Spring mang theo mã trạng thái:

```java
throw new ResponseStatusException(HttpStatus.NOT_FOUND, "Không tìm thấy sản phẩm " + id);
```

Kết quả thật: `404`, thân `{"timestamp":"...","status":404,"error":"Not Found","path":"/err/rse/9"}`.

- Ưu điểm: không phải viết lớp ngoại lệ mới.
- Nhược điểm: mã HTTP bị viết ngay trong code. Nếu đặt ở **service**, tầng nghiệp vụ phải biết về HTTP. Thông điệp `"Không tìm thấy sản phẩm 9"` cũng không xuất hiện trong thân mặc định, xem mục 1.7.

Hợp với code trong controller hoặc dự án nhỏ.

---

## 1.6 @ResponseStatus trên lớp ngoại lệ

```java
@ResponseStatus(HttpStatus.CONFLICT)
public static class DuplicateSkuException extends RuntimeException { ... }
```

Kết quả thật khi ném nó: `409`, thân `{"status":409,"error":"Conflict",...}`.

Lớp ngoại lệ vẫn mang thông tin HTTP, nhưng chỉ ở một chỗ. Hạn chế: không tùy biến được thân response, và như ghi chú 2 sẽ cho thấy, annotation này bị **bỏ qua** khi có một `@ExceptionHandler` rộng hơn bắt được ngoại lệ.

---

## 1.7 Các thuộc tính server.error.include

Spring Boot có các thuộc tính để đưa thêm thông tin vào thân lỗi mặc định:

| Thuộc tính | Giá trị mặc định | Thêm trường |
|---|---|---|
| `server.error.include-message` | `never` | `message` |
| `server.error.include-binding-errors` | `never` | `errors` |
| `server.error.include-exception` | `false` | `exception` |
| `server.error.include-stacktrace` | `never` | `trace` |

Bật ba thuộc tính đầu, kết quả thật với method ném `IllegalStateException`:

```json
{"timestamp":"...","status":500,"error":"Internal Server Error",
 "exception":"java.lang.IllegalStateException",
 "message":"Kết nối tới kho thất bại: host=db-internal-01 password=s3cret",
 "path":"/err/boom"}
```

Tên máy chủ nội bộ và **mật khẩu** trong thông điệp ngoại lệ đi thẳng tới client. Thông điệp ngoại lệ được viết cho lập trình viên đọc log, không phải cho người ngoài. Thư viện bên thứ ba còn có thể đưa vào đó câu SQL, đường dẫn file, cấu hình.

Với lỗi validation, `errors` có đủ thông tin nhưng rất dài, kết quả thật, rút gọn:

```json
"errors":[{"objectName":"createProduct","field":"price","rejectedValue":-1,
  "codes":["Positive.createProduct.price","Positive.price","Positive.java.lang.Long","Positive"],
  "arguments":[...],"defaultMessage":"must be greater than 0","bindingFailure":false,"code":"Positive"}, ...]
```

Hình dạng này là chi tiết nội bộ của Spring, không phải hợp đồng API do bạn thiết kế.

Quy tắc: để mặc định `never` ở production. Có thể bật trong `application-dev.properties` cho lúc phát triển. Muốn client nhận thông tin hữu ích, hãy **tự thiết kế** thân lỗi ở ghi chú 2 và 3.

---

## 1.8 Trang Whitelabel

Cùng lỗi 500, request có `Accept: text/html`, như khi mở bằng trình duyệt. Kết quả thật:

```html
<html><body><h1>Whitelabel Error Page</h1><p>This application has no explicit mapping for /error,
so you are seeing this as a fallback.</p>...<div>There was an unexpected error (type=Internal Server Error, status=500).</div></body></html>
```

`BasicErrorController` trả HTML cho trình duyệt và JSON cho client khác, dựa vào header `Accept`. Với API, bạn hầu như chỉ quan tâm tới bản JSON. Tắt trang này bằng `server.error.whitelabel.enabled=false`, theo tài liệu Spring Boot, khi đó trình duyệt nhận trang lỗi của máy chủ servlet.

---

## 1.9 Câu hỏi ôn tập

1. Mô tả đường đi của một ngoại lệ từ controller tới thân response lỗi.
2. Thân lỗi mặc định có những trường nào? Vì sao không có `message`?
3. Ném `ProductNotFoundException extends RuntimeException` thì client nhận mã gì? Vì sao?
4. So sánh `ResponseStatusException` và `@ResponseStatus`.
5. Bật `server.error.include-message=always` có nguy cơ gì? Cho ví dụ.
6. Cùng một lỗi, vì sao trình duyệt thấy trang HTML còn `curl` thấy JSON?
