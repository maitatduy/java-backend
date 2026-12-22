# 1. OpenAPI và springdoc

## Mục lục

1. [Vì sao cần tài liệu API](#11-vì-sao-cần-tài-liệu-api)
2. [OpenAPI và Swagger](#12-openapi-và-swagger)
3. [Thêm springdoc](#13-thêm-springdoc)
4. [Tài liệu được sinh ra](#14-tài-liệu-được-sinh-ra)
5. [Annotation mô tả](#15-annotation-mô-tả)
6. [Validation thành ràng buộc trong tài liệu](#16-validation-thành-ràng-buộc-trong-tài-liệu)
7. [Mô tả lỗi cho đúng](#17-mô-tả-lỗi-cho-đúng)
8. [Lọc đường dẫn và thông tin chung](#18-lọc-đường-dẫn-và-thông-tin-chung)
9. [Code trước hay đặc tả trước](#19-code-trước-hay-đặc-tả-trước)
10. [Câu hỏi ôn tập](#110-câu-hỏi-ôn-tập)

---

## 1.1 Vì sao cần tài liệu API

Người viết giao diện, ứng dụng di động, hay nhóm khác gọi API của bạn cần biết: có những endpoint nào, gửi gì, nhận gì, lỗi nào có thể xảy ra. Tài liệu viết tay trong một file Word sẽ lệch khỏi code sau vài tuần. Tài liệu tốt được **sinh ra từ code** và cập nhật mỗi lần build.

---

## 1.2 OpenAPI và Swagger

- **OpenAPI** là một đặc tả: một file JSON hoặc YAML mô tả toàn bộ API theo cấu trúc chuẩn. Bản mới nhất là 3.1.
- **Swagger** là bộ công cụ quanh đặc tả đó. Swagger UI biến file OpenAPI thành trang web cho phép đọc và gọi thử API. Trước bản 3, đặc tả cũng tên là Swagger, nên hai tên hay bị dùng lẫn.
- **springdoc-openapi** là thư viện đọc controller của Spring rồi sinh file OpenAPI, kèm sẵn Swagger UI.

Từ file OpenAPI, các công cụ có thể sinh code client cho TypeScript, Kotlin, Swift, nhập vào Postman, hay kiểm tra request trong API gateway.

---

## 1.3 Thêm springdoc

```xml
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>2.8.9</version>
</dependency>
```

springdoc không thuộc Spring nên không được Spring Boot quản lý phiên bản, phải ghi `version`. Theo tài liệu springdoc, nhánh 2.x dành cho Spring Boot 3, nhánh 3.x dành cho Spring Boot 4.

Không cần cấu hình gì thêm. Kết quả thật:

```text
> curl -I localhost:8080/swagger-ui.html
HTTP/1.1 302
Location: /swagger-ui/index.html

> curl -I localhost:8080/swagger-ui/index.html
HTTP/1.1 200
```

| Đường dẫn | Nội dung |
|---|---|
| `/v3/api-docs` | Đặc tả OpenAPI dạng JSON |
| `/v3/api-docs.yaml` | Dạng YAML |
| `/swagger-ui.html` | Chuyển tới Swagger UI |

---

## 1.4 Tài liệu được sinh ra

Với controller sách không có annotation nào của springdoc, đặc tả vẫn có đủ đường dẫn, phương thức, tham số, kiểu thân request và response. Kết quả thật, phần đầu của `/v3/api-docs`:

```json
{"openapi":"3.1.0","info":{"title":"OpenAPI definition","version":"v0"}, "paths": { ... }}
```

springdoc đọc `@GetMapping`, `@PathVariable`, `@RequestBody`, kiểu record trả về, và dựng phần `components.schemas` cho mọi DTO. Tiêu đề `OpenAPI definition` và phiên bản `v0` là mặc định, mục 1.8 sửa chúng.

---

## 1.5 Annotation mô tả

```java
@RestController
@RequestMapping("/api/v1/books")
@Tag(name = "Sách", description = "Quản lý sách trong cửa hàng")
public class DocsController {

    @Operation(summary = "Lấy một cuốn sách theo id")
    @ApiResponse(responseCode = "200", description = "Tìm thấy")
    @ApiResponse(responseCode = "404", description = "Không tìm thấy")
    @GetMapping("/{id}")
    public ResponseEntity<Book> get(@Parameter(description = "Id của sách") @PathVariable long id) { ... }
}
```

Kết quả thật, mô tả của endpoint trong đặc tả:

```json
{"tags":["Sách"],"summary":"Lấy một cuốn sách theo id","operationId":"get_3",
 "parameters":[{"name":"id","in":"path","description":"Id của sách","required":true,
                "schema":{"type":"integer","format":"int64"}}],
 "responses":{"200":{"description":"Tìm thấy", ...},"404":{"description":"Không tìm thấy", ...}}}
```

| Annotation | Đặt ở | Mô tả |
|---|---|---|
| `@Tag` | Controller | Nhóm endpoint trên Swagger UI |
| `@Operation` | Method | Tóm tắt và mô tả endpoint |
| `@Parameter` | Tham số | Mô tả tham số |
| `@ApiResponse` | Method | Một mã trạng thái có thể trả về |
| `@Schema` | DTO, trường | Mô tả, ví dụ giá trị |

`operationId` là `get_3` vì có nhiều method tên `get` trong ứng dụng thử nghiệm. Công cụ sinh code client dùng `operationId` làm tên hàm, nên đặt tên method rõ ràng như `getBook`, hoặc ghi `@Operation(operationId = "getBook")`.

---

## 1.6 Validation thành ràng buộc trong tài liệu

```java
@Schema(description = "Dữ liệu tạo sách")
public record CreateBook(
        @Schema(description = "Tên sách", example = "Lập trình Java") @NotBlank @Size(max = 100) String title,
        @Schema(description = "Giá theo đồng", example = "150000") @NotNull @Positive Long price) {}
```

Kết quả thật, schema sinh ra:

```json
{"type":"object","description":"Dữ liệu tạo sách",
 "properties":{
   "title":{"type":"string","description":"Tên sách","example":"Lập trình Java","maxLength":100,"minLength":0},
   "price":{"type":"integer","format":"int64","description":"Giá theo đồng","example":150000}},
 "required":["price","title"]}
```

springdoc đọc annotation validation của phần 03: `@NotBlank`, `@NotNull` thành `required`, `@Size(max = 100)` thành `maxLength`. Một nguồn sự thật duy nhất cho cả kiểm tra lẫn tài liệu.

Không phải mọi thứ đều được chuyển: `@Positive` không thành `minimum` trong kết quả trên, và constraint tự viết như `@VnPhone` không được hiểu. Những ràng buộc đó cần ghi thêm bằng `@Schema(description = ...)`.

---

## 1.7 Mô tả lỗi cho đúng

Nhìn lại mục 1.5: response 404 trong đặc tả cũng trỏ tới schema `Book`, kết quả thật:

```json
"404":{"description":"Không tìm thấy","content":{"*/*":{"schema":{"$ref":"#/components/schemas/Book"}}}}
```

springdoc lấy kiểu trả về của method cho mọi mã trạng thái. Trong thực tế 404 trả ProblemDetail như phần 04. Tài liệu đang **sai**. Sửa bằng cách ghi rõ nội dung của response lỗi:

```java
@ApiResponse(responseCode = "404", description = "Không tìm thấy",
        content = @Content(mediaType = "application/problem+json",
                           schema = @Schema(implementation = ProblemDetail.class)))
```

Cũng nên liệt kê các mã lỗi nghiệp vụ như `PRODUCT_NOT_FOUND` trong `description`, vì phần 04 đã coi chúng là hợp đồng.

---

## 1.8 Lọc đường dẫn và thông tin chung

Ứng dụng thử nghiệm có nhiều controller của các phần trước, kết quả thật: đặc tả có **69** đường dẫn, gồm cả các endpoint thử lỗi và endpoint nội bộ. Chỉ đưa API công khai vào tài liệu:

```properties
springdoc.paths-to-match=/api/**
```

Kết quả thật sau khi đặt: chỉ còn 8 đường dẫn bắt đầu bằng `/api/v1/products` và `/api/v1/books`.

Thông tin chung của tài liệu khai báo bằng một bean:

```java
@Bean
OpenAPI shopOpenApi() {
    return new OpenAPI().info(new Info()
            .title("Shop API")
            .version("1.0")
            .description("API cửa hàng"));
}
```

Theo tài liệu springdoc, bean này thay tiêu đề `OpenAPI definition` và phiên bản `v0` mặc định.

---

## 1.9 Code trước hay đặc tả trước

| Cách | Làm thế nào | Hợp khi |
|---|---|---|
| Code trước | Viết controller, springdoc sinh đặc tả | Một nhóm làm cả server và client, thay đổi nhanh |
| Đặc tả trước | Viết file OpenAPI, bàn với client, rồi sinh khung code server | Nhiều nhóm phụ thuộc nhau, API công khai |

Khóa học dùng cách code trước vì đơn giản. Dù cách nào, hãy đưa file đặc tả vào quy trình review: một thay đổi phá vỡ ở phần 05 hiện ra rõ ràng khi so sánh hai phiên bản file OpenAPI.

---

## 1.10 Câu hỏi ôn tập

1. OpenAPI, Swagger UI và springdoc khác nhau thế nào?
2. Sau khi thêm springdoc, những đường dẫn nào xuất hiện?
3. Kể năm annotation mô tả của springdoc và nơi đặt chúng.
4. springdoc đọc được những annotation validation nào? Ràng buộc nào cần ghi thêm?
5. Vì sao response 404 trong tài liệu mặc định là sai? Sửa thế nào?
6. Làm sao để tài liệu chỉ chứa API công khai?
