# 1. Bean Validation cơ bản

## Mục lục

1. [Vì sao cần validation](#11-vì-sao-cần-validation)
2. [Bean Validation và Hibernate Validator](#12-bean-validation-và-hibernate-validator)
3. [@Valid trên thân request](#13-valid-trên-thân-request)
4. [Các constraint hay dùng](#14-các-constraint-hay-dùng)
5. [@NotNull, @NotEmpty, @NotBlank](#15-notnull-notempty-notblank)
6. [null đi qua hầu hết constraint](#16-null-đi-qua-hầu-hết-constraint)
7. [Lỗi 400 mặc định](#17-lỗi-400-mặc-định)
8. [BindingResult](#18-bindingresult)
9. [Câu hỏi ôn tập](#19-câu-hỏi-ôn-tập)

---

## 1.1 Vì sao cần validation

Phần 02 đã cho thấy Jackson chấp nhận rất nhiều dữ liệu sai: thiếu trường thì thành `0` hoặc `null`, sai chữ hoa thì trường bị bỏ qua, chuỗi toàn khoảng trắng vẫn là chuỗi. Không có lớp kiểm tra nào, đơn hàng với số lượng 0 và tên sản phẩm `null` được tạo thành công với mã 200.

Validation là việc kiểm tra dữ liệu **ngay tại cửa vào**, trước khi chạm vào nghiệp vụ và cơ sở dữ liệu:

```text
JSON ──Jackson──► DTO ──Validation──► Controller ──► Service ──► DB
                        │
                        └── sai: dừng ở đây, trả 400
```

Hai lớp kiểm tra khác nhau, cả hai đều cần:

| Lớp | Kiểm tra | Ví dụ |
|---|---|---|
| Validation ở DTO | Hình dạng của dữ liệu, không cần tra cứu | Tên không rỗng, giá dương, email đúng dạng |
| Nghiệp vụ ở service | Cần dữ liệu khác hoặc trạng thái hệ thống | Sản phẩm còn hàng, email chưa được đăng ký |

Ràng buộc trong cơ sở dữ liệu như `NOT NULL`, `CHECK` ở module 00-sql là lớp bảo vệ cuối cùng, không thay thế cho validation: lỗi từ cơ sở dữ liệu thường thành 500 với thông báo khó hiểu cho client.

---

## 1.2 Bean Validation và Hibernate Validator

- **Jakarta Bean Validation** là một đặc tả: các annotation trong gói `jakarta.validation.constraints` và các interface.
- **Hibernate Validator** là bản cài đặt phổ biến nhất. Không liên quan gì tới Hibernate ORM ngoài cái tên.

Starter `spring-boot-starter-validation` kéo về cả hai. Starter web **không** kèm validation từ Spring Boot 2.3. Thiếu starter này, các annotation `@NotBlank` vẫn biên dịch được nếu có jar đặc tả, nhưng không có gì kiểm tra chúng.

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
```

---

## 1.3 @Valid trên thân request

```java
public record CreateProduct(
        @NotBlank String name,
        @NotNull @Positive BigDecimal price,
        @Size(max = 20) String sku,
        @Min(0) @Max(1000) Integer stock,
        @Email String contactEmail,
        @Pattern(regexp = "0[0-9]{9}") String phone,
        @FutureOrPresent LocalDate availableFrom) {}

@PostMapping("/products")
public ResponseEntity<CreateProduct> create(@Valid @RequestBody CreateProduct p) {
    return ResponseEntity.status(201).body(p);
}
```

Annotation đặt trên DTO chỉ là **mô tả**. Chính `@Valid` trên tham số mới kích hoạt việc kiểm tra. Cùng thân request sai, kết quả thật:

```text
> POST /val/products-no-valid  {"name":" ","price":-5}
{"name":" ","price":-5,"sku":null,...}  [201]

> POST /val/products           {"name":" ","price":-5,...}
{"timestamp":"...","status":400,"error":"Bad Request","path":"/val/products"}  [400]
```

Thiếu `@Valid`, một sản phẩm tên toàn khoảng trắng với giá âm được tạo thành công. Quên `@Valid` là lỗi rất hay gặp, vì code vẫn biên dịch và chạy đúng với dữ liệu hợp lệ.

Có thể dùng `@Validated` của Spring thay cho `@Valid`. Khác biệt duy nhất là `@Validated` nhận thêm danh sách groups, xem ghi chú 3.

---

## 1.4 Các constraint hay dùng

| Constraint | Áp dụng cho | Ý nghĩa |
|---|---|---|
| `@NotNull` | Mọi kiểu | Khác `null` |
| `@NotEmpty` | Chuỗi, collection, map, mảng | Khác `null` và có ít nhất một phần tử |
| `@NotBlank` | Chuỗi | Khác `null` và có ít nhất một ký tự khác khoảng trắng |
| `@Size(min, max)` | Chuỗi, collection | Độ dài hoặc số phần tử |
| `@Min`, `@Max` | Số nguyên, `BigDecimal` | Giới hạn giá trị |
| `@Positive`, `@PositiveOrZero` | Số | Lớn hơn 0, lớn hơn hoặc bằng 0 |
| `@DecimalMin("0.01")` | Số, chuỗi số | Giới hạn có phần lẻ |
| `@Digits(integer=10, fraction=2)` | Số | Số chữ số, hợp cho tiền |
| `@Email` | Chuỗi | Đúng dạng email |
| `@Pattern(regexp)` | Chuỗi | Khớp biểu thức chính quy, khớp **toàn bộ** chuỗi |
| `@Past`, `@Future`, `@PastOrPresent`, `@FutureOrPresent` | Ngày giờ | So với thời điểm hiện tại |
| `@Null` | Mọi kiểu | Phải là `null` |
| `@AssertTrue` | `boolean` | Phải là `true`, ví dụ đồng ý điều khoản |

Kết quả thật khi gửi giá trị sai cho mọi trường của `CreateProduct`, liệt kê theo tên trường:

```text
availableFrom : must be a date in the present or in the future
contactEmail  : must be a well-formed email address
name          : must not be blank
phone         : must match "0[0-9]{9}"
price         : must be greater than 0
sku           : size must be between 0 and 20
stock         : must be less than or equal to 1000
```

Validation chạy **hết** mọi constraint rồi báo tất cả lỗi một lần, không dừng ở lỗi đầu tiên. Client sửa một lần là xong, không phải gửi đi gửi lại.

---

## 1.5 @NotNull, @NotEmpty, @NotBlank

```java
public record Blank(@NotNull String a, @NotEmpty String b, @NotBlank String c) {}
```

Kết quả thật:

| Gửi | `a` `@NotNull` | `b` `@NotEmpty` | `c` `@NotBlank` |
|---|---|---|---|
| `{}` | lỗi | lỗi | lỗi |
| `""` | qua | lỗi | lỗi |
| `"  "` | qua | qua | lỗi |

Với chuỗi nhập từ người dùng như tên, tiêu đề, hầu như luôn dùng `@NotBlank`. `@NotEmpty` hợp với danh sách. `@NotNull` cho số, ngày, enum, đối tượng lồng nhau.

---

## 1.6 null đi qua hầu hết constraint

Kết quả thật: gửi `{"name":"Ban phim"}` thiếu mọi trường khác, chỉ có một lỗi:

```text
price : must not be null
```

`sku`, `stock`, `contactEmail`, `phone`, `availableFrom` đều `null` và **không** bị báo lỗi. Đây là quy ước của đặc tả: mọi constraint trừ nhóm `@NotNull`, `@NotEmpty`, `@NotBlank` coi `null` là hợp lệ. `@Email` nghĩa là "nếu có thì phải đúng dạng email", không phải "bắt buộc có email".

Vì vậy trường bắt buộc cần **hai** annotation: `@NotNull @Positive BigDecimal price`. Đây cũng là lý do phần 02 khuyên dùng kiểu bọc: `Integer stock` có thể `null` và được `@NotNull` bắt, còn `int stock` thiếu thì thành `0`, lọt qua cả `@NotNull` lẫn `@Min(0)`.

---

## 1.7 Lỗi 400 mặc định

Khi validation thất bại, Spring ném `MethodArgumentNotValidException`, và trả 400. Thân response mặc định, kết quả thật:

```json
{"timestamp":"2026-12-22T02:37:21.574+00:00","status":400,"error":"Bad Request","path":"/val/products"}
```

Thân này **không cho biết trường nào sai**. Client chỉ biết có gì đó không ổn. Thông tin chi tiết chỉ nằm trong log của server, kết quả thật:

```text
WARN ... DefaultHandlerExceptionResolver : Resolved [MethodArgumentNotValidException: Validation failed
for argument [0] in public ResponseEntity<...CreateProduct> ...create(...) with 7 errors:
[Field error in object 'createProduct' on field 'sku': rejected value [012345678901234567890]; ...
```

Trả danh sách lỗi theo trường về cho client là việc của phần 04 với `@RestControllerAdvice` và ProblemDetail.

---

## 1.8 BindingResult

Thêm tham số `BindingResult` **ngay sau** tham số có `@Valid`, Spring không ném ngoại lệ nữa mà đưa lỗi vào tham số đó:

```java
@PostMapping("/products-binding")
public Object createBinding(@Valid @RequestBody CreateProduct p, BindingResult br) {
    if (br.hasErrors()) {
        Map<String, String> errs = new TreeMap<>();
        br.getFieldErrors().forEach(e -> errs.put(e.getField(), e.getDefaultMessage()));
        return ResponseEntity.badRequest().body(errs);
    }
    return p;
}
```

Kết quả thật:

```text
{"availableFrom":"must be a date in the present or in the future","contactEmail":"must be a well-formed email address",
 "name":"must not be blank",...}  [400]
```

Lưu ý:

- Có `BindingResult` thì **bạn chịu trách nhiệm** kiểm tra. Quên `if (br.hasErrors())` thì dữ liệu sai đi thẳng vào nghiệp vụ, giống như không có `@Valid`.
- Phải viết lại đoạn chuyển lỗi ở mọi endpoint. Cách tốt hơn là để ngoại lệ được ném ra và xử lý tập trung một chỗ ở phần 04.

`BindingResult` hữu ích khi một endpoint cần xử lý lỗi theo cách riêng. Còn lại, nên dùng xử lý tập trung.

---

## 1.9 Câu hỏi ôn tập

1. Validation ở DTO và kiểm tra nghiệp vụ ở service khác nhau thế nào? Cho mỗi loại một ví dụ.
2. Thiếu `@Valid` trên tham số thì chuyện gì xảy ra? Vì sao lỗi này khó phát hiện?
3. Gửi `"  "` cho ba trường `@NotNull`, `@NotEmpty`, `@NotBlank`. Trường nào báo lỗi?
4. Vì sao `@Email String email` vẫn chấp nhận request không có email? Muốn bắt buộc thì làm gì?
5. Thân response 400 mặc định có cho client biết trường nào sai không? Thông tin đó nằm ở đâu?
6. Khi nào dùng `BindingResult`? Rủi ro của nó là gì?
