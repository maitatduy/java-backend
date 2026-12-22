# 1. Jackson cơ bản

## Mục lục

1. [Jackson trong Spring Boot](#11-jackson-trong-spring-boot)
2. [Jackson chọn thuộc tính nào](#12-jackson-chọn-thuộc-tính-nào)
3. [Getter tính toán và getter boolean](#13-getter-tính-toán-và-getter-boolean)
4. [Class không có thuộc tính nào](#14-class-không-có-thuộc-tính-nào)
5. [Record](#15-record)
6. [Đọc JSON vào class không có constructor rỗng](#16-đọc-json-vào-class-không-có-constructor-rỗng)
7. [Các annotation hay dùng](#17-các-annotation-hay-dùng)
8. [Cấu hình chung](#18-cấu-hình-chung)
9. [Câu hỏi ôn tập](#19-câu-hỏi-ôn-tập)

---

## 1.1 Jackson trong Spring Boot

**Jackson** là thư viện chuyển đối tượng Java thành JSON, gọi là **serialize**, và ngược lại, gọi là **deserialize**. Starter web kéo Jackson về và tạo sẵn bean `ObjectMapper` như đã thấy ở phần 00.

```text
@RequestBody  : JSON  ──ObjectMapper.readValue──►  đối tượng Java
giá trị trả về: đối tượng Java ──ObjectMapper.writeValue──►  JSON
```

Spring gọi Jackson qua `MappingJackson2HttpMessageConverter`. Bạn hiếm khi gọi `ObjectMapper` trực tiếp trong controller, nhưng cần hiểu luật của nó để biết JSON trông thế nào.

---

## 1.2 Jackson chọn thuộc tính nào

Khi serialize, Jackson lấy:

- Mọi **getter public**: `getX()` thành thuộc tính `x`, `isX()` cho `boolean` thành `x`.
- Mọi **field public**.

Field private không có getter **không** được lấy.

```java
public static class Account {
    private Long id = 1L;
    private String username = "an";
    private String password = "secret123";
    private boolean active = true;
    private String note = null;
    public Long getId() { ... }
    public String getUsername() { ... }
    public String getPassword() { ... }
    public boolean isActive() { ... }
    public String getNote() { ... }
    public String getDisplayName() { return "@" + username; }
}
```

Kết quả thật:

```text
> curl localhost:8080/json/account
{"id":1,"username":"an","password":"secret123","active":true,"note":null,"displayName":"@an"}
```

Ba điều cần để ý:

1. `password` **bị trả ra ngoài** chỉ vì có getter. Ghi chú 3 xử lý triệt để chuyện này.
2. `note` là `null` vẫn xuất hiện. Ghi chú 2 bàn cách bỏ.
3. `displayName` không có field nào, nhưng có getter nên vẫn xuất hiện.

Class có field public và field private không getter:

```java
public static class PublicFields {
    public String name = "Bàn phím";
    private long price = 450000;
}
```

Kết quả thật:

```text
{"name":"Bàn phím"}
```

`price` biến mất mà không có lỗi nào.

---

## 1.3 Getter tính toán và getter boolean

| Method | Thuộc tính JSON |
|---|---|
| `getDisplayName()` | `displayName` |
| `isActive()` trả `boolean` | `active` |
| `getActive()` trả `Boolean` | `active` |
| `isActive()` trả `Boolean` | Không được nhận là getter, vì `is` chỉ dành cho `boolean` nguyên thủy |
| `hasStock()` | Không, chỉ `get` và `is` được nhận |

Getter tính toán tiện nhưng nguy hiểm: thêm một method `getXxx()` cho logic nội bộ là vô tình thêm một trường vào API. Đây là thêm một lý do dùng DTO.

---

## 1.4 Class không có thuộc tính nào

```java
public static class NoGetters {
    private String secret = "x";
}
```

Kết quả thật:

```text
> curl -i localhost:8080/json/no-getters
HTTP/1.1 406
{"timestamp":"...","status":406,"error":"Not Acceptable","path":"/json/no-getters"}
```

Log, kết quả thật:

```text
Resolved [HttpMessageNotAcceptableException: No acceptable representation]
```

Mã 406 rất dễ gây hiểu lầm: client đã gửi `Accept: */*` và không làm gì sai. Lý do thật là Jackson không tìm được thuộc tính nào để ghi, nên Spring kết luận không có converter nào phục vụ được kiểu này. Gặp 406 lạ khi trả một class tự viết, hãy kiểm tra getter trước.

---

## 1.5 Record

Record là lựa chọn mặc định cho dữ liệu đi qua API:

```java
public record Customer(Long id, String name, String phone) {}
```

- Jackson dùng các method truy cập `id()`, `name()`, `phone()` khi serialize.
- Jackson dùng constructor đầy đủ khi deserialize.
- Bất biến, có sẵn `equals`, `hashCode`, `toString`, ít code.

Record **không** có getter tính toán ngoài ý muốn, vì chỉ các thành phần khai báo trong ngoặc của record mới là thuộc tính. Thêm method `fullName()` vào record cũng không làm thay đổi JSON, vì nó không có tiền tố `get`.

---

## 1.6 Đọc JSON vào class không có constructor rỗng

```java
public static class NoDefaultCtor {
    private final String name;
    public NoDefaultCtor(String name) { this.name = name; }
    public String getName() { return name; }
}
```

Kết quả thật:

```text
> curl -X POST localhost:8080/json/no-default-ctor -H "Content-Type: application/json" -d '{"name":"x"}'
{"name":"x"}
```

Chạy được nhờ hai thứ Spring Boot bật sẵn: cờ biên dịch `-parameters` giữ tên tham số `name` trong file class, và module `jackson-module-parameter-names` dùng tên đó để khớp với khóa JSON. Ngoài Spring Boot, class này cần `@JsonCreator` và `@JsonProperty("name")` trên tham số.

---

## 1.7 Các annotation hay dùng

```java
@JsonPropertyOrder({"id", "fullName"})
@JsonInclude(JsonInclude.Include.NON_NULL)
public record Customer(@JsonProperty("fullName") String name,
                       Long id,
                       @JsonIgnore String internalCode,
                       String phone) {}
```

Với `new Customer("Nguyễn An", 7L, "C-007", null)`, kết quả thật:

```text
{"id":7,"fullName":"Nguyễn An"}
```

| Annotation | Tác dụng | Trong ví dụ |
|---|---|---|
| `@JsonProperty("fullName")` | Đổi tên thuộc tính trong JSON | `name` thành `fullName` |
| `@JsonIgnore` | Bỏ hẳn thuộc tính, cả khi đọc và ghi | `internalCode` biến mất |
| `@JsonInclude(NON_NULL)` | Bỏ thuộc tính có giá trị `null` | `phone` biến mất |
| `@JsonPropertyOrder` | Thứ tự thuộc tính | `id` lên đầu |
| `@JsonFormat` | Định dạng ngày giờ, số | Ghi chú 2 |
| `@JsonCreator` | Chỉ định constructor để đọc JSON | Mục 1.6 |

Đừng lạm dụng annotation để biến entity thành model của API. Mỗi annotation là một quy tắc API nằm lẫn trong lớp dữ liệu.

---

## 1.8 Cấu hình chung

Thay vì annotation trên từng class, đặt quy tắc chung bằng thuộc tính của Spring Boot:

```properties
spring.jackson.default-property-inclusion=non_null
spring.jackson.serialization.indent_output=true
spring.jackson.deserialization.fail-on-unknown-properties=true
spring.jackson.property-naming-strategy=SNAKE_CASE
spring.jackson.time-zone=Asia/Ho_Chi_Minh
```

Kết quả thật với `default-property-inclusion=non_null`, cùng đối tượng `Account` ở mục 1.2:

```text
{"id":1,"username":"an","password":"secret123","active":true,"displayName":"@an"}
```

`note` đã biến mất. Nhắc lại từ phần 00: chỉnh bằng thuộc tính hoặc customizer, đừng tự tạo `new ObjectMapper()`.

---

## 1.9 Câu hỏi ôn tập

1. Jackson lấy những gì của một object khi serialize?
2. Class có field private `price` không có getter. `price` có trong JSON không? Có lỗi không?
3. Vì sao method `getDisplayName()` làm thay đổi API? Record có gặp vấn đề này không?
4. Trả về một object không có getter nào thì nhận mã gì? Vì sao mã đó gây hiểu lầm?
5. Class chỉ có constructor có tham số vẫn đọc được JSON trong Spring Boot nhờ những gì?
6. Phân biệt `@JsonIgnore` và `@JsonInclude(NON_NULL)`.
