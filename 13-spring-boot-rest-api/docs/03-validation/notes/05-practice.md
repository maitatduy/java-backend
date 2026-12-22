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

Đặt code của phần này trong package `com.backend.springbootrestapi.validation`, mọi đường dẫn bắt đầu bằng `/val`.

```text
src/main/java/com/backend/springbootrestapi/
└── validation/
    ├── theory/
    │   ├── BasicValidationController.java
    │   ├── NestedValidationController.java
    │   ├── ParamValidationController.java
    │   ├── constraint/
    │   │   ├── VnPhone.java
    │   │   └── DateRange.java
    │   └── GroupsController.java
    └── exercises/
        ├── Ex01...java
        └── Ex10BrokenValidationController.java

src/main/resources/
└── ValidationMessages.properties
```

Quy tắc đặt tên và tổ chức:

- DTO request là record đặt cạnh controller dùng nó.
- Constraint tự viết đặt chung một package `constraint`, vì chúng được dùng lại ở nhiều tính năng.
- Mỗi constraint một file, validator là lớp lồng bên trong annotation hoặc một file riêng tên `...Validator`.

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `BasicValidationController.java` | Ghi chú 1 | Cùng DTO với và không có `@Valid`, đủ các constraint hay dùng, một endpoint dùng `BindingResult` |
| `NestedValidationController.java` | Ghi chú 2 | Đối tượng lồng nhau có và không có `@Valid`, `List<@Valid Item>`, thân request là mảng |
| `ParamValidationController.java` | Ghi chú 2 | `@PathVariable @Min(1)`, `@RequestParam @Max(100)` |
| `constraint/*` | Ghi chú 3 | Một constraint một trường, một constraint liên trường gắn lỗi vào đúng trường |
| `GroupsController.java` | Ghi chú 3 | `OnCreate`, `OnUpdate` kèm `Default` |
| `ValidationMessages.properties` | Ghi chú 4 | Khóa riêng và ghi đè khóa mặc định bằng tiếng Việt |

Gợi ý khi viết:

- Trong lúc học, dùng `BindingResult` để thấy danh sách lỗi ngay trong response. Phần 04 sẽ thay bằng xử lý tập trung.
- Bật `logging.level.org.springframework.web=DEBUG` khi muốn biết ngoại lệ nào được ném ra.

---

## 5.3 Lỗi thường gặp khi chạy

| Thông báo hoặc hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| Dữ liệu sai vẫn được 200 hoặc 201 | Quên `@Valid`, hoặc thiếu starter validation | Ghi chú 1 |
| Trường lồng nhau sai vẫn qua | Thiếu `@Valid` trên trường hoặc trong `List<...>` | Ghi chú 2 |
| Thiếu trường vẫn qua `@Email`, `@Min` | `null` hợp lệ với hầu hết constraint | Thêm `@NotNull` |
| `int` thiếu thành `0` và qua `@NotNull` | Kiểu nguyên thủy | Dùng `Integer` |
| 500 `ConstraintViolationException` | `@Validated` trên controller | Bỏ nó đi, ghi chú 2 |
| 500 `HV000074 ... does not contain a payload parameter` | Annotation tự viết thiếu thuộc tính bắt buộc | Thêm `message`, `groups`, `payload` |
| Constraint tự viết không chạy | `@Target` không có `FIELD` | Ghi chú 3 |
| Lỗi liên trường không thấy trong `getFieldErrors()` | Lỗi toàn cục | `addPropertyNode` |
| Constraint không ghi groups không chạy | `@Validated(OnUpdate.class)` thiếu `Default.class` | Ghi chú 3 |

---

## 5.4 Cách chạy

Chạy ứng dụng như phần 00. Thân request tiếng Việt nên gửi từ file để tránh lỗi bảng mã của dòng lệnh Windows:

```powershell
curl.exe -s -X POST localhost:8080/val/products -H "Content-Type: application/json" --data-binary "@product.json"
```

Thử ngôn ngữ của thông điệp:

```powershell
curl.exe -s -X POST localhost:8080/val/products -H "Content-Type: application/json" -H "Accept-Language: fr" -d "{}"
```

---

## 5.5 Bài tập

