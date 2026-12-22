# 3. Cấu hình đầu tiên

## Mục lục

1. [User qua thuộc tính](#31-user-qua-thuộc-tính)
2. [Bean SecurityFilterChain](#32-bean-securityfilterchain)
3. [Đọc cấu hình từ trên xuống](#33-đọc-cấu-hình-từ-trên-xuống)
4. [Danh sách filter](#34-danh-sách-filter)
5. [Bật log DEBUG](#35-bật-log-debug)
6. [Cách cũ không còn dùng](#36-cách-cũ-không-còn-dùng)
7. [Câu hỏi ôn tập](#37-câu-hỏi-ôn-tập)

---

## 3.1 User qua thuộc tính

```properties
spring.security.user.name=admin
spring.security.user.password=secret123
spring.security.user.roles=ADMIN
```

Kết quả thật:

```text
> curl -u admin:secret123 localhost:8080/api/whoami
{"type":"UsernamePasswordAuthenticationToken","name":"admin","authenticated":true,"authorities":"[ROLE_ADMIN]", ...}
```

Không còn dòng mật khẩu sinh tự động trong log. Role `ADMIN` thành authority `ROLE_ADMIN`.

Cách này vẫn chỉ có **một** user và mật khẩu nằm trong file cấu hình. Phần 02 dùng `UserDetailsService` và mật khẩu đã băm.

---

## 3.2 Bean SecurityFilterChain

Để tự quyết định endpoint nào mở, endpoint nào khóa, khai báo bean `SecurityFilterChain`:

```java
@Configuration
public class SecurityConfig {

    @Bean
    SecurityFilterChain chain(HttpSecurity http) throws Exception {
        http.authorizeHttpRequests(a -> a
                .requestMatchers("/public/**", "/error").permitAll()
                .anyRequest().authenticated())
            .httpBasic(Customizer.withDefaults())
            .csrf(c -> c.disable());
        return http.build();
    }
}
```

Khi có bean này, cấu hình mặc định của Spring Boot lùi lại hoàn toàn: không còn trang đăng nhập nếu bạn không gọi `formLogin`.

Kết quả thật: **có** bean `SecurityFilterChain` nhưng chưa có user nào được khai báo thì dòng `Using generated security password` vẫn xuất hiện. Chain và user là hai việc riêng.

---

## 3.3 Đọc cấu hình từ trên xuống

| Dòng | Ý nghĩa |
|---|---|
| `authorizeHttpRequests` | Bắt đầu quy tắc phân quyền theo URL |
| `requestMatchers("/public/**", "/error").permitAll()` | Hai mẫu đường dẫn này ai cũng vào được |
| `anyRequest().authenticated()` | Mọi request còn lại phải đăng nhập |
| `httpBasic(...)` | Cho phép đăng nhập bằng header `Authorization: Basic` |
| `csrf(c -> c.disable())` | Tắt chống CSRF, chỉ đúng khi không dùng cookie, phần 05 |

Kiểu viết `a -> a...` là **lambda DSL**, cách duy nhất được hỗ trợ từ Spring Security 6. Mỗi phần cấu hình là một lambda riêng, dễ đọc hơn kiểu nối chuỗi `.and()` cũ.

`/error` phải được mở. Phần 04 của ghi chú này và phần 01 giải thích vì sao.

---

## 3.4 Danh sách filter

Kết quả thật, log DEBUG khi khởi động với cấu hình mặc định:

```text
Will secure any request with filters: DisableEncodeUrlFilter, WebAsyncManagerIntegrationFilter,
SecurityContextHolderFilter, HeaderWriterFilter, CorsFilter, CsrfFilter, LogoutFilter,
UsernamePasswordAuthenticationFilter, DefaultResourcesFilter, DefaultLoginPageGeneratingFilter,
DefaultLogoutPageGeneratingFilter, BasicAuthenticationFilter, RequestCacheAwareFilter,
SecurityContextHolderAwareRequestFilter, AnonymousAuthenticationFilter,
ExceptionTranslationFilter, AuthorizationFilter
```

17 filter, chạy theo đúng thứ tự trên. Mỗi lời gọi như `httpBasic()`, `formLogin()`, `csrf()` thêm hoặc bỏ một filter. Những filter quan trọng:

| Filter | Việc |
|---|---|
| `SecurityContextHolderFilter` | Nạp thông tin đăng nhập đã lưu, ví dụ từ session |
| `HeaderWriterFilter` | Ghi các header bảo mật của ghi chú 2 |
| `CsrfFilter` | Kiểm tra token CSRF cho POST, PUT, DELETE |
| `UsernamePasswordAuthenticationFilter` | Xử lý form `POST /login` |
| `BasicAuthenticationFilter` | Đọc header `Authorization: Basic` |
| `AnonymousAuthenticationFilter` | Gán user ẩn danh nếu chưa ai đăng nhập |
| `ExceptionTranslationFilter` | Đổi lỗi bảo mật thành 401 hoặc 403 |
| `AuthorizationFilter` | Áp quy tắc `authorizeHttpRequests` |

Phần 01 đi sâu vào kiến trúc này.

---

## 3.5 Bật log DEBUG

```properties
logging.level.org.springframework.security=DEBUG
```

Kết quả thật, vài dòng cho một request:

```text
o.s.security.web.FilterChainProxy        : Securing POST /echo
o.s.security.web.csrf.CsrfFilter         : Invalid CSRF token found for http://localhost:8080/echo
o.s.s.w.access.AccessDeniedHandlerImpl   : Responding with 403 status code
```

Đây là công cụ quan trọng nhất khi gỡ lỗi bảo mật. Response chỉ có 401 hay 403 trống, log mới cho biết filter nào từ chối và vì sao. Chỉ bật ở môi trường phát triển.

---

## 3.6 Cách cũ không còn dùng

Tài liệu và bài viết trên mạng trước năm 2022 hay dùng:

```java
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http.authorizeRequests().antMatchers("/public/**").permitAll().and().httpBasic();
    }
}
```

| Cách cũ | Cách mới |
|---|---|
| Kế thừa `WebSecurityConfigurerAdapter` | Bean `SecurityFilterChain` |
| `authorizeRequests` | `authorizeHttpRequests` |
| `antMatchers`, `mvcMatchers` | `requestMatchers` |
| Nối chuỗi bằng `.and()` | Lambda DSL |

Theo tài liệu Spring Security, `WebSecurityConfigurerAdapter` đã bị xóa từ bản 6. Gặp code kiểu cũ thì chuyển sang cách mới, đừng cố hạ phiên bản.

---

## 3.7 Câu hỏi ôn tập

1. Khai báo user qua thuộc tính có hạn chế gì?
2. Khi có bean `SecurityFilterChain`, cấu hình mặc định nào biến mất?
3. Đọc và giải thích từng dòng của chain ở mục 3.2.
4. `BasicAuthenticationFilter` và `AuthorizationFilter` làm gì? Cái nào chạy trước?
5. Vì sao nên bật log DEBUG khi gỡ lỗi? Có nên bật ở môi trường thật?
6. Chuyển một cấu hình dùng `WebSecurityConfigurerAdapter` sang cách mới thế nào?
