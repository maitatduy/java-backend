# 4. Lỗi phân quyền hay gặp

## Mục lục

1. [Đổi id để đọc dữ liệu người khác](#41-đổi-id-để-đọc-dữ-liệu-người-khác)
2. [Kiểm tra ở tầng dữ liệu](#42-kiểm-tra-ở-tầng-dữ-liệu)
3. [Advice nuốt lỗi 403](#43-advice-nuốt-lỗi-403)
4. [403 hay 404](#44-403-hay-404)
5. [Tin dữ liệu từ client](#45-tin-dữ-liệu-từ-client)
6. [Danh sách kiểm tra](#46-danh-sách-kiểm-tra)
7. [Câu hỏi ôn tập](#47-câu-hỏi-ôn-tập)

---

## 4.1 Đổi id để đọc dữ liệu người khác

Lỗi phân quyền phổ biến nhất:

```java
@GetMapping("/orders/{id}")
public Order get(@PathVariable long id) {
    return orders.findById(id);   // chỉ cần đăng nhập
}
```

`alice` gọi `/orders/1`, thấy đơn của mình, rồi thử `/orders/2`, `/orders/3`. Quy tắc URL `authenticated()` cho qua hết. Lỗi này có tên IDOR, Insecure Direct Object Reference, thuộc nhóm "Broken Access Control" đứng đầu OWASP Top 10.

Ghi chú 3 sửa bằng `@PostAuthorize`. Kết quả thật: `alice` đọc đơn 2 nhận 403.

---

## 4.2 Kiểm tra ở tầng dữ liệu

Cách chắc chắn hơn: truy vấn luôn kèm điều kiện chủ sở hữu.

```java
public Order get(long id, String currentUser) {
    return repo.findByIdAndOwner(id, currentUser)
               .orElseThrow(() -> new OrderNotFoundException(id));
}
```

| Cách | Ưu | Nhược |
|---|---|---|
| `@PostAuthorize` | Tách quy tắc khỏi logic | Đã tải dữ liệu, quên annotation là hở |
| Lọc trong truy vấn | Không bao giờ tải dữ liệu của người khác, danh sách cũng đúng | Phải nhớ truyền user ở mọi truy vấn |

Với danh sách như "đơn hàng của tôi", luôn lọc trong truy vấn. Phân trang ở phần 05 module 13 cũng chỉ đúng khi lọc ở cơ sở dữ liệu.

---

## 4.3 Advice nuốt lỗi 403

Ứng dụng của module 13 có advice bắt mọi lỗi để không lộ stack trace:

```java
@RestControllerAdvice
public class CatchAllAdvice {
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ProblemDetail> all(Exception e) { ... 500 ... }
}
```

Kết quả thật khi có advice này:

| Request | User | Mã |
|---|---|---|
| `GET /z/orders/2`, chặn bằng `@PostAuthorize` | `alice` | **500**, `"detail":"AuthorizationDeniedException"` |
| `GET /z/admin/stats`, chặn bằng quy tắc URL | `alice` | 403 |

Lỗi của `@PreAuthorize` và `@PostAuthorize` xảy ra trong controller, advice bắt được và biến thành 500. Lỗi của quy tắc URL xảy ra trong filter, advice không thấy.

Hậu quả: giao diện báo "lỗi máy chủ", hệ thống giám sát báo động giả, và log đầy lỗi 500.

Cách sửa, thêm handler riêng trong advice để nó được chọn trước handler chung:

```java
@ExceptionHandler(AccessDeniedException.class)
public ResponseEntity<ProblemDetail> denied(AccessDeniedException e) {
    return ResponseEntity.status(403)
            .body(ProblemDetail.forStatusAndDetail(HttpStatus.FORBIDDEN, "Không có quyền"));
}
```

Kết quả thật sau khi thêm handler, advice bắt `Exception` vẫn còn: `alice` đọc đơn 2 nhận 403 `{"title":"Forbidden","status":403,"detail":"Không có quyền", ...}`.

`AuthorizationDeniedException` là lớp con của `AccessDeniedException`. Theo tài liệu, có thể ném lại ngoại lệ để `ExceptionTranslationFilter` xử lý như với quy tắc URL. Cùng nguyên tắc cho `AuthenticationException`.

---

## 4.4 403 hay 404

`alice` đọc đơn của `bob`:

| Trả | Lộ gì |
|---|---|
| 403 | Đơn số 2 **tồn tại**, chỉ là không phải của bạn |
| 404 | Không lộ gì |

Với dữ liệu riêng tư như đơn hàng, hồ sơ bệnh án, tin nhắn, trả **404**: với `alice`, đơn của người khác coi như không tồn tại. Cách lọc trong truy vấn ở mục 4.2 tự nhiên cho kết quả này.

Với chức năng như trang admin, trả 403: biết trang admin tồn tại không có hại, và 403 giúp người dùng hiểu vì sao không vào được.

---

## 4.5 Tin dữ liệu từ client

```java
// sai
@PostMapping("/orders")
public Order create(@RequestBody CreateOrder in) {
    return orders.create(in.ownerId(), in.items());   // ownerId do client gửi
}

// đúng
@PostMapping("/orders")
public Order create(@RequestBody CreateOrder in, Authentication auth) {
    return orders.create(auth.getName(), in.items());
}
```

| Không tin | Lấy từ |
|---|---|
| `ownerId`, `userId` trong thân request | `Authentication` |
| `role`, `isAdmin` trong thân request khi đăng ký | Gán mặc định ở server |
| Giá tiền, giảm giá | Tính lại ở server |

DTO của module 13 chỉ nên có trường mà client **được phép** đặt. Nhận thẳng entity từ request cho phép client gửi thêm `"role":"ADMIN"`, gọi là mass assignment.

---

## 4.6 Danh sách kiểm tra

| Câu hỏi | Nếu không |
|---|---|
| `anyRequest()` có phải `authenticated()` hay `denyAll()`? | Endpoint mới mặc định mở |
| Mọi endpoint có id đều kiểm tra chủ sở hữu? | IDOR |
| Danh sách có lọc theo user trong truy vấn? | Lộ dữ liệu người khác |
| Advice có handler riêng cho `AccessDeniedException`? | 403 thành 500 |
| `@PreAuthorize` có nằm trên method được gọi qua proxy? | Bị bỏ qua |
| `hasRole` và `hasAuthority` dùng đúng với cách lưu? | 403 với cả người có quyền |
| Có test cho từng cặp endpoint và loại user? | Mọi lỗi trên chỉ lộ khi bị tấn công |

---

## 4.7 Câu hỏi ôn tập

1. IDOR là gì? Cho một ví dụ trong API bán hàng.
2. So sánh `@PostAuthorize` với lọc trong truy vấn.
3. Vì sao advice bắt `Exception` biến lỗi phân quyền thành 500? Vì sao lỗi của quy tắc URL không bị ảnh hưởng?
4. Khi nào trả 404 thay vì 403?
5. Vì sao không được lấy `ownerId` từ thân request?
6. Mass assignment là gì? DTO giúp tránh nó thế nào?
