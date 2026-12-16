# 4. Thực hành tốt với exception

## Mục lục

1. [Không nuốt exception](#41-không-nuốt-exception)
2. [Bắt exception cụ thể](#42-bắt-exception-cụ-thể)
3. [Kiểm tra sớm, thất bại sớm](#43-kiểm-tra-sớm-thất-bại-sớm)
4. [Không dùng exception để điều khiển luồng](#44-không-dùng-exception-để-điều-khiển-luồng)
5. [Ghi log exception](#45-ghi-log-exception)
6. [Exception trong backend Spring](#46-exception-trong-backend-spring)
7. [Câu hỏi ôn tập](#47-câu-hỏi-ôn-tập)

---

## 4.1 Không nuốt exception

**Nuốt exception** là bắt rồi không làm gì. Đây là lỗi tệ nhất:

```java
try {
    saveOrder(order);
} catch (Exception e) {
    // TODO
}
```

Đơn hàng không được lưu, không ai biết, không có log. Người dùng tưởng đã đặt hàng thành công.

Ít nhất phải làm một trong các việc:

- Xử lý thật sự: thử lại, dùng giá trị mặc định hợp lý.
- Ghi log đầy đủ kèm exception.
- Ném lại hoặc chuyển thành exception khác có `cause`.

Nếu thật sự cố ý bỏ qua, đặt tên biến là `ignored` và ghi chú lý do:

```java
try {
    Thread.sleep(100);
} catch (InterruptedException e) {
    Thread.currentThread().interrupt();     // trường hợp đặc biệt, học ở phần 25
}
```

`e.printStackTrace()` cũng không phải xử lý tốt trong ứng dụng thật: nó in ra `System.err`, không qua hệ thống log, dễ bị mất.

---

## 4.2 Bắt exception cụ thể

```java
catch (Exception e)             // quá rộng: bắt cả NPE do bug, che giấu lỗi lập trình
catch (Throwable t)             // tệ hơn: bắt cả OutOfMemoryError
catch (NumberFormatException e) // tốt: đúng lỗi đang chờ đợi
```

Chỉ bắt exception mà bạn **biết cách xử lý** tại chỗ đó. Những exception khác để chúng bay lên tầng có thể xử lý.

`catch (Exception e)` chỉ hợp lý ở **tầng ngoài cùng**: vòng lặp xử lý job, global exception handler, `main`.

---

## 4.3 Kiểm tra sớm, thất bại sớm

**Fail fast**: kiểm tra dữ liệu **ngay đầu method** và ném exception rõ ràng, thay vì để lỗi xảy ra ở đâu đó sâu bên trong:

```java
public Order createOrder(String userId, List<Item> items) {
    Objects.requireNonNull(userId, "userId không được null");
    if (items == null || items.isEmpty()) {
        throw new IllegalArgumentException("Đơn hàng phải có ít nhất một sản phẩm");
    }
    if (items.size() > MAX_ITEMS) {
        throw new IllegalArgumentException("Tối đa " + MAX_ITEMS + " sản phẩm");
    }
    // logic chính, giờ đã chắc chắn dữ liệu hợp lệ
}
```

Lợi ích:

- Lỗi được phát hiện gần nguyên nhân, stack trace chỉ đúng chỗ.
- Không để object ở trạng thái dở dang.
- Thông điệp lỗi rõ ràng thay vì `NullPointerException` khó hiểu.

Trong Spring, việc kiểm tra dữ liệu đầu vào thường làm bằng Bean Validation với `@NotNull`, `@Size`, `@Valid`.

---

## 4.4 Không dùng exception để điều khiển luồng

Exception dành cho tình huống **bất thường**, không thay cho `if`:

```java
// sai: dùng exception thay cho kiểm tra
try {
    int i = 0;
    while (true) {
        process(arr[i++]);
    }
} catch (ArrayIndexOutOfBoundsException e) { }

// đúng
for (int x : arr) process(x);
```

```java
// tạm được nhưng chậm nếu dữ liệu sai thường xuyên
try {
    return Integer.parseInt(s);
} catch (NumberFormatException e) {
    return 0;
}
```

Lý do:

- Tạo exception tốn chi phí, vì phải ghi lại stack trace.
- Code khó đọc, ý đồ bị che giấu.
- Dễ vô tình bắt nhầm exception thật từ chỗ khác.

Với giá trị "có thể không có", dùng `Optional`, học ở phần 22, thay vì ném exception hoặc trả về `null`.

---

## 4.5 Ghi log exception

Trong ứng dụng thật, dùng thư viện log như SLF4J với Logback:

```java
private static final Logger log = LoggerFactory.getLogger(OrderService.class);

try {
    paymentClient.charge(order);
} catch (PaymentException e) {
    log.error("Thanh toán thất bại, orderId={}, amount={}", order.getId(), order.getTotal(), e);
    throw e;
}
```

Quy tắc:

- **Truyền `e` làm tham số cuối** để log có đủ stack trace. Viết `log.error("..." + e.getMessage())` sẽ mất stack trace.
- Kèm ngữ cảnh: id, tham số quan trọng.
- Không ghi thông tin nhạy cảm như mật khẩu, số thẻ.
- Chọn mức log đúng: `error` cho lỗi cần xử lý, `warn` cho bất thường nhưng tự phục hồi được.

---

## 4.6 Exception trong backend Spring

Luồng xử lý exception chuẩn trong REST API:

```text
Controller  ->  Service ném OrderNotFoundException
                    |
         @RestControllerAdvice bắt
                    |
         Trả về HTTP 404 với JSON lỗi thống nhất
```

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(NotFoundException.class)
    @ResponseStatus(HttpStatus.NOT_FOUND)
    public ErrorResponse handleNotFound(NotFoundException e) {
        return new ErrorResponse("NOT_FOUND", e.getMessage());
    }

    @ExceptionHandler(Exception.class)
    @ResponseStatus(HttpStatus.INTERNAL_SERVER_ERROR)
    public ErrorResponse handleOther(Exception e) {
        log.error("Lỗi không mong đợi", e);
        return new ErrorResponse("INTERNAL_ERROR", "Đã có lỗi xảy ra");
    }
}
```

Ánh xạ thường gặp:

| Exception | HTTP status |
|---|---|
| Dữ liệu đầu vào sai | 400 Bad Request |
| Chưa đăng nhập | 401 Unauthorized |
| Không có quyền | 403 Forbidden |
| Không tìm thấy | 404 Not Found |
| Xung đột, trùng dữ liệu | 409 Conflict |
| Lỗi không mong đợi | 500 Internal Server Error |

Lưu ý: mặc định `@Transactional` của Spring chỉ **rollback** khi gặp **unchecked exception**. Với checked exception, transaction vẫn commit, trừ khi cấu hình `rollbackFor`. Đây là thêm một lý do exception nghiệp vụ nên kế thừa `RuntimeException`.

Không trả stack trace hay thông điệp lỗi kỹ thuật cho client: lộ thông tin hệ thống.

---

## 4.7 Câu hỏi ôn tập

1. Nuốt exception là gì? Vì sao nguy hiểm?
2. Vì sao không nên `catch (Exception e)` ở mọi nơi? Chỗ nào thì hợp lý?
3. Fail fast là gì? Lợi ích?
4. Vì sao không dùng exception thay cho `if`?
5. Ghi log exception thế nào để không mất stack trace?
6. Mô tả luồng xử lý exception trong REST API Spring.
7. `@Transactional` rollback với loại exception nào theo mặc định?
