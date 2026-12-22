# 2. Lồng nhau và tham số

## Mục lục

1. [Đối tượng lồng nhau không tự được kiểm tra](#21-đối-tượng-lồng-nhau-không-tự-được-kiểm-tra)
2. [@Valid trên trường và trong danh sách](#22-valid-trên-trường-và-trong-danh-sách)
3. [Đường dẫn của lỗi](#23-đường-dẫn-của-lỗi)
4. [Thân request là một danh sách](#24-thân-request-là-một-danh-sách)
5. [Validate @PathVariable và @RequestParam](#25-validate-pathvariable-và-requestparam)
6. [Bẫy @Validated trên class](#26-bẫy-validated-trên-class)
7. [Hai loại ngoại lệ](#27-hai-loại-ngoại-lệ)
8. [Câu hỏi ôn tập](#28-câu-hỏi-ôn-tập)

---

## 2.1 Đối tượng lồng nhau không tự được kiểm tra

```java
public record Address(@NotBlank String city, @NotBlank String street) {}
public record Item(@NotNull Long productId, @Positive int quantity) {}

public record OrderNoCascade(@NotBlank String customer, Address address, List<Item> items) {}
```

Gửi một đơn hàng có địa chỉ rỗng và dòng hàng sai, kết quả thật:

```text
> POST /val/orders-no-cascade
  {"customer":"An","address":{"city":"","street":""},"items":[{"productId":null,"quantity":0}]}
ok
```

**Không có lỗi nào.** `Address` và `Item` có đủ constraint, nhưng validation chỉ kiểm tra các trường của chính `OrderNoCascade`. Nó không tự đi vào đối tượng con.

---

## 2.2 @Valid trên trường và trong danh sách

```java
public record OrderCascade(
        @NotBlank String customer,
        @NotNull @Valid Address address,
        @NotEmpty List<@Valid Item> items,
        List<@NotBlank String> tags) {}
```

- `@Valid` trên trường: đi vào kiểm tra đối tượng con.
- `List<@Valid Item>`: đi vào kiểm tra từng phần tử. Annotation đặt **bên trong** dấu ngoặc nhọn, gọi là container element constraint.
- `List<@NotBlank String>`: kiểm tra từng chuỗi trong danh sách.
- `@NotNull`, `@NotEmpty` vẫn cần, vì `@Valid` trên một trường `null` không làm gì cả.

---

## 2.3 Đường dẫn của lỗi

Cùng request ở mục 2.1, thêm `"tags":["ok",""]`. Kết quả thật:

```text
address.city      : must not be blank
address.street    : must not be blank
items[0].productId: must not be null
items[0].quantity : must be greater than 0
tags[1]           : must not be blank
```

Tên trường là một **đường dẫn**: `items[0].quantity` nghĩa là trường `quantity` của phần tử đầu tiên. Client có thể dùng đường dẫn này để tô đỏ đúng ô nhập trên giao diện.

Gửi `{"customer":"An","items":[]}`, kết quả thật:

```text
address : must not be null
items   : must not be empty
```

---

## 2.4 Thân request là một danh sách

Khi thân request là một mảng JSON, tham số là `List<Item>`. Đặt `@Valid` trước `List` không có tác dụng với từng phần tử. Cách đúng:

```java
@PostMapping("/items")
public String valid(@RequestBody @NotEmpty List<@Valid Item> items) { ... }
```

Kết quả thật:

| Endpoint | Gửi | Kết quả |
|---|---|---|
| Không có constraint | `[{"productId":null,"quantity":0}]` | `ok 1`, 200 |
| `@NotEmpty List<@Valid Item>` | `[{"productId":null,"quantity":0}]` | 400 |
| `@NotEmpty List<@Valid Item>` | `[]` | 400 |

Log, kết quả thật: `HandlerMethodValidationException: 400 BAD_REQUEST "Validation failure"`. Đây là ngoại lệ thứ hai, khác `MethodArgumentNotValidException`, xem mục 2.7.

Theo tài liệu Spring Framework, việc kiểm tra constraint đặt trực tiếp trên tham số như thế này có sẵn từ bản 6.1, tức Spring Boot 3.2. Ở bản cũ hơn phải đặt `@Validated` trên class.

---

## 2.5 Validate @PathVariable và @RequestParam

Constraint đặt thẳng lên tham số:

```java
@GetMapping("/items/{id}")
public String item(@PathVariable @Min(1) long id,
                   @RequestParam(defaultValue = "20") @Max(100) int size) {
    return "id=" + id + " size=" + size;
}
```

Kết quả thật:

| Request | Kết quả |
|---|---|
| `/val/items/5` | `id=5 size=20`, 200 |
| `/val/items/0` | 400 |
| `/val/items/5?size=500` | 400 |

Log cho cả hai trường hợp 400, kết quả thật: `HandlerMethodValidationException`. Giới hạn `size` như vậy rất nên làm: không có nó, client gửi `size=1000000` là bắt server đọc một triệu dòng.

---

## 2.6 Bẫy @Validated trên class

Nhiều bài viết cũ hướng dẫn đặt `@Validated` lên controller để validate tham số. Làm theo trên Spring Boot 3.5:

```java
@RestController
@Validated
@RequestMapping("/val2")
public class ValidatedController {
    @GetMapping("/items/{id}")
    public String item(@PathVariable @Min(1) long id) { return "id=" + id; }
}
```

Kết quả thật:

```text
> curl localhost:8080/val2/items/0
{"timestamp":"...","status":500,"error":"Internal Server Error","path":"/val2/items/0"}

ERROR ... Servlet.service() ... threw exception [Request processing failed:
jakarta.validation.ConstraintViolationException: item.id: must be greater than or equal to 1]
```

Cùng một lỗi của client, endpoint ở mục 2.5 trả 400, endpoint này trả **500**. Lý do: `@Validated` trên class bật cơ chế proxy AOP kiểm tra method, chạy **trước** cơ chế có sẵn của Spring MVC. Nó ném `ConstraintViolationException`, ngoại lệ chung của Bean Validation mà Spring MVC không biết đổi thành 400.

Quy tắc cho Spring Boot 3.2 trở lên: **không** đặt `@Validated` trên controller. Nếu dự án cũ đã có, phải tự xử lý `ConstraintViolationException` ở phần 04.

`@Validated` trên class vẫn có chỗ dùng: ở **service**, để validate tham số của method service. Ở đó `ConstraintViolationException` là đúng, vì service không biết gì về HTTP.

---

## 2.7 Hai loại ngoại lệ

| Ngoại lệ | Khi nào | Mã mặc định |
|---|---|---|
| `MethodArgumentNotValidException` | `@Valid` trên một đối tượng `@RequestBody`, `@ModelAttribute` | 400 |
| `HandlerMethodValidationException` | Constraint đặt trực tiếp lên tham số: `@PathVariable`, `@RequestParam`, `List<@Valid ...>` | 400 |
| `ConstraintViolationException` | `@Validated` trên class, proxy AOP | **500** |

Khi viết xử lý lỗi tập trung ở phần 04, phải xử lý cả ba, nếu không client nhận được những định dạng lỗi khác nhau tùy theo cách đặt annotation.

---

## 2.8 Câu hỏi ôn tập

1. Vì sao `Address` có `@NotBlank` mà địa chỉ rỗng vẫn được chấp nhận?
2. Viết khai báo trường cho một danh sách dòng hàng bắt buộc, không rỗng, mỗi dòng phải hợp lệ.
3. Đường dẫn lỗi `items[2].quantity` nghĩa là gì? Client dùng nó làm gì?
4. Validate thân request là một mảng JSON thế nào?
5. Vì sao đặt `@Validated` lên controller lại làm lỗi của client thành 500?
6. Kể tên ba ngoại lệ validation và khi nào mỗi cái được ném ra.
