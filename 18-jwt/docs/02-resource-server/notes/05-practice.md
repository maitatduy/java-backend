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
├── config/
│   ├── HsKeysConfig.java          decoder và validator
│   └── SecurityConfig.java        chain resource server, converter
└── web/
    └── ApiController.java         /api/me, /api/read, /api/write, /api/admin
tools/
└── break-token.js                 sửa payload, alg none, ký lại
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `HsKeysConfig.java` | Ghi chú 1, 3 | Decoder HS256, `createDefaultWithIssuer`, validator tự viết |
| `SecurityConfig.java` | Ghi chú 1, 4 | `oauth2ResourceServer`, `hasAuthority("SCOPE_...")`, converter cho `roles` |
| `ApiController.java` | Ghi chú 1, 4 | `@AuthenticationPrincipal Jwt`, `@PreAuthorize("hasRole('ADMIN')")` |
| `break-token.js` | Ghi chú 2 | Tạo từng loại token hỏng để đọc thông báo lỗi |

---

## 5.3 Lỗi thường gặp khi chạy

| Thông báo hoặc hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| Mọi request 403 `insufficient_scope` | Quy tắc viết `hasAuthority("write")` thiếu `SCOPE_` | Ghi chú 4 mục 4.2 |
| `hasRole('ADMIN')` luôn 403 | Converter mặc định bỏ qua claim `roles` | Ghi chú 4 mục 4.4 |
| Token hết hạn vẫn dùng được | Độ lệch 60 giây, hoặc `setJwtValidator` đã bỏ mất validator thời gian | Ghi chú 3 mục 3.1, 3.2 |
| `error_description="Invalid token"` thay cho câu tự viết | Thông báo có ký tự ngoài ASCII | Ghi chú 2 mục 2.4 |
| `The iss claim is not valid` | `app.jwt.issuer` của nơi cấp và nơi kiểm tra khác nhau, kể cả dấu `/` cuối | Đồng bộ cấu hình |
| `no matching key(s) found` | `kid` lạ hoặc sai thuật toán | Phần 04 ghi chú 3 |

---

## 5.4 Cách chạy

```powershell
.\mvnw.cmd spring-boot:run
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.arguments=--app.jwt.roles-converter=true"
```

```bash
T=$(curl -s -u admin:matkhau1 -X POST localhost:8080/auth/token | node -e '...lấy access_token...')
curl -s -H "Authorization: Bearer $T" localhost:8080/api/me
curl -s -i -H "Authorization: Bearer $T" localhost:8080/api/admin
```

Kết quả thật với `admin`:

```text
converter mặc định:  [SCOPE_read, SCOPE_write]               /api/admin -> 403
converter tự viết:   [SCOPE_read, SCOPE_write, ROLE_ADMIN]   /api/admin -> 200
```

---

## 5.5 Bài tập

1. **Cấu hình:** bật `oauth2ResourceServer` với decoder HS256. Gọi `/api/me` với token của `alice` và đọc các trường.
2. **Bảng lỗi:** tạo lại từng dòng của bảng ở ghi chú 2 mục 2.2. Ghi lại dòng nào kết quả khác với tài liệu.
3. **Thứ tự kiểm tra:** tạo token ký sai khóa và đã hết hạn. Lỗi nào được báo? Vì sao như vậy là an toàn?
4. **Độ lệch đồng hồ:** đo chính xác token hết hạn bao lâu thì bị từ chối. Đổi độ lệch còn 10 giây và đo lại.
5. **Issuer:** cấu hình issuer có dấu `/` cuối ở nơi cấp, không có ở nơi kiểm tra. Ghi lại kết quả.
6. **Validator tự viết:** chặn token có `sub` nằm trong danh sách tài khoản bị khóa. Thông báo lỗi phải hiện đúng trong header.
7. **Scope:** thêm endpoint `DELETE /api/items/{id}` cần scope `delete`. Cấp scope đó cho một user mới và kiểm tra 403, 200.
8. **Roles:** viết converter cho `roles`. Kiểm tra cả `SCOPE_` và `ROLE_` đều còn.
9. **Tên:** đổi claim làm tên sang `preferred_username`. Cấp token có claim đó và kiểm tra `auth.getName()`.
10. **Tìm lỗi:** cấu hình dưới đây có đúng năm lỗi. Tìm và sửa cả năm.

```java
@Bean
NimbusJwtDecoder jwtDecoder(Denylist denylist) {
    NimbusJwtDecoder d = NimbusJwtDecoder.withSecretKey(key).macAlgorithm(MacAlgorithm.HS256).build();
    OAuth2TokenValidator<Jwt> notRevoked = jwt -> denylist.isRevoked(jwt.getId())
            ? OAuth2TokenValidatorResult.failure(new OAuth2Error("invalid_token", "Token đã bị thu hồi", null))
            : OAuth2TokenValidatorResult.success();
    d.setJwtValidator(new DelegatingOAuth2TokenValidator<>(
            new JwtIssuerValidator("http://localhost:8080"), notRevoked));
    return d;
}

@Bean
SecurityFilterChain api(HttpSecurity http) throws Exception {
    http.authorizeHttpRequests(a -> a
                    .requestMatchers("/api/write").hasAuthority("write")
                    .requestMatchers("/api/admin/**").hasRole("ADMIN")
                    .anyRequest().authenticated())
            .oauth2ResourceServer(o -> o.jwt(withDefaults()))
            .csrf(c -> c.disable())
            .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS));
    return http.build();
}

@GetMapping("/api/me")
String me(@RequestHeader("Authorization") String header) {
    String payload = header.substring(7).split("\.")[1];
    return new String(Base64.getUrlDecoder().decode(payload));
}
```

Gợi ý: validator nào bị mất, ngôn ngữ của thông báo lỗi, tên authority, claim `roles`, cách controller đọc token.

---

## 5.6 Tự kiểm tra

Sau khi hoàn thành, bạn nên tự trả lời được mà không cần xem tài liệu:

- `BearerTokenAuthenticationFilter` làm gì với request có và không có token.
- Đọc và giải thích từng thông báo trong `WWW-Authenticate`.
- Validator mặc định, độ lệch đồng hồ, cách thêm issuer và validator riêng.
- Cách claim thành authority và cách viết converter cho `roles`.
