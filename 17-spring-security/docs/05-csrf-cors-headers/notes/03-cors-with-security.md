# 3. CORS khi có Spring Security

## Mục lục

1. [Cấu hình CORS của module 13](#31-cấu-hình-cors-của-module-13)
2. [Preflight bị 401](#32-preflight-bị-401)
3. [Bật CORS trong Spring Security](#33-bật-cors-trong-spring-security)
4. [Cookie khi gọi khác nguồn](#34-cookie-khi-gọi-khác-nguồn)
5. [Nguồn cấu hình CORS](#35-nguồn-cấu-hình-cors)
6. [Câu hỏi ôn tập](#36-câu-hỏi-ôn-tập)

---

## 3.1 Cấu hình CORS của module 13

Phần 07 module 13 cấu hình CORS bằng `WebMvcConfigurer`:

```java
@Override
public void addCorsMappings(CorsRegistry r) {
    r.addMapping("/**").allowedOrigins("http://localhost:5173")
     .allowedMethods("GET", "POST", "PUT", "DELETE")
     .allowedHeaders("Content-Type", "Authorization", "X-XSRF-TOKEN")
     .allowCredentials(true);
}
```

Không có Spring Security, cấu hình này trả preflight 200. Thêm Spring Security với một `SecurityFilterChain` không gọi `cors()`.

---

## 3.2 Preflight bị 401

Kết quả thật:

```text
> OPTIONS /echo
  Origin: http://localhost:5173
  Access-Control-Request-Method: POST
  Access-Control-Request-Headers: authorization,content-type
HTTP/1.1 401
WWW-Authenticate: Basic realm="Realm"
```

Preflight **không bao giờ** mang thông tin đăng nhập, kể cả khi request thật có header `Authorization`. Spring Security đứng trước Spring MVC, thấy một request ẩn danh tới đường dẫn cần đăng nhập, nên trả 401. Trình duyệt thấy preflight không phải 2xx và chặn request thật.

Từ phía giao diện, lỗi chỉ là "CORS error" trong console, không có gì nhắc tới xác thực.

---

## 3.3 Bật CORS trong Spring Security

```java
http.cors(Customizer.withDefaults());
```

Kết quả thật:

```text
> OPTIONS /echo   cùng header như trên
HTTP/1.1 200
Access-Control-Allow-Origin: http://localhost:5173
```

`http.cors()` đặt `CorsFilter` vào chain, trước các filter xác thực. Preflight hợp lệ được trả lời ngay mà không cần đăng nhập.

`withDefaults()` dùng cấu hình CORS sẵn có: bean `CorsConfigurationSource` nếu có, nếu không thì theo tài liệu là cấu hình của Spring MVC như mục 3.1. Kết quả thật ở trên dùng chính cấu hình của mục 3.1.

Phần 00 có ghi danh sách filter mặc định có `CorsFilter`: chain mặc định của Spring Boot đã bật sẵn. Khi tự viết chain, phải tự gọi `cors()`.

---

## 3.4 Cookie khi gọi khác nguồn

Giao diện ở `localhost:5173` gọi API ở `localhost:8080` và muốn gửi cookie session:

| Phía | Cần |
|---|---|
| Giao diện | `fetch(url, { credentials: "include" })` |
| Server | `allowCredentials(true)` và `allowedOrigins` liệt kê cụ thể |
| Cookie | Theo tài liệu, `SameSite=None; Secure` nếu khác site, nghĩa là phải dùng HTTPS |

Khi gửi cookie khác nguồn, CSRF ở ghi chú 2 là bắt buộc.

Kết quả thật, `GET /hello` kèm `Origin: http://localhost:5173` và Basic đúng: 200, có `Access-Control-Allow-Origin: http://localhost:5173` và `Vary: Origin`.

Cách đơn giản hơn nhiều: đặt giao diện và API cùng nguồn bằng reverse proxy, ví dụ `/` cho giao diện và `/api` cho API. Không cần CORS, cookie mặc định `Lax` hoạt động bình thường.

---

## 3.5 Nguồn cấu hình CORS

| Cách | Ghi chú |
|---|---|
| `WebMvcConfigurer.addCorsMappings` và `http.cors(withDefaults())` | Một chỗ cấu hình, như ví dụ |
| Bean `CorsConfigurationSource` | Theo tài liệu, Spring Security dùng bean này trước, hợp với ứng dụng không dùng MVC |
| `@CrossOrigin` trên controller | Không có tác dụng với preflight bị Spring Security chặn nếu thiếu `http.cors()` |

```java
@Bean
CorsConfigurationSource corsConfigurationSource() {
    CorsConfiguration c = new CorsConfiguration();
    c.setAllowedOrigins(List.of("http://localhost:5173"));
    c.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE"));
    c.setAllowedHeaders(List.of("Content-Type", "Authorization", "X-XSRF-TOKEN"));
    c.setAllowCredentials(true);
    UrlBasedCorsConfigurationSource s = new UrlBasedCorsConfigurationSource();
    s.registerCorsConfiguration("/**", c);
    return s;
}
```

Chọn một cách, đừng cấu hình ở hai nơi với giá trị khác nhau.

---

## 3.6 Câu hỏi ôn tập

1. Vì sao preflight bị 401 khi thêm Spring Security?
2. Preflight có mang header `Authorization` không?
3. `http.cors()` làm gì? Nó lấy cấu hình CORS từ đâu?
4. Muốn gửi cookie khác nguồn, giao diện, server và cookie cần gì?
5. Vì sao đặt giao diện và API cùng nguồn đơn giản hơn?
