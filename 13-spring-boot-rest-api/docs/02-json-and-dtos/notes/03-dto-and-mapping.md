# 3. DTO và ánh xạ

## Mục lục

1. [Entity và DTO](#31-entity-và-dto)
2. [Lỗi thứ nhất: lộ dữ liệu](#32-lỗi-thứ-nhất-lộ-dữ-liệu)
3. [Lỗi thứ hai: gán trường tùy ý](#33-lỗi-thứ-hai-gán-trường-tùy-ý)
4. [Sửa bằng DTO](#34-sửa-bằng-dto)
5. [Request DTO và response DTO](#35-request-dto-và-response-dto)
6. [Ánh xạ ở đâu và bằng gì](#36-ánh-xạ-ở-đâu-và-bằng-gì)
7. [Đặt tên DTO](#37-đặt-tên-dto)
8. [Khi nào có thể bỏ qua DTO](#38-khi-nào-có-thể-bỏ-qua-dto)
9. [Câu hỏi ôn tập](#39-câu-hỏi-ôn-tập)

---

## 3.1 Entity và DTO

- **Entity** là lớp mô tả dữ liệu lưu trữ, thường ứng với một bảng. Ở module 15 nó sẽ có `@Entity`. Nó chứa mọi cột: mật khẩu đã băm, quyền, cờ nội bộ, thời điểm cập nhật.
- **DTO**, data transfer object, là lớp mô tả **dữ liệu đi qua API**: đúng những trường client được gửi lên hoặc được nhìn thấy.

```text
Client ◄──JSON──► Controller ◄──DTO──► Service ◄──Entity──► Cơ sở dữ liệu
                     │
                     └── ranh giới: chỉ DTO đi qua đây
```

Hai lớp này thay đổi vì những lý do khác nhau. Entity đổi khi cơ sở dữ liệu đổi. DTO đổi khi hợp đồng API đổi, và việc đó phải được thông báo cho client. Gộp làm một thì sửa bảng là vô tình sửa API.

---

## 3.2 Lỗi thứ nhất: lộ dữ liệu

Dùng thẳng entity làm thân request và giá trị trả về:

```java
public static class User {
    private Long id;
    private String username;
    private String passwordHash;
    private String role = "USER";
    // getter và setter cho mọi field
}

@PostMapping("/users-bad")
public User registerBad(@RequestBody User u) {
    u.setId(seq.incrementAndGet());
    u.setPasswordHash(hash(u.getPasswordHash()));
    users.put(u.getId(), u);
    return u;
}
```

Response trả về có cả `passwordHash`, kết quả thật:

```text
{"id":1,"username":"an","passwordHash":"$2a$10$56760663","role":"ADMIN"}
```

Mật khẩu đã băm vẫn là dữ liệu nhạy cảm: kẻ tấn công có thể dò ngược mật khẩu yếu bằng từ điển. Và đây chỉ là một endpoint. Mọi endpoint trả `User` đều lộ, kể cả endpoint viết sau này bởi người không biết chuyện.

---

## 3.3 Lỗi thứ hai: gán trường tùy ý

Nhìn lại kết quả trên: `"role":"ADMIN"`. Request gửi lên là:

```json
{"username":"an","passwordHash":"123456","role":"ADMIN"}
```

Entity có setter `setRole`, Jackson thấy khóa `role` trong JSON và gọi setter đó. Một người dùng vô danh vừa **tự cấp quyền quản trị** khi đăng ký. Lỗ hổng này gọi là **mass assignment**, gán hàng loạt: client gán được bất kỳ trường nào mà lớp có setter.

Lưu ý thêm: client phải gửi mật khẩu trong một trường tên là `passwordHash`. Tên trường của API bị quyết định bởi cách lưu trữ.

---

## 3.4 Sửa bằng DTO

```java
public record RegisterRequest(String username, String password) {}

public record UserResponse(Long id, String username, String role) {
    static UserResponse from(User u) {
        return new UserResponse(u.getId(), u.getUsername(), u.getRole());
    }
}

@PostMapping("/users")
public UserResponse register(@RequestBody RegisterRequest req) {
    User u = new User();
    u.setId(seq.incrementAndGet());
    u.setUsername(req.username());
    u.setPasswordHash(hash(req.password()));
    users.put(u.getId(), u);
    return UserResponse.from(u);
}
```

Gửi cùng kiểu tấn công. Kết quả thật:

```text
> curl -X POST localhost:8080/json/users -H "Content-Type: application/json" \
       -d '{"username":"binh","password":"123456","role":"ADMIN"}'
{"id":2,"username":"binh","role":"USER"}
```

- `role` trong request bị bỏ qua vì `RegisterRequest` không có trường đó. Quyền vẫn là `USER`.
- Response không có `passwordHash` vì `UserResponse` không có trường đó.
- Tên trường API là `password`, tự nhiên với client, tách khỏi tên cột `password_hash`.

Hai lỗ hổng được đóng không phải bằng cách nhớ thêm `@JsonIgnore` ở đúng chỗ, mà bằng **cấu trúc**: DTO chỉ chứa những gì được phép.

---

## 3.5 Request DTO và response DTO

Mỗi thao tác có thể có DTO riêng, vì mỗi thao tác cho phép những trường khác nhau:

| DTO | Trường | Vì sao |
|---|---|---|
| `CreateProductRequest` | `name`, `price`, `categoryId` | Client không chọn `id`, không chọn `createdAt` |
| `UpdateProductRequest` | `name`, `price` | Không cho đổi danh mục ở thao tác này |
| `ProductResponse` | `id`, `name`, `price`, `categoryName`, `createdAt` | Thêm tên danh mục cho tiện client |
| `ProductSummary` | `id`, `name`, `price` | Dùng trong danh sách, gọn hơn |

Response DTO có thể **gộp** dữ liệu từ nhiều entity, như `categoryName` lấy từ bảng danh mục. Đây là một lợi ích khác của DTO: hình dạng API phục vụ client, không bị trói vào hình dạng bảng.

---

## 3.6 Ánh xạ ở đâu và bằng gì

Ba cách viết phần chuyển đổi, từ đơn giản tới phức tạp:

**Method tĩnh trong DTO.** Gọn, đủ cho dự án nhỏ và khóa học:

```java
public record ProductResponse(Long id, String name, long price) {
    public static ProductResponse from(Product p) {
        return new ProductResponse(p.getId(), p.getName(), p.getPrice());
    }
}
```

**Lớp mapper riêng** là một `@Component`, khi ánh xạ cần bean khác như tra tên danh mục:

```java
@Component
public class ProductMapper {
    public ProductResponse toResponse(Product p) { ... }
    public Product toEntity(CreateProductRequest r) { ... }
}
```

**Thư viện sinh code** như MapStruct: viết interface, thư viện sinh code ánh xạ lúc biên dịch. Theo tài liệu của MapStruct, nó báo cảnh báo khi một trường đích không được ánh xạ, giúp phát hiện trường mới bị quên. Hợp với dự án lớn có nhiều DTO.

Ánh xạ nên đặt ở **tầng service hoặc ranh giới controller**, không để entity lọt ra controller rồi mới đổi. Quy tắc đơn giản: controller nhận DTO, trả DTO.

Tránh các thư viện ánh xạ bằng reflection lúc chạy như `BeanUtils.copyProperties` cho request: chúng chép mọi trường trùng tên, tức là đưa mass assignment quay lại.

---

## 3.7 Đặt tên DTO

| Hậu tố | Dùng cho |
|---|---|
| `...Request` | Thân request: `CreateOrderRequest`, `LoginRequest` |
| `...Response` | Thân response: `OrderResponse` |
| `...Summary`, `...Detail` | Hai mức chi tiết của cùng một tài nguyên |

Đặt DTO cạnh controller dùng nó, trong cùng package tính năng như phần 00 gợi ý.

---

## 3.8 Khi nào có thể bỏ qua DTO

- Đối tượng vốn chỉ để trả ra, không có gì nhạy cảm, không lưu trữ: ví dụ kết quả thống kê dựng từ một truy vấn.
- Bài tập, bản thử nghiệm.

Với mọi dữ liệu **đi vào** hệ thống và mọi lớp có liên quan tới lưu trữ, luôn dùng DTO. Chi phí là vài lớp record ngắn. Cái giá của việc bỏ qua là một lỗ hổng bảo mật.

---

## 3.9 Câu hỏi ôn tập

1. Entity và DTO khác nhau ở đâu? Vì sao chúng thay đổi vì những lý do khác nhau?
2. Trả thẳng entity `User` ra API gây ra hai lỗ hổng nào? Mô tả cách tấn công thứ hai.
3. DTO đóng hai lỗ hổng đó như thế nào? Vì sao nói đó là sửa bằng cấu trúc?
4. Vì sao thao tác tạo và thao tác sửa có thể cần hai DTO khác nhau?
5. So sánh ba cách viết phần ánh xạ. Vì sao không nên dùng `BeanUtils.copyProperties` cho request?
6. Khi nào bỏ qua DTO là chấp nhận được?
