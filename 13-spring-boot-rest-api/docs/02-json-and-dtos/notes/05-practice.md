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

Đặt code của phần này trong package `com.backend.springbootrestapi.json`, mọi đường dẫn bắt đầu bằng `/json`.

```text
src/main/java/com/backend/springbootrestapi/
└── json/
    ├── theory/
    │   ├── JacksonRulesController.java
    │   ├── TimeAndNumberController.java
    │   ├── user/
    │   │   ├── User.java
    │   │   ├── RegisterRequest.java
    │   │   ├── UserResponse.java
    │   │   └── UserController.java
    │   └── order/
    │       ├── Order.java
    │       ├── OrderItem.java
    │       ├── OrderResponse.java
    │       └── OrderController.java
    └── exercises/
        ├── Ex01...java
        └── Ex10BrokenDtoController.java
```

Quy tắc đặt tên và tổ chức:

- Lớp mô phỏng entity như `User`, `Order` là class thường có getter và setter, giống entity JPA sau này. DTO là record.
- Mỗi tính năng một package con chứa cả entity, DTO và controller của nó.
- Không đặt cấu hình Jackson toàn cục cho cả ứng dụng chỉ để làm một bài tập. Dùng annotation trên lớp, hoặc chạy với tham số `--spring.jackson...` để thử rồi bỏ.

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `JacksonRulesController.java` | Ghi chú 1 | Class có getter, getter tính toán, `isX`, field public, field private không getter, class không có thuộc tính nào |
| `TimeAndNumberController.java` | Ghi chú 2 | Đủ bảy kiểu ngày giờ, `@JsonFormat`, `BigDecimal` và `double`, `Long` lớn dạng số và dạng chuỗi |
| `user/*` | Ghi chú 3 | Endpoint dùng entity gây lộ dữ liệu và gán quyền, và endpoint dùng DTO đã sửa |
| `order/*` | Ghi chú 4 | Quan hệ hai chiều gây JSON hỏng, rồi sửa bằng `OrderResponse` |

Gợi ý khi viết:

- Giữ cả phiên bản lỗi và phiên bản đúng ở hai đường dẫn khác nhau như `/json/users-bad` và `/json/users`, để so sánh trực tiếp.
- Kiểm tra JSON có hợp lệ không bằng cách lưu ra file với `curl -o` rồi đọc bằng một công cụ khác, vì trình duyệt và `curl` vẫn in được JSON hỏng.

---

## 5.3 Lỗi thường gặp khi chạy

| Thông báo hoặc hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| 406 khi trả một class tự viết | Class không có getter public nào | Thêm getter hoặc đổi sang record |
| Trường biến mất khỏi JSON | Field private không có getter | Ghi chú 1 |
| `Java 8 date/time type ... not supported` | Tự tạo `ObjectMapper` mới | Dùng bean của Spring Boot |
| `Cannot deserialize value of type LocalDate from String "25/12/2026"` | Client gửi sai định dạng | Dùng ISO `2026-12-25` |
| `not one of the values accepted for Enum class` | Sai chữ hoa hoặc giá trị lạ | Gửi đúng tên hằng |
| `Document nesting depth (1001) exceeds the maximum allowed` | Quan hệ hai chiều | DTO |
| `Unrecognized field "..."` | Đã bật `fail-on-unknown-properties` và client gửi trường lạ | Sửa client, hoặc bỏ cờ |

---

## 5.4 Cách chạy

Chạy ứng dụng như phần 00. Thử một cấu hình Jackson mà không sửa file:

```powershell
java -jar target/spring-boot-rest-api-1.0-SNAPSHOT.jar --spring.jackson.default-property-inclusion=non_null
```

Kiểm tra một response có phải JSON hợp lệ không, ví dụ bằng PowerShell:

```powershell
curl.exe -s -o loop.json localhost:8080/json/order-loop
Get-Content loop.json -Raw | ConvertFrom-Json
```

Lệnh thứ hai báo lỗi nếu JSON hỏng.

---

## 5.5 Bài tập

