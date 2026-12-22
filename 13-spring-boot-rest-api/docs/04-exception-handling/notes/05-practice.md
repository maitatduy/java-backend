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

Đặt code của phần này trong package `com.backend.springbootrestapi.errors`, mọi đường dẫn bắt đầu bằng `/err`.

```text
src/main/java/com/backend/springbootrestapi/
└── errors/
    ├── theory/
    │   ├── DefaultErrorsController.java
    │   ├── exception/
    │   │   ├── BusinessException.java
    │   │   ├── ProductNotFoundException.java
    │   │   └── OutOfStockException.java
    │   ├── ProductController.java
    │   └── GlobalExceptionHandler.java
    └── exercises/
        ├── Ex01...java
        └── Ex10BrokenAdvice.java
```

Quy tắc đặt tên và tổ chức:

- Ngoại lệ nghiệp vụ đặt chung một package `exception`, tên kết thúc bằng `Exception` và mô tả điều đã xảy ra: `ProductNotFoundException`, không phải `Error404Exception`.
- Cả ứng dụng chỉ một `GlobalExceptionHandler`. Khi làm bài tập có advice khác, dùng `@Profile` để chỉ một advice hoạt động mỗi lần chạy.

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `DefaultErrorsController.java` | Ghi chú 1 | Một endpoint cho mỗi loại lỗi: ngoại lệ thường, `ResponseStatusException`, `@ResponseStatus`, validation, sai kiểu tham số |
| `exception/*` | Ghi chú 3, 4 | Lớp cha `BusinessException` có `code`, các lớp con |
| `ProductController.java` | Ghi chú 4 | Gọi service, service ném ngoại lệ nghiệp vụ |
| `GlobalExceptionHandler.java` | Ghi chú 3 | Kế thừa `ResponseEntityExceptionHandler`, ProblemDetail, `errors` cho validation, lưới an toàn có ghi log |

Gợi ý khi viết:

- Viết một file kịch bản gọi toàn bộ endpoint lỗi và lưu kết quả, chạy lại sau mỗi thay đổi của advice để so sánh.
- Luôn kiểm tra cả mã trạng thái, kiểu nội dung và log, không chỉ thân response.

---

## 5.3 Lỗi thường gặp khi chạy

| Thông báo hoặc hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| Ngoại lệ của bạn trả 500 | Không có handler, không có `@ResponseStatus` | Ghi chú 1, 2 |
| Mọi lỗi đều thành 500 | Handler bắt `Exception` mà không có handler cho ngoại lệ chuẩn | Kế thừa `ResponseEntityExceptionHandler` |
| `@ResponseStatus` bị bỏ qua, ra 500 | Lưới `Exception` bắt trước | Handler riêng hoặc `ErrorResponseException` |
| Lỗi 500 không có gì trong log | Handler xử lý mà không ghi log | `log.error("...", ex)` |
| Hai định dạng lỗi khác nhau | Advice chỉ bắt một vài ngoại lệ | Ghi chú 3 |
| Mật khẩu, tên máy chủ trong thân lỗi | `server.error.include-message=always`, hoặc trả `ex.getMessage()` | Ghi chú 1 và 4 |
| Lỗi validation ProblemDetail không có trường sai | Chưa ghi đè `handleMethodArgumentNotValid` | Ghi chú 3 |
| Lỗi tham số chỉ có `Validation failure` | Chưa ghi đè `handleHandlerMethodValidationException` | Ghi chú 3 |
| Không khởi động được: `Ambiguous @ExceptionHandler method mapped for ... MethodArgumentNotValidException` | Trong lớp kế thừa `ResponseEntityExceptionHandler`, viết thêm `@ExceptionHandler` cho ngoại lệ mà lớp cơ sở đã xử lý | Ghi đè method `protected` thay vì thêm handler |

---

## 5.4 Cách chạy

Chạy ứng dụng như phần 00. Bật hoặc tắt một advice bằng profile:

```powershell
java -jar target/spring-boot-rest-api-1.0-SNAPSHOT.jar --spring.profiles.active=problem
```

