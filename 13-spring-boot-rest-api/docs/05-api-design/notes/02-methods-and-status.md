# 2. Phương thức, idempotency và mã trạng thái

## Mục lục

1. [An toàn và idempotent](#21-an-toàn-và-idempotent)
2. [POST lặp lại tạo hai bản ghi](#22-post-lặp-lại-tạo-hai-bản-ghi)
3. [PUT và DELETE lặp lại](#23-put-và-delete-lặp-lại)
4. [Làm POST an toàn khi thử lại](#24-làm-post-an-toàn-khi-thử-lại)
5. [PUT thay toàn bộ](#25-put-thay-toàn-bộ)
6. [PATCH và bẫy null](#26-patch-và-bẫy-null)
7. [JSON Merge Patch](#27-json-merge-patch)
8. [Mã trạng thái cho thao tác thành công](#28-mã-trạng-thái-cho-thao-tác-thành-công)
9. [HEAD và OPTIONS](#29-head-và-options)
10. [Câu hỏi ôn tập](#210-câu-hỏi-ôn-tập)

---

## 2.1 An toàn và idempotent

| Phương thức | An toàn | Idempotent |
|---|---|---|
| `GET`, `HEAD`, `OPTIONS` | Có | Có |
| `PUT` | Không | Có |
| `DELETE` | Không | Có |
| `POST` | Không | **Không** |
| `PATCH` | Không | Không bắt buộc |

- **An toàn**: không thay đổi trạng thái trên server.
- **Idempotent**: gửi một lần hay nhiều lần, **trạng thái cuối** trên server như nhau. Response có thể khác.

Vì sao quan trọng: mạng chập chờn, client gửi request rồi không nhận được response. Nó không biết request đã đến server chưa. Với phương thức idempotent, cứ gửi lại. Với `POST`, gửi lại có thể làm hai lần.

---

## 2.2 POST lặp lại tạo hai bản ghi

Gửi cùng một thân hai lần. Kết quả thật:

```text
> POST /api/v1/products {"name":"Tai nghe","price":500000,"category":"audio"}
HTTP/1.1 201
Location: http://localhost:8080/api/v1/products/24

> POST /api/v1/products  cùng thân
HTTP/1.1 201
Location: http://localhost:8080/api/v1/products/25

> GET /api/v1/products/count
25
```

Hai sản phẩm giống hệt nhau, id 24 và 25. Với đơn hàng hay thanh toán, đó là khách bị trừ tiền hai lần.

---

## 2.3 PUT và DELETE lặp lại

Kết quả thật:

| Request | Lần 1 | Lần 2 |
|---|---|---|
| `PUT /products/24` thân giống nhau | 200, `"name":"Tai nghe X"`, `"version":2` | 200, `"name":"Tai nghe X"`, `"version":3` |
| `DELETE /products/25` | 204 | 204 |

- `PUT`: dữ liệu sau lần hai giống hệt sau lần một. Riêng `version` tăng, vì đây là số đếm của server. Theo nghĩa của RFC 9110, idempotent xét theo **ý định** của client, và ý định ở đây được giữ nguyên.
- `DELETE` lần hai: sản phẩm đã không còn, trạng thái cuối giống nhau. Ví dụ này trả 204 cho cả hai lần. Trả 404 cho lần thứ hai cũng đúng chuẩn, vì idempotency nói về trạng thái chứ không nói về response. Trả 204 giúp client thử lại không phải xử lý 404 như một lỗi.

---

## 2.4 Làm POST an toàn khi thử lại

Mẫu phổ biến cho thanh toán và đơn hàng là **idempotency key**, theo tài liệu của nhiều nhà cung cấp thanh toán như Stripe:

```text
POST /orders
Idempotency-Key: 6f1c2b7e-...           client tự sinh, một khóa cho một ý định
```

Server lưu khóa cùng response lần đầu. Request sau mang khóa đã thấy thì trả lại đúng response cũ, không làm lại. Có bản nháp chuẩn của IETF cho header này.

Cách khác: để client tự chọn id và dùng `PUT /orders/{id}`. `PUT` vốn idempotent.

---

## 2.5 PUT thay toàn bộ

`PUT` nghĩa là "đây là **toàn bộ** biểu diễn mới của tài nguyên". Trường không gửi là trường bị xóa. Kết quả thật khi chỉ gửi tên:

```text
> PUT /api/v1/products/24 {"name":"Tai nghe Y"}
{"id":24,"name":"Tai nghe Y","price":0,"category":null,"note":null,"version":4}
```

Giá thành 0, danh mục mất. Đúng ngữ nghĩa của `PUT`, nhưng client chỉ muốn đổi tên thì phải gửi lại mọi trường. Với `PUT`, hãy validate DTO đầy đủ như khi tạo, để request thiếu trường nhận 400 thay vì làm hỏng dữ liệu.

---

## 2.6 PATCH và bẫy null

`PATCH` sửa **một phần**. Cách viết hay gặp nhất: dùng lại DTO, trường nào `null` thì giữ giá trị cũ.

```java
@PatchMapping("/{id}/naive")
public Product patchNaive(@PathVariable long id, @RequestBody ProductInput in) {
    Product o = store.get(id);
    return new Product(id,
            in.name() != null ? in.name() : o.name(),
            in.price() != null ? in.price() : o.price(),
            in.category() != null ? in.category() : o.category(),
            in.note() != null ? in.note() : o.note(), ...);
}
```

Sản phẩm 3 đang có `"note":"hàng trưng bày"`. Kết quả thật:

| Request | `note` sau đó |
|---|---|
| `{"price":350000}` | `"hàng trưng bày"`, giữ nguyên, đúng |
| `{"note":null}` để xóa ghi chú | `"hàng trưng bày"`, **không xóa được** |

Với DTO, Jackson cho ra `null` cả khi client **không gửi** trường và khi client gửi `null` **tường minh**. Hai ý định khác nhau, một giá trị. Cách này không bao giờ xóa được một trường.

---

## 2.7 JSON Merge Patch

RFC 7396 định nghĩa quy tắc rõ ràng với kiểu nội dung `application/merge-patch+json`:

- Trường không có trong thân: giữ nguyên.
- Trường có giá trị: đặt giá trị mới.
- Trường là `null`: **xóa**.

Để phân biệt "không có" và "là `null`", đọc thân thành `JsonNode` thay vì DTO:

```java
@PatchMapping(path = "/{id}", consumes = "application/merge-patch+json")
public ResponseEntity<Product> patch(@PathVariable long id, @RequestBody JsonNode patch) {
    Product o = store.get(id);
    String note = patch.has("note")
            ? (patch.get("note").isNull() ? null : patch.get("note").asText())
            : o.note();
    long price = patch.has("price") ? patch.get("price").asLong() : o.price();
    ...
}
```

Kết quả thật:

| Request | Kết quả |
|---|---|
| `{"note":null}` | `"note":null`, xóa được |
| `{"price":360000}` | Chỉ giá đổi, `note` giữ nguyên |
| Gửi với `Content-Type: application/json` | **415**, vì endpoint chỉ nhận `merge-patch+json` |

`consumes` buộc client nói rõ mình đang gửi định dạng gì. Validation khi dùng `JsonNode` phải tự làm: áp bản vá vào bản sao của đối tượng, rồi validate đối tượng kết quả.

Còn có JSON Patch, RFC 6902, với kiểu `application/json-patch+json`, mô tả thao tác dạng `[{"op":"replace","path":"/price","value":1}]`. Mạnh hơn, sửa được phần tử trong mảng, nhưng phức tạp. Merge Patch đủ cho hầu hết trường hợp.

---

## 2.8 Mã trạng thái cho thao tác thành công

| Thao tác | Mã | Thân | Header |
|---|---|---|---|
| `GET` thành công | 200 | Tài nguyên | `ETag` nếu có |
| `POST` tạo mới | 201 | Tài nguyên vừa tạo | `Location` trỏ tới nó |
| `POST` nhận việc chạy nền | 202 | Trạng thái công việc | `Location` trỏ tới trạng thái |
| `PUT`, `PATCH` | 200 | Tài nguyên sau khi sửa | `ETag` mới |
| `PUT`, `PATCH`, `DELETE` không trả thân | 204 | Không có | |
| Danh sách rỗng | 200 | `[]` hoặc trang rỗng | |

Danh sách rỗng là 200 chứ không phải 404: tập hợp `/products?category=xyz` tồn tại, chỉ là không có phần tử. Kết quả thật khi xin trang vượt quá: `{"content":[],"page":9,...,"totalElements":23}` với mã 200.

---

## 2.9 HEAD và OPTIONS

Spring tự hỗ trợ hai phương thức này cho mọi `@GetMapping`, không cần viết gì. Kết quả thật:

```text
> curl -I /api/v1/products/1
HTTP/1.1 200
ETag: "1"
Content-Type: application/json

> curl -X OPTIONS /api/v1/products/1
HTTP/1.1 200
Allow: PATCH,GET,HEAD,DELETE,PUT,OPTIONS
Content-Length: 0
```

- `HEAD` chạy y như `GET` nhưng bỏ thân. Dùng để kiểm tra tài nguyên có tồn tại, hoặc đọc `ETag` mà không tải dữ liệu.
- `OPTIONS` trả header `Allow` liệt kê các phương thức đường dẫn này hỗ trợ. Trình duyệt cũng dùng `OPTIONS` cho CORS preflight ở phần 07.

---

## 2.10 Câu hỏi ôn tập

1. Phân biệt an toàn và idempotent. Phương thức nào có cả hai, phương thức nào không có cái nào?
2. Gửi `POST /products` hai lần thì sao? Nêu hai cách làm thao tác tạo an toàn khi thử lại.
3. `DELETE` lần thứ hai trả 204 hay 404? Vì sao cả hai đều đúng?
4. Gửi `PUT` thiếu trường thì chuyện gì xảy ra? Cách phòng tránh?
5. Vì sao `PATCH` dùng DTO với quy tắc "bỏ qua `null`" không xóa được trường?
6. Mô tả ba quy tắc của JSON Merge Patch. Vì sao phải đọc thân bằng `JsonNode`?
