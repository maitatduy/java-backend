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

```text
src/main/java/com/backend/jwt/
├── JwtApplication.java
├── config/
│   ├── UsersConfig.java
│   ├── HsKeysConfig.java          profile mặc định
│   ├── RsKeysConfig.java          profile rs
│   └── SecurityConfig.java
├── token/
│   └── TokenService.java
└── web/
    ├── AuthController.java
    └── KeysController.java        JWKS, profile rs
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `UsersConfig.java` | Ghi chú 2 | `alice` có `read`, `admin` có `read`, `write`, `ROLE_ADMIN` |
| `HsKeysConfig.java` | Ghi chú 1 | Khóa từ cấu hình, kiểm tra độ dài, encoder và decoder HS256 |
| `RsKeysConfig.java` | Ghi chú 4 | Hai khóa `k1`, `k2`, `JWKSource`, decoder đọc JWKS |
| `SecurityConfig.java` | Ghi chú 3 | Chain Basic cho `/auth/token`, chain resource server cho phần còn lại |
| `TokenService.java` | Ghi chú 2 | Claim chuẩn, `scope`, `roles`, `jti`, header có `kid` khi dùng RSA |
| `AuthController.java` | Ghi chú 3 | `POST /auth/token` trả `access_token`, `token_type`, `expires_in` |
| `KeysController.java` | Ghi chú 4 | `GET /.well-known/jwks.json` chỉ có phần công khai |

---

## 5.3 Lỗi thường gặp khi chạy

| Thông báo hoặc hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `KeyLengthException: The secret length must be at least 256 bits` | Khóa HS256 dưới 32 byte | Ghi chú 1 mục 1.4 |
| `IllegalArgumentException: expiresAt must be after issuedAt` | `ttl` bằng 0 hoặc âm | Ghi chú 2 mục 2.5 |
| `Failed to select a key since there are multiple for the signing algorithm` | Nhiều khóa, header thiếu `kid` | Ghi chú 4 mục 4.3 |
| `/auth/token` trả 401 `WWW-Authenticate: Bearer` | Chain resource server đứng trước chain Basic | Đặt `@Order` và `securityMatcher` đúng |
| Không còn mật khẩu sinh ngẫu nhiên trong log | Starter resource server tắt user mặc định | Khai báo `UserDetailsService` |
| Token RS256 bị từ chối sau khi khởi động lại | Khóa sinh lúc khởi động | Nạp khóa từ file hoặc kho bí mật |

---

## 5.4 Cách chạy

```powershell
.\mvnw.cmd spring-boot:run
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.profiles=rs"
```

```bash
curl -s -u alice:matkhau1 -X POST localhost:8080/auth/token
curl -s localhost:8080/.well-known/jwks.json
```

Kết quả thật của hai profile:

```text
mặc định:  {"alg":"HS256"}             token 265 ký tự, chữ ký 32 byte
rs:        {"kid":"k1","alg":"RS256"}  token 579 ký tự, chữ ký 256 byte
```

---

## 5.5 Bài tập

1. **Khóa từ cấu hình:** viết `HsKeysConfig`, đọc khóa từ biến môi trường `APP_JWT_SECRET`. Kiểm tra lúc khởi động và báo lỗi rõ ràng khi khóa ngắn.
2. **TokenService:** cấp token có `iss`, `sub`, `iat`, `exp`, `jti`, `scope`. Giải mã và đối chiếu từng claim.
3. **Hai chain:** viết chain Basic cho `/auth/token` và chain resource server. Kiểm tra bốn dòng của bảng ở ghi chú 3 mục 3.3.
4. **Đăng nhập JSON:** thêm `POST /auth/login` nhận JSON, dùng `AuthenticationManager`. So sánh với Basic.
5. **Không trả mảng rỗng:** chỉ thêm `roles` khi user có role. Kiểm tra token của `alice`.
6. **RSA:** chuyển sang profile `rs`. Kiểm tra header có `kid`, JWKS không có `d`.
7. **Thiếu kid:** bỏ `keyId` khỏi header khi có hai khóa. Ghi lại thông báo lỗi, rồi sửa.
8. **Khóa từ file:** tạo `private.pem` và `public.pem` bằng OpenSSL, nạp vào ứng dụng. Kiểm tra token còn dùng được sau khi khởi động lại.
9. **Thời gian sống:** cấu hình `ttl` 60 giây. Đo token bị từ chối sau bao lâu, đối chiếu với phần 02 ghi chú 3.
10. **Tìm lỗi:** cấu hình dưới đây có đúng năm lỗi. Tìm và sửa cả năm.

```java
@Configuration
public class JwtConfig {
    private final SecretKey key = new SecretKeySpec("secret123".getBytes(), "HmacSHA256");

    @Bean JwtEncoder jwtEncoder() { return new NimbusJwtEncoder(new ImmutableSecret<>(key)); }

    @Bean JwtDecoder jwtDecoder() {
        return NimbusJwtDecoder.withSecretKey(key).macAlgorithm(MacAlgorithm.HS256).build();
    }

    @Bean @Order(1)
    SecurityFilterChain apiChain(HttpSecurity http) throws Exception {
        http.authorizeHttpRequests(a -> a.anyRequest().authenticated())
                .oauth2ResourceServer(o -> o.jwt(withDefaults()))
                .csrf(c -> c.disable())
                .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS));
        return http.build();
    }

    @Bean @Order(2)
    SecurityFilterChain tokenChain(HttpSecurity http) throws Exception {
        http.securityMatcher("/auth/token")
                .authorizeHttpRequests(a -> a.anyRequest().authenticated())
                .httpBasic(withDefaults())
                .csrf(c -> c.disable())
                .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS));
        return http.build();
    }
}

@RestController
class TokenController {
    private final JwtEncoder encoder;

    TokenController(JwtEncoder encoder) { this.encoder = encoder; }

    @GetMapping("/auth/token")
    String token(Authentication auth, @RequestHeader("Authorization") String basic) {
        Instant now = Instant.now();
        JwtClaimsSet claims = JwtClaimsSet.builder()
                .issuer("http://localhost:8080")
                .subject(auth.getName())
                .issuedAt(now)
                .expiresAt(now.plus(30, ChronoUnit.DAYS))
                .claim("scope", auth.getAuthorities().stream()
                        .map(GrantedAuthority::getAuthority).collect(Collectors.joining(" ")))
                .claim("credentials", basic)
                .build();
        return encoder.encode(JwtEncoderParameters.from(JwsHeader.with(MacAlgorithm.HS256).build(), claims))
                .getTokenValue();
    }
}
```

Gợi ý: khóa, thứ tự chain, phương thức HTTP, thời gian sống, thứ được đưa vào payload.

---

## 5.6 Tự kiểm tra

Sau khi hoàn thành, bạn nên tự trả lời được mà không cần xem tài liệu:

- Cách tạo `JwtEncoder` cho HS256 và RS256.
- Các claim nên có trong access token và vì sao.
- Vì sao endpoint cấp token cần chain riêng.
- Vai trò của `kid` và endpoint JWKS.
