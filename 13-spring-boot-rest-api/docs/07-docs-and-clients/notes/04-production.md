# 4. Đưa API ra môi trường thật

## Mục lục

1. [Actuator](#41-actuator)
2. [Health check](#42-health-check)
3. [Chọn endpoint được mở](#43-chọn-endpoint-được-mở)
4. [Nén response](#44-nén-response)
5. [Tắt tài liệu API](#45-tắt-tài-liệu-api)
6. [Tắt máy nhẹ nhàng](#46-tắt-máy-nhẹ-nhàng)
7. [Danh sách kiểm tra](#47-danh-sách-kiểm-tra)
8. [Câu hỏi ôn tập](#48-câu-hỏi-ôn-tập)

---

## 4.1 Actuator

Phần 00 đã giới thiệu actuator. Với starter `spring-boot-starter-actuator`, mặc định chỉ endpoint `health` được mở qua HTTP. Kết quả thật:

```text
> curl localhost:8080/actuator
{"_links":{"self":{"href":"http://localhost:8080/actuator",...},
           "health":{"href":"http://localhost:8080/actuator/health",...},
           "health-path":{"href":"http://localhost:8080/actuator/health/{*path}",...}}}

> curl localhost:8080/actuator/health
{"status":"UP"}
```

---

## 4.2 Health check

Hệ thống điều phối như Docker, Kubernetes, hay bộ cân bằng tải gọi `health` định kỳ. Trả `UP` với mã 200 thì gửi request vào, `DOWN` với mã 503 thì ngừng gửi hoặc khởi động lại.

Bật chi tiết để xem từng thành phần:

```properties
management.endpoint.health.show-details=always
```

Kết quả thật, thay đường dẫn ổ đĩa bằng `...`:

```json
{"status":"UP","components":{
   "diskSpace":{"status":"UP","details":{"total":122721972224,"free":1983021056,"threshold":10485760,"path":"...","exists":true}},
   "ping":{"status":"UP"},
   "ssl":{"status":"UP","details":{"validChains":[],"invalidChains":[]}}}}
```

Chi tiết làm lộ cấu trúc máy chủ: đường dẫn thư mục, dung lượng ổ đĩa, và khi có cơ sở dữ liệu là cả loại và phiên bản của nó. Trên môi trường thật dùng `when-authorized` thay cho `always`, để chỉ người đã xác thực mới thấy chi tiết.

Khi thêm cơ sở dữ liệu ở module 15, Spring Boot tự thêm thành phần `db` vào health. Cơ sở dữ liệu chết thì health thành `DOWN`.

Theo tài liệu Spring Boot, trên Kubernetes có thêm hai nhóm `/actuator/health/liveness` và `/actuator/health/readiness` để phân biệt "ứng dụng còn sống" với "ứng dụng sẵn sàng nhận request".

---

## 4.3 Chọn endpoint được mở

```properties
management.endpoints.web.exposure.include=health,info
```

Kết quả thật: danh sách `/actuator` có thêm `info`.

| Endpoint | Nội dung | Mở trên môi trường thật? |
|---|---|---|
| `health` | Trạng thái | Có |
| `info` | Phiên bản, thông tin build | Có |
| `metrics`, `prometheus` | Số đo cho hệ thống giám sát | Có, nhưng nên ở cổng riêng hoặc sau xác thực |
| `env`, `configprops` | Mọi thuộc tính cấu hình | **Không**, có thể chứa mật khẩu |
| `beans`, `mappings` | Cấu trúc bên trong | Không |
| `heapdump`, `threaddump` | Toàn bộ bộ nhớ | **Không bao giờ** |

Không bao giờ dùng `exposure.include=*` trên môi trường thật. Có thể chuyển actuator sang một cổng riêng chỉ mạng nội bộ truy cập được bằng `management.server.port`.

Giá trị của `info` nên khai báo trong file cấu hình như `info.app.name=...`, và bật `management.info.env.enabled=true`. Kết quả thật khi truyền giá trị tiếng Việt qua tham số dòng lệnh trên Windows là chữ bị lỗi bảng mã, nên hãy đặt trong file.

---

## 4.4 Nén response

```properties
server.compression.enabled=true
```

Kết quả thật với danh sách 200 cuốn sách:

| Request | `Content-Encoding` | Số byte tải về |
|---|---|---|
| Không gửi `Accept-Encoding` | Không | 9981 |
| `Accept-Encoding: gzip` | `gzip` | 1519 |

Giảm khoảng 85%. JSON có nhiều tên trường lặp lại nên nén rất tốt. Client phải gửi `Accept-Encoding`, trình duyệt luôn làm vậy.

Theo tài liệu, chỉ response lớn hơn `server.compression.min-response-size`, mặc định 2 KB, mới được nén. Nhưng kết quả thật cho thấy một cuốn sách duy nhất, thân 51 byte, vẫn bị nén thành **75 byte**: response JSON của Spring được gửi theo kiểu `Transfer-Encoding: chunked`, không có `Content-Length`, nên Tomcat không biết kích thước để so với ngưỡng. Nén response nhỏ tốn công mà còn làm nó to ra, nhưng vài chục byte không đáng kể so với lợi ích ở response lớn.

Khi có reverse proxy như Nginx đứng trước, thường để proxy nén thay cho ứng dụng.

---

## 4.5 Tắt tài liệu API

Swagger UI cho phép bất kỳ ai xem và gọi thử mọi endpoint. Với API nội bộ hay API cần bảo mật, tắt trên môi trường thật:

```properties
springdoc.api-docs.enabled=false
springdoc.swagger-ui.enabled=false
```

Kết quả thật: `/v3/api-docs` và `/swagger-ui/index.html` đều trả 404. Đặt hai dòng này trong `application-prod.properties` theo cơ chế profile của phần 00.

---

## 4.6 Tắt máy nhẹ nhàng

Khi triển khai bản mới, ứng dụng cũ bị dừng. Nếu dừng ngay, những request đang xử lý dở bị cắt ngang: đơn hàng tạo một nửa, client nhận lỗi kết nối.

```properties
server.shutdown=graceful
spring.lifecycle.timeout-per-shutdown-phase=30s
```

Theo tài liệu Spring Boot, với `graceful`, máy chủ ngừng nhận request mới, chờ các request đang chạy xong trong tối đa 30 giây, rồi mới tắt. Từ Spring Boot 3.4, `graceful` là giá trị mặc định.

---

## 4.7 Danh sách kiểm tra

| Hạng mục | Phần | Việc cần làm |
|---|---|---|
| Lỗi | 04 | `server.error.include-*` để `never`, ProblemDetail cho mọi lỗi, lưới an toàn ghi log |
| Dữ liệu vào | 02, 03 | DTO cho mọi request, validation, kiểu bọc |
| Danh sách | 05 | Phân trang với giới hạn `size` |
| Đồng thời | 05 | `ETag` và `If-Match` cho tài nguyên quan trọng |
| Gọi ra ngoài | 07 | Timeout cho mọi `RestClient` |
| CORS | 07 | Liệt kê nguồn cụ thể, không dùng `*` |
| Tài liệu | 07 | Tắt Swagger UI nếu API không công khai |
| Actuator | 07 | Chỉ mở `health`, `info`, chi tiết `when-authorized` |
| Nén | 07 | Bật ở ứng dụng hoặc ở proxy |
| Tắt máy | 07 | `graceful` |
| Test | 06 | `@WebMvcTest` cho mọi endpoint, chạy trong CI |
| Bảo mật | Module 17, 18 | Xác thực, phân quyền, HTTPS |

---

## 4.8 Câu hỏi ôn tập

1. Mặc định actuator mở những endpoint nào qua HTTP?
2. Ai gọi `/actuator/health`? `show-details=always` có rủi ro gì?
3. Những endpoint actuator nào không bao giờ được mở trên môi trường thật?
4. Bật nén response thì kích thước giảm bao nhiêu trong ví dụ? Vì sao response 51 byte vẫn bị nén?
5. Tắt Swagger UI trên môi trường thật bằng cách nào?
6. Tắt máy nhẹ nhàng giải quyết vấn đề gì?
