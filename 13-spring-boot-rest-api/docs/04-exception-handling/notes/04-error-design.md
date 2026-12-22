# 4. Thiết kế lỗi cho API

## Mục lục

1. [Lỗi là một phần của hợp đồng API](#41-lỗi-là-một-phần-của-hợp-đồng-api)
2. [Chọn mã trạng thái](#42-chọn-mã-trạng-thái)
3. [4xx hay 5xx](#43-4xx-hay-5xx)
4. [Mã lỗi ổn định](#44-mã-lỗi-ổn-định)
5. [Không lộ thông tin nội bộ](#45-không-lộ-thông-tin-nội-bộ)
6. [Ghi log đúng mức](#46-ghi-log-đúng-mức)
7. [Ngoại lệ nghiệp vụ](#47-ngoại-lệ-nghiệp-vụ)
8. [Bộ khung đề xuất](#48-bộ-khung-đề-xuất)
9. [Câu hỏi ôn tập](#49-câu-hỏi-ôn-tập)

---

## 4.1 Lỗi là một phần của hợp đồng API

Client viết code xử lý lỗi dựa trên những gì bạn trả về. Ba điều client cần:

| Client cần | Dùng để | Lấy từ |
|---|---|---|
| Có thử lại được không | Tự động thử lại, hay báo người dùng sửa | Mã trạng thái |
| Lỗi gì, chính xác | Rẽ nhánh trong code | `code` hoặc `type` |
| Sửa ở đâu | Tô đỏ ô nhập, hiển thị câu | `errors[].field`, `detail` |

Một định dạng lỗi duy nhất cho mọi endpoint, mọi loại lỗi. Ghi chú 2 đã cho thấy chỉ cần bỏ sót vài ngoại lệ là client phải xử lý hai định dạng.

---

## 4.2 Chọn mã trạng thái

| Mã | Khi nào | Ví dụ |
|---|---|---|
| 400 Bad Request | Request sai hình dạng | JSON hỏng, validation, sai kiểu tham số |
| 401 Unauthorized | Chưa xác thực hoặc token hỏng | Thiếu token, module 17 |
| 403 Forbidden | Đã xác thực, không có quyền | Người dùng thường xóa sản phẩm |
| 404 Not Found | Tài nguyên không tồn tại | `GET /products/9` |
| 405 Method Not Allowed | Sai phương thức | Spring tự xử lý |
| 409 Conflict | Xung đột với trạng thái hiện tại | Trùng mã sản phẩm, sửa đồng thời |
| 412 Precondition Failed | Điều kiện `If-Match` sai | Phần 05 |
| 415 Unsupported Media Type | Sai `Content-Type` | Spring tự xử lý |
| 422 Unprocessable Content | Đúng hình dạng nhưng vi phạm quy tắc nghiệp vụ | Đặt hàng khi hết hàng |
| 429 Too Many Requests | Vượt giới hạn tần suất | Gọi quá nhiều lần mỗi phút |
| 500 Internal Server Error | Lỗi không mong đợi | Ngoại lệ chưa ai xử lý |
| 503 Service Unavailable | Tạm thời không phục vụ được | Bảo trì, cơ sở dữ liệu quá tải |

400 hay 422 cho lỗi validation là câu hỏi các nhóm hay tranh luận. Spring dùng 400, và đa số API theo vậy. Điều quan trọng là thống nhất trong một API: 400 cho hình dạng, 422 cho nghiệp vụ là một cách chia hợp lý.

Với 404 cho tài nguyên mà người dùng không có quyền xem: trả 404 thay vì 403 giúp không lộ ra rằng tài nguyên đó **có tồn tại**.

---

## 4.3 4xx hay 5xx

- **4xx**: lỗi của client. Gửi lại y hệt sẽ lỗi y hệt. Client phải sửa request.
- **5xx**: lỗi của server. Gửi lại sau có thể thành công.

Trả 500 cho lỗi của client, như bẫy bắt `Exception` ở ghi chú 2, gây hại thật:

- Client hoặc thư viện HTTP tự động **thử lại**, nhân số request sai lên nhiều lần.
- Hệ thống giám sát đếm 5xx để báo động. Lỗi của client làm báo động giả, che mất lỗi thật.
- Người dùng thấy "lỗi hệ thống" thay vì "email không hợp lệ".

Ngược lại, trả 4xx cho lỗi của server làm lỗi thật bị bỏ qua.

---

## 4.4 Mã lỗi ổn định

`detail` và `title` là câu chữ cho người đọc, có thể sửa, dịch. Giao diện không được so sánh chúng. Cần một định danh ổn định:

| Cách | Ví dụ |
|---|---|
| Trường mở rộng `code` | `"code":"PRODUCT_NOT_FOUND"` |
| URI trong `type` | `"type":"https://api.example.com/problems/product-not-found"` |
| Mã constraint cho lỗi trường | `"errors":[{"field":"name","code":"NotBlank"}]` |

Đổi một mã lỗi là thay đổi phá vỡ hợp đồng, giống đổi tên trường JSON. Liệt kê các mã lỗi trong tài liệu API ở phần 07.

---

## 4.5 Không lộ thông tin nội bộ

Mục 1.7 của ghi chú 1 đã cho thấy mật khẩu lọt ra qua `message`. Những thứ không bao giờ được đi ra trong thân lỗi:

- Stack trace, tên lớp Java, tên ngoại lệ.
- Câu SQL, tên bảng, tên cột.
- Tên máy chủ, địa chỉ IP nội bộ, đường dẫn file.
- Thông điệp gốc của ngoại lệ từ thư viện: `ex.getMessage()` của ngoại lệ bạn không tự viết.

Quy tắc: thông điệp ra ngoài chỉ được lấy từ những chuỗi **bạn tự viết** và biết chắc nội dung. Lỗi không mong đợi luôn trả một câu chung.

Để vẫn tra được lỗi, theo tài liệu của nhiều hệ thống, có thể thêm vào ProblemDetail một mã truy vết như `traceId`, đồng thời ghi mã đó vào log. Người dùng báo mã, lập trình viên tìm trong log.

---

## 4.6 Ghi log đúng mức

| Loại lỗi | Mức log | Stack trace |
|---|---|---|
| 4xx do client | Không ghi, hoặc DEBUG, WARN một dòng | Không |
| 404 tài nguyên nghiệp vụ | Không ghi hoặc DEBUG | Không |
| 5xx không mong đợi | ERROR | **Có** |

Kết quả thật đã thấy ở các ghi chú trước:

- Mặc định, `ProductNotFoundException` không có handler sinh ra một dòng ERROR kèm stack trace dài cho một lần tìm không thấy. Log đầy những thứ không phải lỗi, lỗi thật bị chìm.
- Lưới `Exception` không ghi log làm `IllegalStateException` biến mất hoàn toàn.

Cả hai đều sai. Advice đúng cách xử lý các lỗi dự kiến mà không ghi ERROR, và ghi ERROR có stack trace cho mọi thứ còn lại.

---

## 4.7 Ngoại lệ nghiệp vụ

Service ném ngoại lệ mô tả **nghiệp vụ**, không mô tả HTTP:

```java
// service
public Product find(long id) {
    return repo.findById(id).orElseThrow(() -> new ProductNotFoundException(id));
}
```

Advice ánh xạ ngoại lệ nghiệp vụ sang HTTP. Service không biết gì về mã 404, có thể được gọi từ một tác vụ chạy nền hay một hàng đợi tin nhắn mà không có HTTP nào.

Khi có nhiều ngoại lệ nghiệp vụ, một lớp cha chung giúp advice gọn:

```java
public abstract class BusinessException extends RuntimeException {
    private final String code;
    protected BusinessException(String code, String message) { super(message); this.code = code; }
    public String getCode() { return code; }
}
public class ProductNotFoundException extends BusinessException { ... }
public class OutOfStockException extends BusinessException { ... }
```

Advice có một handler cho `BusinessException` dùng `getCode()`, cộng một bảng ánh xạ từ mã sang mã trạng thái, hoặc mỗi lớp con tự khai báo mã trạng thái của mình.

Không dùng ngoại lệ cho luồng bình thường: kiểm tra "email đã tồn tại chưa" rồi trả 409 là đúng, nhưng dùng ngoại lệ để thay cho `if` trong vòng lặp là chậm và khó đọc.

---

## 4.8 Bộ khung đề xuất

```java
@RestControllerAdvice
public class GlobalExceptionHandler extends ResponseEntityExceptionHandler {

    // 1. Ngoại lệ nghiệp vụ: ProblemDetail có code, không ghi log ERROR
    @ExceptionHandler(BusinessException.class)
    public ProblemDetail business(BusinessException ex) { ... }

    // 2. Lỗi validation: ghi đè để thêm errors
    @Override
    protected ResponseEntity<Object> handleMethodArgumentNotValid(...) { ... }
    @Override
    protected ResponseEntity<Object> handleHandlerMethodValidationException(...) { ... }

    // 3. Nếu dự án có @Validated ở service: ConstraintViolationException thành 400 hoặc 500 tùy chỗ

    // 4. Lưới an toàn: ghi log ERROR, câu chung, 500
    @ExceptionHandler(Exception.class)
    public ProblemDetail unexpected(Exception ex) { ... }
}
```

Mọi ngoại lệ chuẩn của Spring MVC được lớp cơ sở xử lý. Kết quả là một định dạng duy nhất, mã trạng thái đúng, log sạch.

---

## 4.9 Câu hỏi ôn tập

1. Client cần ba thông tin gì từ một response lỗi, và lấy từ đâu?
2. Khi nào dùng 404, 409, 422? Vì sao đôi khi trả 404 thay cho 403?
3. Trả 500 cho lỗi của client gây hại gì?
4. Vì sao giao diện không được dựa vào `detail`? Dùng gì thay thế?
5. Những thông tin nào không bao giờ được đưa vào thân lỗi?
6. Lỗi 4xx và 5xx nên ghi log ở mức nào? Vì sao service không nên ném `ResponseStatusException`?
