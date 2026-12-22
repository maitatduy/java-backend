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

Đặt code của phần này trong package `com.backend.springsecurity.web`, cấu hình dưới profile `web`.

```text
src/main/java/com/backend/springsecurity/
└── web/
    ├── theory/
    │   ├── WebSecurityConfig.java
    │   ├── CorsConfig.java
    │   └── CsrfController.java
    └── exercises/
        ├── Ex01...java
        └── Ex10BrokenWebConfig.java

src/main/resources/static/
└── spa-test.html
```

`spa-test.html` là trang thử gọi API bằng `fetch`, mở từ một máy chủ tĩnh ở cổng khác để thử CORS và CSRF thật trong trình duyệt.

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `WebSecurityConfig.java` | Ghi chú 2, 3, 4 | `http.cors()`, CSRF bằng cookie, header CSP |
| `CorsConfig.java` | Ghi chú 3 | Bean `CorsConfigurationSource`, nguồn đọc từ thuộc tính |
| `CsrfController.java` | Ghi chú 2 | `GET /public/csrf` trả token |
| `spa-test.html` | Ghi chú 2, 3 | Lấy token, gửi `POST` có header `X-XSRF-TOKEN`, `credentials: "include"` |

---

## 5.3 Lỗi thường gặp khi chạy

| Thông báo hoặc hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `POST` trả 403, log có `Invalid CSRF token found` | Thiếu hoặc sai token | Ghi chú 2 |
| Không có cookie `XSRF-TOKEN` | Token chỉ sinh khi có code đọc | Ghi chú 2 mục 2.4 |
| Gửi đúng giá trị cookie vẫn 403 | Handler mặc định che token | Ghi chú 2 mục 2.5 |
| Trình duyệt báo lỗi CORS, preflight 401 | Chain thiếu `http.cors()` | Ghi chú 3 |
| `@CrossOrigin` không có tác dụng | Như trên | Như trên |
| Cookie không được gửi khi gọi khác nguồn | Thiếu `credentials: "include"`, `allowCredentials`, hoặc `SameSite` | Ghi chú 3 mục 3.4 |
| Không thấy HSTS | Đang chạy HTTP, hoặc proxy không chuyển `X-Forwarded-Proto` | Ghi chú 4 mục 4.3 |
| Trang bị vỡ sau khi thêm CSP | Chính sách chặn script hay style cần thiết | Bắt đầu bằng chế độ report-only |

---

## 5.4 Cách chạy

```powershell
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.profiles=web"
```

Preflight:

```powershell
curl.exe -s -D - -o NUL -X OPTIONS localhost:8080/echo -H "Origin: http://localhost:5173" -H "Access-Control-Request-Method: POST" -H "Access-Control-Request-Headers: authorization,content-type"
```

CSRF bằng cookie:

```powershell
curl.exe -c cj.txt localhost:8080/public/csrf
curl.exe -b cj.txt -u alice:p -X POST localhost:8080/echo -H "Content-Type: text/plain" -H "X-XSRF-TOKEN: <giá trị cookie>" -d a
```

---

## 5.5 Bài tập

1. **CSRF thật:** đăng nhập ứng dụng bằng form trong trình duyệt. Mở một file HTML ở cổng khác có form tự gửi `POST` tới ứng dụng. Ghi lại kết quả khi CSRF bật và khi tắt.
2. **Phương thức an toàn:** viết một endpoint `GET` thay đổi dữ liệu và chứng minh nó không được CSRF bảo vệ. Sửa thành `POST`.
3. **Token mặc định:** với cấu hình CSRF mặc định, viết `/public/csrf` và gửi `POST` có header lấy từ endpoint đó.
4. **Token trong cookie:** chuyển sang `CookieCsrfTokenRepository`. Kiểm tra bảng kết quả ở ghi chú 2 mục 2.3.
5. **Token chỉ sinh khi cần:** chứng minh `GET /hello` không trả cookie token. Đề xuất cách để giao diện luôn có token trước `POST` đầu tiên.
6. **Token được che:** bỏ `CsrfTokenRequestAttributeHandler`, so độ dài token trong cookie và trong response, và kết quả khi gửi từng giá trị.
7. **CORS và Security:** tái hiện preflight bị 401, rồi sửa bằng `http.cors()`. Thử thêm bằng bean `CorsConfigurationSource`.
8. **Giao diện thật:** viết `spa-test.html` gọi API bằng `fetch` với cookie session và token CSRF từ một cổng khác. Ghi lại mọi lỗi gặp phải và cách sửa.
9. **Header:** thêm CSP, `Referrer-Policy` và cấu hình cookie `Secure`, `SameSite`. Liệt kê header trước và sau.
10. **Tìm lỗi:** đoạn cấu hình dưới đây dùng cho API của giao diện React đăng nhập bằng cookie session, và có đúng năm lỗi. Tìm và sửa cả năm.

```java
@Configuration
public class Ex10BrokenWebConfig {
    @Bean
    SecurityFilterChain chain(HttpSecurity http) throws Exception {
        http.authorizeHttpRequests(a -> a.requestMatchers("/error", "/auth/**").permitAll().anyRequest().authenticated())
            .csrf(c -> c.disable())
            .headers(h -> h.frameOptions(f -> f.disable()));
        return http.build();
    }

    @Bean
    WebMvcConfigurer cors() {
        return new WebMvcConfigurer() {
            @Override
            public void addCorsMappings(CorsRegistry r) {
                r.addMapping("/**").allowedOriginPatterns("*").allowCredentials(true);
            }
        };
    }

    @GetMapping("/account/delete")
    public void deleteAccount(Authentication auth) { ... }
}
```

Gợi ý: CSRF khi dùng cookie, CORS trong chain bảo mật, nguồn được phép khi gửi cookie, nhúng iframe, phương thức của thao tác xóa.

---

## 5.6 Tự kiểm tra

Sau khi hoàn thành, bạn nên tự trả lời được mà không cần xem tài liệu:

- CSRF là gì, vì sao cookie là điều kiện, khi nào được tắt.
- Cách dùng token CSRF với ứng dụng một trang: cookie, header, token chỉ sinh khi cần, token được che.
- Vì sao preflight bị 401 với Spring Security và cách sửa.
- Các header bảo mật, CSP, HSTS, và thuộc tính của cookie an toàn.
