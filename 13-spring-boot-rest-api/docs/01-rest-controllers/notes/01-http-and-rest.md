# 1. HTTP và REST

## Mục lục

1. [Một lần gọi HTTP](#11-một-lần-gọi-http)
2. [Request gồm những gì](#12-request-gồm-những-gì)
3. [Response gồm những gì](#13-response-gồm-những-gì)
4. [Phương thức HTTP](#14-phương-thức-http)
5. [Mã trạng thái](#15-mã-trạng-thái)
6. [REST là gì](#16-rest-là-gì)
7. [Tài nguyên và biểu diễn](#17-tài-nguyên-và-biểu-diễn)
8. [Đường đi của một request trong Spring](#18-đường-đi-của-một-request-trong-spring)
9. [Câu hỏi ôn tập](#19-câu-hỏi-ôn-tập)

---

## 1.1 Một lần gọi HTTP

HTTP là giao thức hỏi và đáp: client gửi một **request**, server trả về đúng một **response**. Xem một lần gọi thật bằng `curl -v`, dòng bắt đầu bằng `>` là request, dòng bắt đầu bằng `<` là response. Kết quả thật:

```text
> GET /rest/products/2 HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/8.22.0
> Accept: */*
>
< HTTP/1.1 200
< Content-Type: application/json
< Transfer-Encoding: chunked
<
{"id":2,"name":"Tai nghe","price":750000,"category":"audio"}
```

Mọi thứ đều là văn bản. Không có gì bí ẩn: bạn có thể đọc và tự gõ lại một request bằng tay.

---

## 1.2 Request gồm những gì

```text
GET /rest/products?category=audio HTTP/1.1     ◄── dòng đầu: phương thức, đường dẫn, phiên bản
Host: localhost:8080                           ◄── header
Accept: application/json                       ◄── header
Content-Type: application/json                 ◄── header, khi có thân
                                               ◄── dòng trống
{"name":"Chuột","price":250000}                 ◄── thân, body, có thể không có
```

| Phần | Ví dụ | Spring đọc bằng |
|---|---|---|
| Phương thức | `GET`, `POST` | `@GetMapping`, `@PostMapping` |
| Đường dẫn | `/rest/products/2` | `@PathVariable` |
| Chuỗi truy vấn | `?category=audio` | `@RequestParam` |
| Header | `Accept`, `Authorization` | `@RequestHeader` |
| Thân | JSON | `@RequestBody` |

Các header quan trọng của request:

| Header | Ý nghĩa |
|---|---|
| `Content-Type` | Thân request thuộc kiểu gì, ví dụ `application/json` |
| `Accept` | Client muốn nhận kiểu gì |
| `Authorization` | Thông tin xác thực, dùng ở module 17 và 18 |

---

## 1.3 Response gồm những gì

```text
HTTP/1.1 201                                   ◄── dòng trạng thái
Location: http://localhost:8080/rest/products/4 ◄── header
Content-Type: application/json                 ◄── header
                                               ◄── dòng trống
{"id":4,"name":"Chuột không dây",...}           ◄── thân
```

Mã trạng thái là phần **quan trọng nhất** của response: client đọc nó trước để biết thành công hay thất bại, rồi mới đọc thân.

---

## 1.4 Phương thức HTTP

| Phương thức | Ý nghĩa | Có thân request | An toàn | Lặp lại cho cùng kết quả |
|---|---|---|---|---|
| `GET` | Đọc | Không | Có | Có |
| `POST` | Tạo mới, hoặc hành động bất kỳ | Có | Không | Không |
| `PUT` | Thay toàn bộ | Có | Không | Có |
| `PATCH` | Sửa một phần | Có | Không | Tùy cách viết |
| `DELETE` | Xóa | Thường không | Không | Có |
| `HEAD` | Như `GET` nhưng chỉ lấy header | Không | Có | Có |
| `OPTIONS` | Hỏi server hỗ trợ những gì | Không | Có | Có |

- **An toàn**, safe: không làm thay đổi dữ liệu trên server.
- **Lặp lại cho cùng kết quả**, idempotent: gọi một lần hay mười lần thì trạng thái cuối trên server như nhau. Xóa sản phẩm 3 hai lần thì sản phẩm 3 vẫn chỉ là đã bị xóa. Tạo đơn hàng bằng `POST` hai lần thì có hai đơn.

Tính chất này quan trọng khi mạng chập chờn: client được phép tự gửi lại `GET`, `PUT`, `DELETE`, nhưng gửi lại `POST` có thể tạo bản ghi trùng. Phần 05 trình bày sâu hơn.

---

## 1.5 Mã trạng thái

Mã trạng thái chia theo chữ số đầu:

| Nhóm | Nghĩa | Hay gặp |
|---|---|---|
| `2xx` | Thành công | `200 OK`, `201 Created`, `202 Accepted`, `204 No Content` |
| `3xx` | Chuyển hướng | `301`, `304 Not Modified` |
| `4xx` | Lỗi phía client: request sai | `400`, `401`, `403`, `404`, `405`, `409`, `415`, `422` |
| `5xx` | Lỗi phía server | `500`, `503` |

Các mã 4xx bạn sẽ thấy ngay trong phần này:

| Mã | Tên | Khi nào |
|---|---|---|
| `400` | Bad Request | Request sai định dạng: tham số sai kiểu, JSON hỏng, thiếu tham số bắt buộc |
| `404` | Not Found | Không có đường dẫn này, hoặc không có tài nguyên với id này |
| `405` | Method Not Allowed | Có đường dẫn nhưng không hỗ trợ phương thức này |
| `406` | Not Acceptable | Server không trả được kiểu client yêu cầu trong `Accept` |
| `415` | Unsupported Media Type | Server không đọc được kiểu trong `Content-Type` |

Quy tắc phân biệt 4xx và 5xx: nếu client gửi lại đúng request đó thì có thành công không? Không bao giờ thành công, lỗi do client, dùng 4xx. Có thể thành công khi server ổn định lại, dùng 5xx.

---

## 1.6 REST là gì

**REST**, Representational State Transfer, là một **phong cách kiến trúc** cho API trên HTTP, không phải thư viện hay chuẩn bắt buộc. Các nguyên tắc chính:

| Nguyên tắc | Nghĩa trong thực tế |
|---|---|
| Client và server tách biệt | Giao diện web, ứng dụng di động cùng dùng một API |
| Không trạng thái, stateless | Mỗi request mang đủ thông tin, server không nhớ phiên giữa các request |
| Giao diện thống nhất | Dùng đúng phương thức và mã trạng thái HTTP, đường dẫn trỏ tới tài nguyên |
| Có thể cache | Response cho biết có được lưu đệm không |
| Phân lớp | Client không cần biết phía sau có cân bằng tải, cache hay không |

API viết theo các nguyên tắc này gọi là **RESTful**. Trong thực tế, phần lớn API "REST" chỉ theo một phần, và vậy là đủ nếu thống nhất.

---

## 1.7 Tài nguyên và biểu diễn

**Tài nguyên**, resource, là danh từ mà API quản lý: sản phẩm, đơn hàng, khách hàng. Mỗi tài nguyên có một địa chỉ:

```text
/rest/products        tập hợp sản phẩm
/rest/products/2      sản phẩm số 2
```

**Hành động** do phương thức HTTP nói, không nằm trong đường dẫn:

| Nên | Không nên |
|---|---|
| `GET /products/2` | `GET /getProduct?id=2` |
| `POST /products` | `POST /createProduct` |
| `DELETE /products/2` | `GET /deleteProduct/2` |

**Biểu diễn**, representation, là dạng dữ liệu truyền đi: JSON là phổ biến nhất. Cùng một sản phẩm có thể biểu diễn bằng JSON hay XML, client chọn qua header `Accept`.

---

## 1.8 Đường đi của một request trong Spring

```text
curl ──► Tomcat ──► DispatcherServlet ──► HandlerMapping: tìm method khớp
                                            │
                                            ▼
                          đọc tham số: @PathVariable, @RequestParam, @RequestBody
                                            │
                                            ▼
                                  method trong controller
                                            │
                                            ▼
                   HttpMessageConverter: đối tượng Java ──► JSON bằng Jackson
                                            │
curl ◄── Tomcat ◄── DispatcherServlet ◄─────┘
```

- **DispatcherServlet** là cửa vào duy nhất, do Boot tự đăng ký.
- **HandlerMapping** so đường dẫn và phương thức để chọn method.
- **HttpMessageConverter** chuyển thân request JSON thành đối tượng, và đối tượng trả về thành JSON.

Biết sơ đồ này giúp đọc lỗi: 404 và 405 xảy ra ở bước tìm method, 400 và 415 ở bước đọc tham số, 406 ở bước chuyển đối tượng thành JSON.

---

## 1.9 Câu hỏi ôn tập

1. Một request HTTP gồm những phần nào? Spring đọc mỗi phần bằng annotation nào?
2. Phân biệt `Content-Type` và `Accept`.
3. Thế nào là phương thức an toàn và phương thức idempotent? Cho ví dụ mỗi loại.
4. Vì sao client được tự gửi lại `PUT` nhưng không nên tự gửi lại `POST`?
5. Phân biệt lỗi 4xx và 5xx bằng một câu hỏi.
6. Vì sao `GET /deleteProduct/2` vi phạm phong cách REST?
7. Lỗi 405 và lỗi 415 xảy ra ở bước nào trong đường đi của request?
