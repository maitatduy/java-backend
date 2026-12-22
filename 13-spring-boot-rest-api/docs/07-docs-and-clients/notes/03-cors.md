# 3. CORS

## Mục lục

1. [Chính sách cùng nguồn](#31-chính-sách-cùng-nguồn)
2. [CORS là gì](#32-cors-là-gì)
3. [Request đơn giản và preflight](#33-request-đơn-giản-và-preflight)
4. [Khi chưa cấu hình](#34-khi-chưa-cấu-hình)
5. [Cấu hình toàn cục](#35-cấu-hình-toàn-cục)
6. [Chạy thử sau khi cấu hình](#36-chạy-thử-sau-khi-cấu-hình)
7. [Những lỗi hay gặp](#37-những-lỗi-hay-gặp)
8. [Câu hỏi ôn tập](#38-câu-hỏi-ôn-tập)

---

## 3.1 Chính sách cùng nguồn

**Nguồn**, origin, gồm ba phần: giao thức, tên miền, cổng.

| URL | Cùng nguồn với `http://localhost:8080`? |
|---|---|
| `http://localhost:8080/api/v1/books` | Có |
| `http://localhost:5173` | Không, khác cổng |
| `https://localhost:8080` | Không, khác giao thức |
| `http://127.0.0.1:8080` | Không, khác tên miền dù cùng máy |

Trình duyệt áp dụng **chính sách cùng nguồn**: JavaScript của trang ở nguồn A không được đọc response từ nguồn B. Nếu không có quy tắc này, một trang độc hại bạn vô tình mở có thể dùng cookie đăng nhập của bạn để đọc email hay tài khoản ngân hàng ở trang khác.

Giao diện React chạy bằng Vite ở `http://localhost:5173` gọi API ở `http://localhost:8080` là hai nguồn khác nhau, nên bị chặn.

---

## 3.2 CORS là gì

CORS, Cross-Origin Resource Sharing, là cách **server** nói với trình duyệt: "tôi cho phép nguồn này đọc response của tôi". Server trả thêm các header `Access-Control-*`, trình duyệt đọc chúng rồi quyết định có đưa response cho JavaScript hay không.

Ba điều cần nhớ:

- CORS do **trình duyệt** thực thi. `curl`, Postman, một server khác gọi API không quan tâm tới CORS.
- CORS **không** phải cơ chế bảo mật cho API. Nó bảo vệ người dùng trình duyệt. API vẫn cần xác thực ở module 17.
- Cấu hình CORS nằm ở **server** API, không phải ở giao diện.

---

## 3.3 Request đơn giản và preflight

| Loại | Khi nào | Trình duyệt làm gì |
|---|---|---|
| Đơn giản | `GET`, `POST` với `Content-Type` dạng form, không có header lạ | Gửi luôn, kèm `Origin`, rồi kiểm tra header của response |
| Cần preflight | `PUT`, `PATCH`, `DELETE`, `Content-Type: application/json`, có header như `If-Match`, `Authorization` | Gửi `OPTIONS` hỏi trước, được phép mới gửi request thật |

Hầu hết request của REST API gửi JSON, nên đều cần preflight:

```text
OPTIONS /api/v1/books/1
Origin: http://localhost:5173
Access-Control-Request-Method: PUT
Access-Control-Request-Headers: content-type,if-match
```

---

## 3.4 Khi chưa cấu hình

Giả lập trình duyệt bằng `curl` với header `Origin`. Kết quả thật:

```text
> OPTIONS /api/v1/books/1   Origin: http://localhost:5173   Access-Control-Request-Method: GET
HTTP/1.1 403
Invalid CORS request

> GET /api/v1/books/1       Origin: http://localhost:5173
HTTP/1.1 200
```

- Preflight bị từ chối với 403 và thân `Invalid CORS request`. Trình duyệt sẽ không gửi request thật.
- Request `GET` đơn giản vẫn được server xử lý và trả 200, nhưng response **không** có `Access-Control-Allow-Origin`. Trình duyệt nhận được dữ liệu rồi không đưa cho JavaScript, và in lỗi CORS trong console.

Dòng thứ hai giải thích một hiểu lầm phổ biến: "API trả 200 trong tab Network mà code báo lỗi". Server đã chạy, có thể đã thay đổi dữ liệu, chỉ là trình duyệt giấu kết quả đi.

---

## 3.5 Cấu hình toàn cục

```java
@Configuration
public class CorsConfig implements WebMvcConfigurer {
    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/api/**")
                .allowedOrigins("http://localhost:5173")
                .allowedMethods("GET", "POST", "PUT", "PATCH", "DELETE")
                .allowedHeaders("Content-Type", "If-Match")
                .exposedHeaders("Location", "ETag")
                .maxAge(3600);
    }
}
```

| Thiết lập | Header trả về | Ý nghĩa |
|---|---|---|
| `allowedOrigins` | `Access-Control-Allow-Origin` | Nguồn được phép |
| `allowedMethods` | `Access-Control-Allow-Methods` | Phương thức được phép |
| `allowedHeaders` | `Access-Control-Allow-Headers` | Header request được phép gửi |
| `exposedHeaders` | `Access-Control-Expose-Headers` | Header response mà JavaScript được đọc |
| `maxAge` | `Access-Control-Max-Age` | Trình duyệt nhớ kết quả preflight bao nhiêu giây |

`exposedHeaders` hay bị quên: mặc định JavaScript chỉ đọc được vài header cơ bản. Không khai báo thì giao diện không đọc được `Location` sau khi tạo hay `ETag` để gửi `If-Match` ở phần 05.

Có thể dùng `@CrossOrigin` trên từng controller, nhưng cấu hình toàn cục gom mọi quy tắc về một chỗ.

---

## 3.6 Chạy thử sau khi cấu hình

Kết quả thật:

```text
> OPTIONS /api/v1/books/1   Origin: http://localhost:5173
                            Access-Control-Request-Method: PUT
                            Access-Control-Request-Headers: content-type,if-match
HTTP/1.1 200
Access-Control-Allow-Origin: http://localhost:5173
Access-Control-Allow-Methods: GET,POST,PUT,PATCH,DELETE
Access-Control-Allow-Headers: content-type, if-match
Access-Control-Expose-Headers: Location, ETag
Access-Control-Max-Age: 3600
```

| Request | Kết quả thật |
|---|---|
| Preflight từ `http://localhost:5173` | 200, đủ header như trên |
| Preflight từ `http://evil.example` | 403 |
| `GET` từ `http://localhost:5173` | 200, có `Access-Control-Allow-Origin` |
| `GET` từ `http://evil.example` | **403** |

Khác với lúc chưa cấu hình: khi đã có quy tắc CORS cho đường dẫn, Spring **từ chối hẳn** request đơn giản từ nguồn không được phép, không chỉ thiếu header.

---

## 3.7 Những lỗi hay gặp

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| `allowedOrigins("*")` cho mọi API | Mọi trang web đều đọc được API | Liệt kê nguồn cụ thể, đọc từ cấu hình theo môi trường |
| `"*"` cùng `allowCredentials(true)` | Theo tài liệu Spring, bị từ chối khi khởi động vì chuẩn CORS cấm | Liệt kê nguồn, hoặc `allowedOriginPatterns` |
| Quên `exposedHeaders` | Giao diện không đọc được `Location`, `ETag` | Khai báo đủ |
| Ghi `http://localhost:5173/` có dấu `/` cuối | Không khớp, vì origin không có đường dẫn | `http://localhost:5173` |
| Cấu hình CORS ở Spring MVC khi có Spring Security | Theo tài liệu, Security chặn preflight trước | Bật CORS trong cấu hình Security, module 17 |
| Dùng proxy của Vite lúc phát triển rồi quên cấu hình cho môi trường thật | Chạy được trên máy, hỏng khi triển khai | Cấu hình nguồn cho từng môi trường |

Proxy của công cụ giao diện như Vite chuyển request từ `localhost:5173/api` sang `localhost:8080/api`, nên trình duyệt thấy cùng nguồn và không cần CORS. Tiện lúc phát triển, nhưng không thay thế cấu hình ở server khi giao diện và API nằm ở hai tên miền khác nhau.

---

## 3.8 Câu hỏi ôn tập

1. Nguồn gồm những phần nào? `http://localhost:5173` và `http://localhost:8080` có cùng nguồn không?
2. Ai thực thi CORS? Vì sao `curl` không bị ảnh hưởng?
3. Khi nào trình duyệt gửi preflight? Preflight dùng phương thức gì?
4. Chưa cấu hình CORS, request `GET` từ nguồn khác có tới được server không?
5. Vì sao phải khai báo `exposedHeaders` cho `Location` và `ETag`?
6. Vì sao không nên dùng `allowedOrigins("*")`?