1. **Đoán JSON:** viết class `Employee` có field private `salary` không getter, getter `getFullName()` ghép họ tên, `isManager()` trả `boolean`, `isRemote()` trả `Boolean`, method `hasCar()`. Viết ra giấy JSON dự đoán, rồi chạy và so sánh.
2. **Annotation:** viết record `ProductView` dùng `@JsonProperty`, `@JsonIgnore`, `@JsonInclude(NON_NULL)`, `@JsonPropertyOrder`. Chứng minh từng annotation có tác dụng bằng hai lần gọi, có và không có annotation.
3. **Ngày giờ:** viết endpoint trả về cùng một thời điểm bằng bảy kiểu ở mục 2.1 của ghi chú 2. Viết thêm endpoint nhận `OffsetDateTime` và trả lại, gửi vào giờ `+09:00` và ghi lại giờ nhận được.
4. **Số lớn:** viết endpoint trả id `9007199254740993` dạng số và dạng chuỗi. Dùng Node.js hoặc công cụ của trình duyệt để `JSON.parse` và chứng minh dạng số bị sai lệch.
5. **Lộ dữ liệu:** viết entity `Customer` có `passwordHash`, `internalNote`, `creditLimit`. Viết endpoint `GET /json/customers/{id}` trả thẳng entity, liệt kê những gì bị lộ. Sửa bằng `CustomerResponse`.
6. **Gán trường tùy ý:** với entity ở bài 5, viết endpoint `PUT /json/customers/{id}` nhận thẳng entity. Chứng minh client tự tăng được `creditLimit`. Sửa bằng `UpdateCustomerRequest` chỉ có `name` và `phone`.
7. **Ép kiểu:** với record có `int quantity`, gửi `"3"`, `3.9`, `null`, `true`, `"ba"`, và không gửi. Lập bảng kết quả. Sau đó đổi sang `Integer` và bật các cờ nghiêm ngặt ở ghi chú 4, lập lại bảng.
8. **Quan hệ hai chiều:** viết `Order` và `OrderItem` trỏ lẫn nhau. Ghi lại mã trạng thái, kích thước thân và dòng log. Sửa lần lượt bằng ba cách ở mục 4.6 của ghi chú 4.
9. **Mapper:** viết `ProductMapper` là một `@Component` chuyển `Product` thành `ProductResponse`, trong đó `categoryName` được tra từ một `CategoryStore`. So sánh với cách dùng method tĩnh `from`.
10. **Tìm lỗi:** đoạn code dưới đây có đúng năm lỗi về JSON và DTO. Tìm và sửa cả năm.

```java
public class Account {
    private Long id;
    private String email;
    private String passwordHash;
    private boolean admin;
    private double balance;
    private Long externalId;          // giá trị tới 2^60
    private LocalDateTime createdAt;  // thời điểm tạo tài khoản
    // getter và setter cho mọi field
}

@RestController
@RequestMapping("/json/accounts")
public class Ex10BrokenDtoController {
    @PostMapping
    public Account create(@RequestBody Account account) {
        return store.save(account);
    }

    @GetMapping("/{id}")
    public Account get(@PathVariable long id) {
        return store.find(id);
    }
}
```

Gợi ý: những gì bị lộ ra, những gì client tự gán được, kiểu cho tiền, số lớn với giao diện JavaScript, kiểu cho thời điểm.

---

## 5.6 Tự kiểm tra

Sau khi hoàn thành, bạn nên tự trả lời được mà không cần xem tài liệu:

- Jackson chọn thuộc tính nào khi ghi, và vì sao getter thừa làm thay đổi API.
- Kiểu Java nào cho ngày, cho thời điểm, cho tiền, cho id lớn, và JSON tương ứng của chúng.
- Hai lỗ hổng khi dùng entity làm model của API, và vì sao DTO sửa được bằng cấu trúc.
- Các trường hợp Jackson lặng lẽ chấp nhận dữ liệu sai, và cách bật chế độ nghiêm ngặt.
- Vì sao quan hệ hai chiều cho ra mã 200 với JSON hỏng, và cách tránh.
