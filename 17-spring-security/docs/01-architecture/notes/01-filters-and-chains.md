# 1. Filter và chuỗi filter

## Mục lục

1. [Nhắc lại filter servlet](#11-nhắc-lại-filter-servlet)
2. [Ba tầng của Spring Security](#12-ba-tầng-của-spring-security)
3. [DelegatingFilterProxy](#13-delegatingfilterproxy)
4. [FilterChainProxy](#14-filterchainproxy)
5. [SecurityFilterChain](#15-securityfilterchain)
6. [Đường đi của một request](#16-đường-đi-của-một-request)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Nhắc lại filter servlet

Trong Tomcat, mỗi request đi qua một chuỗi **filter** trước khi tới `DispatcherServlet` của Spring MVC. Mỗi filter có thể:

- Đọc, sửa request và response.
- Gọi `chain.doFilter(req, res)` để chuyển tiếp cho filter sau.
- **Không** gọi `doFilter` mà tự trả response, ví dụ 401. Khi đó controller không bao giờ chạy.

```java
public void doFilter(ServletRequest req, ServletResponse res, FilterChain chain) {
    // trước controller
    chain.doFilter(req, res);
    // sau controller
}
```

Spring Security là một tập filter như vậy.

---

## 1.2 Ba tầng của Spring Security

```text
Tomcat
 └── chuỗi filter servlet
      ├── ... các filter khác
      ├── DelegatingFilterProxy  tên springSecurityFilterChain
      │    └── FilterChainProxy
      │         ├── SecurityFilterChain 1  securityMatcher /api/**
      │         │     ├── CsrfFilter, BasicAuthenticationFilter, ...
      │         └── SecurityFilterChain 2  mọi request còn lại
      │               ├── CsrfFilter, UsernamePasswordAuthenticationFilter, ...
      └── DispatcherServlet  controller
```

| Tầng | Là gì | Ai tạo |
|---|---|---|
| `DelegatingFilterProxy` | Filter servlet duy nhất mà Tomcat biết | Spring Boot đăng ký |
| `FilterChainProxy` | Bean Spring chọn chain phù hợp | Spring Security |
| `SecurityFilterChain` | Danh sách filter cho một nhóm request | Bạn khai báo bằng `@Bean` |

---

## 1.3 DelegatingFilterProxy

Tomcat khởi động filter trước khi Spring tạo xong bean. `DelegatingFilterProxy` là cầu nối: nó được đăng ký với Tomcat, và khi có request thì tìm bean tên `springSecurityFilterChain` trong Spring rồi chuyển việc cho bean đó.

Nhờ vậy mọi filter bảo mật đều là bean Spring, có thể tiêm phụ thuộc như mọi bean khác.

---

## 1.4 FilterChainProxy

`FilterChainProxy` là bean `springSecurityFilterChain`. Với mỗi request, nó:

1. Duyệt các `SecurityFilterChain` theo thứ tự.
2. Chọn chain **đầu tiên** có `securityMatcher` khớp với request.
3. Chạy lần lượt các filter của chain đó.

Mỗi request chỉ đi qua **một** chain. Dòng `Securing GET /hello` trong log DEBUG là của `FilterChainProxy`.

Nó cũng làm vài việc chung cho mọi chain, ví dụ theo tài liệu là chặn đường dẫn nguy hiểm như có `..` hay `;` qua `HttpFirewall`, và dọn `SecurityContext` sau mỗi request.

---

## 1.5 SecurityFilterChain

Một bean `SecurityFilterChain` gồm:

- Một `securityMatcher`: chain này áp dụng cho request nào. Không khai báo thì là mọi request.
- Một danh sách filter có thứ tự, sinh ra từ các lời gọi `httpBasic()`, `formLogin()`, `csrf()`.

Phần 00 đã thấy chain mặc định có 17 filter. Một chain cho API dùng HTTP Basic, tắt CSRF, có ít filter hơn vì không cần trang đăng nhập hay `CsrfFilter`.

---

## 1.6 Đường đi của một request

`GET /api/whoami` với header `Authorization: Basic ...`:

| Bước | Thành phần | Việc |
|---|---|---|
| 1 | `DelegatingFilterProxy` | Chuyển cho `FilterChainProxy` |
| 2 | `FilterChainProxy` | Chọn chain có `securityMatcher("/api/**")` |
| 3 | `SecurityContextHolderFilter` | Chuẩn bị chỗ chứa thông tin đăng nhập |
| 4 | `HeaderWriterFilter` | Hẹn ghi header bảo mật vào response |
| 5 | `BasicAuthenticationFilter` | Đọc header, kiểm tra mật khẩu, lưu `Authentication` |
| 6 | `AnonymousAuthenticationFilter` | Bỏ qua vì đã có người đăng nhập |
| 7 | `ExceptionTranslationFilter` | Bọc các bước sau, đổi lỗi thành 401 hoặc 403 |
| 8 | `AuthorizationFilter` | Kiểm tra quy tắc `authenticated()` |
| 9 | `DispatcherServlet` | Gọi controller |

Nếu mật khẩu sai, bước 5 trả 401 ngay và không có bước nào sau đó chạy.

---

## 1.7 Câu hỏi ôn tập

1. Một filter servlet có thể làm gì với request? Làm sao để chặn request không tới controller?
2. Vì sao cần `DelegatingFilterProxy`?
3. `FilterChainProxy` chọn chain thế nào? Một request đi qua mấy chain?
4. Một `SecurityFilterChain` gồm những gì?
5. Kể lại đường đi của một request có header Basic đúng và một request sai mật khẩu.