1. **Đăng ký tài khoản:** viết `RegisterRequest` gồm `username` 4 đến 20 ký tự chỉ chữ thường và số, `email` bắt buộc, `password` ít nhất 8 ký tự, `age` từ 16, `acceptTerms` phải là `true`. Gửi một request sai mọi trường và chụp lại danh sách lỗi.
2. **Ba loại rỗng:** với `@NotNull`, `@NotEmpty`, `@NotBlank`, gửi bốn giá trị: thiếu, `""`, `"  "`, `"a"`. Lập bảng kết quả rồi so với mục 1.5 của ghi chú 1.
3. **null đi qua:** với `@Email String email` và `@Min(1) int quantity`, gửi request thiếu cả hai trường. Giải thích kết quả rồi sửa để cả hai thành bắt buộc.
4. **Đơn hàng lồng nhau:** viết `CreateOrderRequest` có `Address shipping` và `List<OrderLine> lines`. Gửi request sai ở mọi cấp, đầu tiên khi chưa có `@Valid` nào trên trường, sau đó khi đã có đủ. So sánh hai danh sách lỗi.
5. **Tham số:** viết `GET /val/products` nhận `page` từ 0 và `size` từ 1 tới 100, `GET /val/products/{id}` với `id` từ 1. Thử các giá trị biên, rồi thử đặt `@Validated` lên controller và ghi lại mã trạng thái thay đổi thế nào.
6. **Constraint tự viết:** viết `@Sku` kiểm tra mã sản phẩm dạng hai chữ cái in hoa, dấu gạch ngang, bốn chữ số, ví dụ `KB-0001`. Thông điệp lấy từ `ValidationMessages.properties`.
7. **Liên trường:** viết `@PasswordsMatch` cho `ChangePasswordRequest(newPassword, confirmPassword)`, lỗi gắn vào `confirmPassword`. Kiểm tra lỗi nằm trong `getFieldErrors()`.
8. **Groups và hai DTO:** viết `ProductForm` dùng groups cho tạo và sửa. Sau đó viết lại bằng `CreateProductRequest` và `UpdateProductRequest`. Nhận xét cách nào dễ đọc hơn.
9. **Thông điệp tiếng Việt:** ghi đè thông điệp của mọi constraint đã dùng trong các bài trên. Gửi lại request ở bài 1 với `Accept-Language` là `vi`, `fr`, không gửi, và ghi lại kết quả.
10. **Tìm lỗi:** đoạn code dưới đây có đúng năm lỗi về validation. Tìm và sửa cả năm.

```java
public record ShippingAddress(@NotBlank String city, @NotBlank String street) {}

public record CreateShipmentRequest(
        @NotBlank String receiver,
        @Email String email,                   // bắt buộc
        @Min(1) int weightGrams,               // bắt buộc
        ShippingAddress address,               // bắt buộc, phải hợp lệ
        @Pattern(regexp = "0[0-9]{9}") String phone) {}

@RestController
@Validated
@RequestMapping("/val/shipments")
public class Ex10BrokenValidationController {
    @PostMapping
    public String create(@RequestBody CreateShipmentRequest req) {
        return "created";
    }

    @GetMapping("/{id}")
    public String get(@PathVariable @Min(1) long id) {
        return "id=" + id;
    }
}
```

Gợi ý: thứ kích hoạt validation, trường bắt buộc và `null`, kiểu nguyên thủy, đối tượng lồng nhau, annotation trên class.

---

## 5.6 Tự kiểm tra

Sau khi hoàn thành, bạn nên tự trả lời được mà không cần xem tài liệu:

- Validation ở DTO khác kiểm tra nghiệp vụ thế nào, và vì sao vẫn cần ràng buộc trong cơ sở dữ liệu.
- Vì sao một trường bắt buộc cần cả `@NotNull` và constraint về giá trị.
- Cách validate đối tượng lồng nhau, danh sách, tham số đường dẫn, và ba ngoại lệ tương ứng.
- Cách viết constraint tự viết, constraint liên trường, và hai lỗi dễ mắc khi viết annotation.
- Cách đưa thông điệp tiếng Việt vào ứng dụng và thứ tự tra cứu thông điệp.
