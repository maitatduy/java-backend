# 3. Endpoint cấp token

## Mục lục

1. [Hai chain](#31-hai-chain)
2. [Controller](#32-controller)
3. [Kết quả thật](#33-kết-quả-thật)
4. [Basic hay JSON](#34-basic-hay-json)
5. [Những điều không làm ở endpoint này](#35-những-điều-không-làm-ở-endpoint-này)
6. [Câu hỏi ôn tập](#36-câu-hỏi-ôn-tập)

---

## 3.1 Hai chain

Endpoint cấp token cần **mật khẩu**, các API khác cần **token**. Hai cách xác thực khác nhau nên tách thành hai chain như module 17 phần 01.

```java
@Bean
@Order(1)
SecurityFilterChain tokenChain(HttpSecurity http) throws Exception {
    http.securityMatcher("/auth/token")
            .authorizeHttpRequests(a -> a.anyRequest().authenticated())
            .httpBasic(withDefaults())
            .csrf(c -> c.disable())
            .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS));
    return http.build();
}

@Bean
@Order(2)
SecurityFilterChain apiChain(HttpSecurity http) throws Exception {
    http.authorizeHttpRequests(a -> a
                    .requestMatchers("/auth/refresh", "/auth/logout", "/error").permitAll()
                    .requestMatchers("/api/write").hasAuthority("SCOPE_write")
                    .requestMatchers("/api/read").hasAuthority("SCOPE_read")
                    .anyRequest().authenticated())
            .oauth2ResourceServer(o -> o.jwt(withDefaults()))
            .csrf(c -> c.disable())
            .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS));
    return http.build();
}
```

| Chain | Nhận | Không nhận |
|---|---|---|
| `tokenChain` | Basic | Bearer |
| `apiChain` | Bearer | Basic, kết quả thật: 401 `WWW-Authenticate: Bearer` |

Tắt CSRF ở cả hai được vì không chain nào dùng cookie đăng nhập, module 17 phần 05.

---

## 3.2 Controller

```java
@RestController
@RequestMapping("/auth")
public class AuthController {
    private final TokenService tokens;
    private final RefreshStore refresh;

    @PostMapping("/token")
    Map<String, Object> token(Authentication auth) {
        return Map.of("access_token", tokens.accessToken(auth.getName(), auth.getAuthorities()),
                "token_type", "Bearer",
                "expires_in", tokens.ttl(),
                "refresh_token", refresh.issue(auth.getName()));
    }
}
```

`Authentication auth` là kết quả của HTTP Basic: `BasicAuthenticationFilter` đã kiểm tra mật khẩu bằng `UserDetailsService` và `PasswordEncoder`. Controller chỉ việc ký token cho người đã được xác thực. `RefreshStore` là chủ đề của phần 03.

---

## 3.3 Kết quả thật

| Request | Kết quả |
|---|---|
| `POST /auth/token -u alice:matkhau1` | 200, JSON có `access_token`, `refresh_token` |
| `POST /auth/token -u alice:sai` | 401, `WWW-Authenticate: Basic realm="Realm"` |
| `GET /auth/token -u alice:matkhau1` | 405 |
| `GET /api/me -u alice:matkhau1` | 401, `WWW-Authenticate: Bearer` |

Response đầy đủ:

```text
{"refresh_token":"LFixMtvymblBf46a44MIuFq-vmbHd2yy8tXfz2nmMcg","expires_in":300,
 "token_type":"Bearer","access_token":"eyJhbGciOiJIUzI1NiJ9...."}
```

Thứ tự trường thay đổi giữa các lần chạy vì `Map.of` không giữ thứ tự. Client không được phụ thuộc vào thứ tự trường JSON.

---

## 3.4 Basic hay JSON

| Cách | Ưu | Nhược |
|---|---|---|
| HTTP Basic | Không viết code xác thực, Spring làm hết | Client phải tạo header Base64 |
| `POST` JSON `{"username","password"}` | Quen với giao diện | Tự gọi `AuthenticationManager`, module 17 phần 03 |

Với JSON, controller gọi `authenticationManager.authenticate(...)` rồi ký token. Không cần `saveContext` như module 17, vì không dùng session.

---

## 3.5 Những điều không làm ở endpoint này

- **Không nhận mật khẩu qua query string:** URL bị ghi vào log.
- **Không trả lỗi khác nhau** cho sai mật khẩu và user không tồn tại, module 17 phần 02.
- **Không cấp token sống lâu:** 5 đến 15 phút cho access token. Muốn phiên dài, dùng refresh token ở phần 03.
- **Không quên giới hạn tần suất:** endpoint này là mục tiêu dò mật khẩu.

---

## 3.6 Câu hỏi ôn tập

1. Vì sao tách `/auth/token` ra chain riêng?
2. `Authentication` trong controller đến từ đâu?
3. Gọi `/api/me` bằng Basic thì nhận gì? Vì sao?
4. Response cấp token gồm những trường nào?
5. Kể ba điều không được làm ở endpoint cấp token.
