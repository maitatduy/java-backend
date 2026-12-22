# 1. Cấu hình resource server

## Mục lục

1. [Resource server là gì](#11-resource-server-là-gì)
2. [Một dòng cấu hình](#12-một-dòng-cấu-hình)
3. [Bên trong filter](#13-bên-trong-filter)
4. [Decoder từ bean hay thuộc tính](#14-decoder-từ-bean-hay-thuộc-tính)
5. [JwtAuthenticationToken](#15-jwtauthenticationtoken)
6. [Câu hỏi ôn tập](#16-câu-hỏi-ôn-tập)

---

## 1.1 Resource server là gì

Trong OAuth2, resource server là service giữ **dữ liệu**, nhận access token và quyết định cho truy cập hay không. Nó không cấp token, không biết mật khẩu.

| Vai trò | Trong module này |
|---|---|
| Nơi cấp token | `POST /auth/token` ở phần 01 |
| Resource server | Chain thứ hai, mọi đường dẫn `/api/**` |

Hai vai trò nằm cùng một ứng dụng cho dễ học. Ở hệ thống nhiều service, mỗi service là một resource server, chỉ một nơi cấp token.

---

## 1.2 Một dòng cấu hình

```java
http.oauth2ResourceServer(o -> o.jwt(withDefaults()));
```

Dòng này cần một bean `JwtDecoder`. Phần 01 đã tạo:

```java
@Bean
NimbusJwtDecoder jwtDecoder() {
    return NimbusJwtDecoder.withSecretKey(key).macAlgorithm(MacAlgorithm.HS256).build();
}
```

Với RS256, decoder tải khóa công khai từ JWKS:

```java
@Bean
NimbusJwtDecoder jwtDecoder() {
    return NimbusJwtDecoder.withJwkSetUri("http://localhost:8080/.well-known/jwks.json").build();
}
```

---

## 1.3 Bên trong filter

`oauth2ResourceServer` thêm `BearerTokenAuthenticationFilter` vào chuỗi filter:

```text
Authorization: Bearer eyJ...
        │
BearerTokenAuthenticationFilter
        │ BearerTokenResolver: tách token khỏi header
        │ JwtAuthenticationProvider
        │    ├─ JwtDecoder.decode: kiểm tra chữ ký, chạy validator
        │    └─ JwtAuthenticationConverter: claim thành authority
        ▼
SecurityContext có JwtAuthenticationToken
```

| Trường hợp | Filter làm gì |
|---|---|
| Không có header Bearer | Bỏ qua, request đi tiếp như ẩn danh, quy tắc phân quyền trả 401 |
| Token hỏng | Gọi `BearerTokenAuthenticationEntryPoint` trả 401 ngay |
| Token đúng | Lưu `Authentication`, đi tiếp |

Header `Authorization: Basic ...` cũng bị bỏ qua: kết quả thật ở phần 01, Basic vào `/api/me` trả 401 `WWW-Authenticate: Bearer`.

---

## 1.4 Decoder từ bean hay thuộc tính

Thay vì viết bean, theo tài liệu Spring Boot tạo decoder từ thuộc tính:

| Thuộc tính | Decoder được tạo |
|---|---|
| `spring.security.oauth2.resourceserver.jwt.issuer-uri` | Tìm JWKS qua tài liệu khám phá của issuer, kiểm tra cả `iss` |
| `spring.security.oauth2.resourceserver.jwt.jwk-set-uri` | Đọc JWKS từ URL |
| `spring.security.oauth2.resourceserver.jwt.public-key-location` | Đọc khóa công khai PEM |

Không có thuộc tính nào cho khóa bí mật HS256, nên ví dụ HS256 phải tự viết bean. Khi đã có bean `JwtDecoder`, Boot không tạo thêm.

Thuộc tính `issuer-uri` gọi tới máy chủ xác thực lúc khởi động. Module 19 dùng cách này với máy chủ OAuth2 thật.

---

## 1.5 JwtAuthenticationToken

Kết quả thật của `GET /api/me`:

```text
{"name":"alice","type":"JwtAuthenticationToken","authorities":"[SCOPE_read]",
 "claims":"[sub, scope, roles, iss, exp, iat, jti]"}
```

```java
@GetMapping("/me")
Map<String, Object> me(Authentication auth, @AuthenticationPrincipal Jwt jwt) {
    return Map.of("name", auth.getName(),
            "type", auth.getClass().getSimpleName(),
            "authorities", auth.getAuthorities().toString(),
            "claims", jwt.getClaims().keySet().toString());
}
```

| Lấy gì | Cách |
|---|---|
| Tên | `auth.getName()`, mặc định là claim `sub` |
| Toàn bộ token | `@AuthenticationPrincipal Jwt jwt` |
| Một claim | `jwt.getClaimAsString("scope")`, `jwt.getClaimAsStringList("roles")` |
| `jti`, hạn | `jwt.getId()`, `jwt.getExpiresAt()` |

`Jwt` là bản đã giải mã và kiểm tra. Không tự giải mã lại header `Authorization` trong controller.

---

## 1.6 Câu hỏi ôn tập

1. Resource server khác nơi cấp token ở điểm nào?
2. `oauth2ResourceServer(o -> o.jwt(...))` cần bean gì?
3. Request không có Bearer token đi qua filter thế nào?
4. Ba thuộc tính Boot dùng để tạo decoder là gì? Vì sao HS256 phải tự viết bean?
5. Lấy claim `roles` trong controller bằng cách nào?
