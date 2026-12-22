# 4. Trả về response

## Mục lục

1. [Trả về đối tượng](#41-trả-về-đối-tượng)
2. [ResponseEntity](#42-responseentity)
3. [Tạo mới: 201 và Location](#43-tạo-mới-201-và-location)
4. [Không tìm thấy: 404](#44-không-tìm-thấy-404)
5. [Thành công không có thân: 204](#45-thành-công-không-có-thân-204)
6. [@ResponseStatus](#46-responsestatus)
7. [Trả về null](#47-trả-về-null)
8. [Chọn mã trạng thái cho từng thao tác](#48-chọn-mã-trạng-thái-cho-từng-thao-tác)
9. [Câu hỏi ôn tập](#49-câu-hỏi-ôn-tập)

---

## 4.1 Trả về đối tượng

Cách đơn giản nhất: trả về đối tượng Java, Spring chuyển thành JSON và trả mã 200.

```java
@GetMapping
public List<Product> list() { ... }
```

Kết quả thật:

```text
> curl -i localhost:8080/rest/products
HTTP/1.1 200
Content-Type: application/json

[{"id":1,"name":"Bàn phím","price":450000,"category":"accessory"},{"id":2,"name":"Tai nghe",...},...]
```

| Kiểu trả về | Thân response |
|---|---|
| Record, class có getter | Đối tượng JSON |
| `List`, `Set` | Mảng JSON |
| `Map` | Đối tượng JSON với khóa là khóa của map |
| `String` | Văn bản thuần, `text/plain` |
| `void` | Không có thân, mã 200 |

Cách này không đổi được mã trạng thái hay header. Khi cần, dùng `ResponseEntity`.

---

## 4.2 ResponseEntity

`ResponseEntity<T>` gói cả ba phần của response: mã trạng thái, header, thân.

```java
return ResponseEntity.ok(product);                           // 200 + thân
return ResponseEntity.status(HttpStatus.CONFLICT).body(err); // mã bất kỳ
return ResponseEntity.ok()
        .header("X-Total-Count", "42")
        .body(list);                                         // thêm header
return ResponseEntity.noContent().build();                   // 204, không thân
return ResponseEntity.notFound().build();                    // 404, không thân
```

Kiểu khai báo `ResponseEntity<Product>` giúp người đọc biết thân là gì. Với response không có thân, dùng `ResponseEntity<Void>`.

---

## 4.3 Tạo mới: 201 và Location

Tạo tài nguyên thành công nên trả **201 Created** kèm header `Location` trỏ tới tài nguyên mới:

```java
@PostMapping
public ResponseEntity<Product> create(@RequestBody CreateProduct body) {
    Product p = save(body);
    URI location = ServletUriComponentsBuilder.fromCurrentRequest()
            .path("/{id}")
            .buildAndExpand(p.id())
            .toUri();
    return ResponseEntity.created(location).body(p);
}
```

Kết quả thật:

```text
HTTP/1.1 201
Location: http://localhost:8080/rest/products/4
Content-Type: application/json

{"id":4,"name":"Chuột không dây","price":250000,"category":"accessory"}
```

`ServletUriComponentsBuilder.fromCurrentRequest` lấy địa chỉ của request hiện tại, nên `Location` đúng cả khi chạy sau một tên miền hay cổng khác. Đừng ghép chuỗi `"http://localhost:8080/..."` bằng tay.

---

## 4.4 Không tìm thấy: 404

```java
@GetMapping("/{id}")
public ResponseEntity<Product> get(@PathVariable long id) {
    return ResponseEntity.of(Optional.ofNullable(store.get(id)));
}
```

`ResponseEntity.of(optional)` trả 200 kèm thân nếu có giá trị, 404 nếu rỗng. Kết quả thật:

```text
> curl -i localhost:8080/rest/products/2
HTTP/1.1 200
{"id":2,"name":"Tai nghe","price":750000,"category":"audio"}

> curl -i localhost:8080/rest/products/99
HTTP/1.1 404
Content-Length: 0
```

404 ở đây **không có thân**, khác với 404 của đường dẫn không tồn tại vốn có thân JSON. Client không phân biệt được "sai đường dẫn" với "không có sản phẩm 99". Phần 04 dùng exception và `ProblemDetail` để mọi lỗi có cùng một dạng thân.

---

## 4.5 Thành công không có thân: 204

```java
@DeleteMapping("/{id}")
public ResponseEntity<Void> delete(@PathVariable long id) {
    return store.remove(id) != null
            ? ResponseEntity.noContent().build()
            : ResponseEntity.notFound().build();
}
```

Kết quả thật, xóa cùng một sản phẩm hai lần:

```text
> curl -i -X DELETE localhost:8080/rest/products/3
HTTP/1.1 204

> curl -i -X DELETE localhost:8080/rest/products/3
HTTP/1.1 404
Content-Length: 0
```

Lần thứ hai trả 404 nhưng trạng thái trên server vẫn như lần đầu: sản phẩm 3 không còn. `DELETE` vẫn idempotent theo nghĩa ở ghi chú 1. Một số nhóm chọn trả 204 cả lần thứ hai để client không phải xử lý 404. Cả hai cách đều được, miễn thống nhất.

`PUT` tới id không tồn tại, kết quả thật: `HTTP/1.1 404`. Thiết kế này coi `PUT` chỉ để sửa. Phần 05 bàn về trường hợp `PUT` được phép tạo mới.

---

## 4.6 @ResponseStatus

Đặt mã cố định cho method mà vẫn trả đối tượng như bình thường:

```java
@PostMapping("/ping")
@ResponseStatus(HttpStatus.ACCEPTED)
public Map<String, String> ping() {
    return Map.of("status", "đã nhận");
}
```

Kết quả thật:

```text
HTTP/1.1 202
Content-Type: application/json

{"status":"đã nhận"}
```

| | `@ResponseStatus` | `ResponseEntity` |
|---|---|---|
| Mã trạng thái | Cố định | Chọn lúc chạy |
| Header | Không | Có |
| Code | Gọn | Dài hơn |
| Hợp khi | Luôn trả cùng một mã | Mã phụ thuộc kết quả, cần `Location` |

`202 Accepted` nghĩa là đã nhận yêu cầu nhưng **chưa xử lý xong**, ví dụ gửi email, xuất báo cáo chạy nền.

---

## 4.7 Trả về null

```java
@GetMapping("/nothing")
public Product nothing() {
    return null;
}
```

Kết quả thật:

```text
HTTP/1.1 200
Content-Length: 0
```

200 với thân rỗng là response khó hiểu nhất cho client: thành công nhưng không có gì. Client parse JSON sẽ lỗi. Không bao giờ trả `null` từ controller. Không có dữ liệu thì trả 404, danh sách rỗng thì trả `[]`.

---

## 4.8 Chọn mã trạng thái cho từng thao tác

| Thao tác | Thành công | Không tìm thấy | Request sai |
|---|---|---|---|
| `GET /products` | 200, `[]` khi rỗng | | 400 |
| `GET /products/{id}` | 200 | 404 | 400 |
| `POST /products` | 201 + `Location` | | 400 |
| `PUT /products/{id}` | 200 kèm thân, hoặc 204 | 404 | 400 |
| `PATCH /products/{id}` | 200 kèm thân | 404 | 400 |
| `DELETE /products/{id}` | 204 | 404 hoặc 204 | |
| Việc chạy nền | 202 | | 400 |

Danh sách rỗng là **200 với `[]`**, không phải 404: tập hợp sản phẩm vẫn tồn tại, chỉ là không có phần tử nào khớp bộ lọc.

---

## 4.9 Câu hỏi ôn tập

1. Khi nào trả thẳng đối tượng, khi nào dùng `ResponseEntity`?
2. Tạo mới thành công nên trả mã gì và header gì? Vì sao không tự ghép chuỗi địa chỉ?
3. `ResponseEntity.of(optional)` trả gì trong hai trường hợp?
4. Xóa cùng một tài nguyên hai lần, lần thứ hai trả 404. `DELETE` có còn idempotent không?
5. Trả `null` từ controller thì client nhận được gì? Nên làm gì thay thế?
6. Lọc sản phẩm không ra kết quả nào nên trả 200 hay 404? Vì sao?
