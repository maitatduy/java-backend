# 4. Nhiều chain và filter tự viết

## Mục lục

1. [Vì sao cần nhiều chain](#41-vì-sao-cần-nhiều-chain)
2. [Khai báo hai chain](#42-khai-báo-hai-chain)
3. [Kết quả từng chain](#43-kết-quả-từng-chain)
4. [API trả 302 thay vì 401](#44-api-trả-302-thay-vì-401)
5. [Filter tự viết](#45-filter-tự-viết)
6. [Filter chạy hai lần](#46-filter-chạy-hai-lần)
7. [Câu hỏi ôn tập](#47-câu-hỏi-ôn-tập)

---

## 4.1 Vì sao cần nhiều chain

Một ứng dụng thường có hai kiểu client:

| Phần | Client | Cần |
|---|---|---|
| `/api/**` | Ứng dụng di động, giao diện JavaScript | Header `Authorization`, không session, không CSRF, trả 401 |
| Còn lại | Trình duyệt | Form đăng nhập, session, CSRF, chuyển tới `/login` |

Một chain không thể vừa không trạng thái vừa có session. Hai chain giải quyết việc đó.

---

## 4.2 Khai báo hai chain

```java
@Bean
@Order(1)
SecurityFilterChain apiChain(HttpSecurity http, AuditFilter audit) throws Exception {
    http.securityMatcher("/api/**")
        .authorizeHttpRequests(a -> a.anyRequest().authenticated())
        .httpBasic(Customizer.withDefaults())
        .csrf(c -> c.disable())
        .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
        .addFilterBefore(audit, BasicAuthenticationFilter.class);
    return http.build();
}

@Bean
@Order(2)
SecurityFilterChain webChain(HttpSecurity http) throws Exception {
    http.authorizeHttpRequests(a -> a
            .requestMatchers("/public/**").permitAll()
            .anyRequest().authenticated())
        .formLogin(Customizer.withDefaults());
    return http.build();
}
```

| Điểm | Ý nghĩa |
|---|---|
| `securityMatcher("/api/**")` | Chain này chỉ nhận request bắt đầu bằng `/api/` |
| `@Order(1)` | Được thử trước |
| Chain 2 không có `securityMatcher` | Nhận mọi request còn lại, nên phải có thứ tự sau cùng |
| `STATELESS` | Không tạo, không đọc session |

Chain không có `securityMatcher` mà đứng trước sẽ nuốt mọi request, chain sau không bao giờ chạy.

---

## 4.3 Kết quả từng chain

Kết quả thật:

| Request | Kết quả |
|---|---|
| `GET /api/whoami` với Basic đúng | 200, không có `Set-Cookie` |
| `POST /api/echo` với Basic đúng, không token CSRF | 200 |
| `GET /hello` chưa đăng nhập | 302 tới `/login`, có `Set-Cookie: JSESSIONID` |
| `GET /hello` với Basic đúng | 302 tới `/login`, chain web không bật Basic |

Dòng cuối cho thấy mỗi chain độc lập: chain web không hiểu header Basic dù chain API hiểu.

---

## 4.4 API trả 302 thay vì 401

Kết quả thật, `GET /api/whoami` khi chưa đăng nhập:

```text
HTTP/1.1 302
WWW-Authenticate: Basic realm="Realm"
Set-Cookie: JSESSIONID=...
Location: http://localhost:8080/login;jsessionid=...
```

Header `WWW-Authenticate` chứng tỏ chain API đã trả 401. Rồi:

1. Tomcat chuyển tiếp lỗi tới `/error`.
2. `/error` không khớp `/api/**`, nên rơi vào chain web.
3. Chain web thấy người lạ, đổi thành 302 tới `/login` và tạo session.

Client API nhận một trang HTML đăng nhập. Đây là cùng nguyên nhân với ghi chú 4 phần 00, nhưng hậu quả nặng hơn. Sửa bằng cách mở `/error` trong chain web. Kết quả thật sau khi sửa:

```text
HTTP/1.1 401
WWW-Authenticate: Basic realm="Realm"
{"timestamp":"...","status":401,"error":"Unauthorized","path":"/api/whoami"}
```

---

## 4.5 Filter tự viết

Một filter ghi nhật ký mỗi request API:

```java
@Component
public class AuditFilter extends GenericFilterBean {
    public static final AtomicInteger CALLS = new AtomicInteger();

    @Override
    public void doFilter(ServletRequest req, ServletResponse res, FilterChain chain)
            throws IOException, ServletException {
        logger.warn("AUDIT call " + CALLS.incrementAndGet() + " " + ((HttpServletRequest) req).getRequestURI());
        chain.doFilter(req, res);
    }
}
```

Gắn vào chain bằng vị trí so với một filter có sẵn:

| Method | Vị trí |
|---|---|
| `addFilterBefore(f, X.class)` | Ngay trước filter `X` |
| `addFilterAfter(f, X.class)` | Ngay sau filter `X` |
| `addFilterAt(f, X.class)` | Cùng vị trí với `X` |

Filter xác thực bằng token ở module 18 cũng được gắn kiểu này, thường trước `UsernamePasswordAuthenticationFilter` hoặc `BasicAuthenticationFilter`.

---

## 4.6 Filter chạy hai lần

Kết quả thật, log sau hai lần gọi `/api/whoami` và một lần gọi `/public/whoami`:

```text
AUDIT call 1 /api/whoami
AUDIT call 2 /api/whoami
AUDIT call 3 /api/whoami
AUDIT call 4 /api/whoami
AUDIT call 5 /public/whoami
```

Mỗi request API làm filter chạy **hai lần**, request web chạy một lần. Lý do: Spring Boot tự đăng ký **mọi bean** kiểu `Filter` thành filter servlet. Filter vừa chạy trong Tomcat, vừa chạy trong chain bảo mật.

| Cách sửa | Khi nào |
|---|---|
| Không đánh dấu `@Component`, tạo bằng `new` trong cấu hình | Filter đơn giản |
| Khai báo `FilterRegistrationBean` với `setEnabled(false)` | Filter cần tiêm phụ thuộc |
| Kế thừa `OncePerRequestFilter` | Theo tài liệu, bảo đảm chạy một lần mỗi request |

```java
@Bean
FilterRegistrationBean<AuditFilter> auditRegistration(AuditFilter f) {
    FilterRegistrationBean<AuditFilter> r = new FilterRegistrationBean<>(f);
    r.setEnabled(false);
    return r;
}
```

Kết quả thật sau khi sửa: mỗi request tăng bộ đếm đúng một.

Filter chạy hai lần là lỗi khó thấy: ghi log đôi, đếm sai giới hạn tốc độ, hay trừ tiền hai lần nếu filter có ghi dữ liệu.

---

## 4.7 Câu hỏi ôn tập

1. Khi nào cần hai `SecurityFilterChain`?
2. `securityMatcher` và `@Order` dùng để làm gì? Chain không có `securityMatcher` nên đặt ở đâu?
3. Vì sao chain web không nhận header Basic dù chain API nhận?
4. Giải thích vì sao request API chưa đăng nhập nhận 302 tới `/login`.
5. Vì sao filter đánh dấu `@Component` chạy hai lần? Kể hai cách sửa.