Xem cả mã và kiểu nội dung:

```powershell
curl.exe -s -w "  [%{http_code} %{content_type}]" localhost:8080/err/products/9
```

Xem ngoại lệ nào được ném ra:

```powershell
java -jar target/spring-boot-rest-api-1.0-SNAPSHOT.jar --logging.level.org.springframework.web=DEBUG
```

---

## 5.5 Bài tập

1. **Thân mặc định:** viết `DefaultErrorsController` và gọi mọi endpoint lỗi. Lập bảng gồm ngoại lệ, mã trạng thái, thân response, có dòng ERROR trong log hay không.
2. **Các thuộc tính include:** bật lần lượt từng thuộc tính `server.error.include-*`. Với mỗi thuộc tính, ghi lại trường nào xuất hiện và rủi ro bảo mật của nó.
3. **Ba cách cho 404:** làm `GET /err/products/{id}` trả 404 bằng `ResponseStatusException`, bằng `@ResponseStatus`, bằng `@ExceptionHandler`. So sánh thân response và log.
4. **Advice đầu tiên:** viết `@RestControllerAdvice` trả `ApiError` cho `ProductNotFoundException` và lỗi validation. Liệt kê những loại lỗi vẫn còn dùng thân mặc định.
5. **Bẫy bắt Exception:** thêm handler bắt `Exception` không ghi log. Gọi lại toàn bộ kịch bản và đánh dấu những mã trạng thái đã bị thay đổi. Sửa bằng ba điều ở mục 2.6 của ghi chú 2.
6. **ProblemDetail bằng thuộc tính:** bật `spring.mvc.problemdetails.enabled` và gọi lại kịch bản. Loại lỗi nào được chuyển sang ProblemDetail, loại nào không?
7. **GlobalExceptionHandler:** viết advice kế thừa `ResponseEntityExceptionHandler` theo bộ khung ở mục 4.8 của ghi chú 4. Mọi lỗi phải có `application/problem+json`.
8. **Lỗi tham số:** ghi đè `handleHandlerMethodValidationException` để lỗi của `@PathVariable @Min(1)` cũng có danh sách `errors`. Gợi ý: đọc `ex.getParameterValidationResults()` theo tài liệu Spring.
9. **Ngoại lệ nghiệp vụ:** viết `BusinessException` có `code`, ba lớp con cho 404, 409, 422, một handler duy nhất trong advice. Service ném ngoại lệ, controller không có `try`.
10. **Tìm lỗi:** đoạn advice dưới đây có đúng năm lỗi. Tìm và sửa cả năm.

```java
@RestControllerAdvice
public class Ex10BrokenAdvice {

    @ExceptionHandler(ProductNotFoundException.class)
    public Map<String, Object> notFound(ProductNotFoundException ex) {
        return Map.of("error", ex.getMessage());
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<String> invalid(MethodArgumentNotValidException ex) {
        return ResponseEntity.badRequest().body("Dữ liệu không hợp lệ");
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<Map<String, Object>> all(Exception ex) {
        return ResponseEntity.status(500).body(Map.of("error", ex.getMessage()));
    }
}
```

Gợi ý: mã trạng thái của handler đầu tiên, client biết trường nào sai không, những ngoại lệ chuẩn bị bắt nhầm, log, thông điệp gốc của ngoại lệ.

---

## 5.6 Tự kiểm tra

Sau khi hoàn thành, bạn nên tự trả lời được mà không cần xem tài liệu:

- Đường đi của một ngoại lệ từ controller tới thân lỗi, và vai trò của từng resolver.
- Vì sao ngoại lệ của bạn mặc định là 500, và năm cách đổi nó thành mã đúng.
- Vì sao handler bắt `Exception` nguy hiểm và cách dùng nó an toàn.
- Năm trường của ProblemDetail và cách thêm `code`, `errors`.
- Cách chọn mã trạng thái, thiết kế mã lỗi ổn định, giữ thông tin nội bộ không lộ ra, và ghi log đúng mức.
