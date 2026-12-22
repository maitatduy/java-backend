# 3. Validator

## Mục lục

1. [Validator mặc định](#31-validator-mặc-định)
2. [Độ lệch đồng hồ 60 giây](#32-độ-lệch-đồng-hồ-60-giây)
3. [Kiểm tra issuer](#33-kiểm-tra-issuer)
4. [Validator tự viết](#34-validator-tự-viết)
5. [Audience](#35-audience)
6. [Câu hỏi ôn tập](#36-câu-hỏi-ôn-tập)

---

## 3.1 Validator mặc định

`NimbusJwtDecoder` tự dựng bằng `withSecretKey` hay `withJwkSetUri` dùng `JwtValidators.createDefault()`. Bộ này có `JwtTimestampValidator` kiểm tra `exp` và `nbf`.

Không kiểm tra:

- `iss`: token do bất kỳ ai có khóa phát hành đều qua.
- `aud`: token dành cho service khác vẫn qua.

Thay bộ validator bằng `setJwtValidator`:

```java
@Bean
NimbusJwtDecoder jwtDecoder(@Value("${app.jwt.issuer}") String issuer) {
    NimbusJwtDecoder decoder = NimbusJwtDecoder.withSecretKey(key).macAlgorithm(MacAlgorithm.HS256).build();
    decoder.setJwtValidator(JwtValidators.createDefaultWithIssuer(issuer));
    return decoder;
}
```

`createDefaultWithIssuer` gồm validator thời gian **và** issuer. Gọi `setJwtValidator` là **thay thế**, không phải thêm, nên đừng tự dựng danh sách mà quên `JwtTimestampValidator`.

---

## 3.2 Độ lệch đồng hồ 60 giây

Đồng hồ máy cấp token và máy kiểm tra không bao giờ khớp tuyệt đối. `JwtTimestampValidator` cho phép lệch 60 giây.

Thử bằng cách lùi thời điểm phát hành, token sống 60 giây. Kết quả thật:

| Token | `exp` so với bây giờ | Kết quả |
|---|---|---|
| Lùi 90 giây | Đã hết hạn 30 giây | **200** |
| Lùi 150 giây | Đã hết hạn 90 giây | 401, `Jwt expired at 2026-12-22T09:24:41Z` |

Token đã hết hạn 30 giây vẫn được chấp nhận. Hệ quả:

- Token 5 phút thực tế dùng được tới 6 phút.
- Test chờ token hết hạn phải chờ thêm hơn 60 giây.

Theo tài liệu, đổi độ lệch:

```java
new JwtTimestampValidator(Duration.ofSeconds(10));
```

---

## 3.3 Kiểm tra issuer

Cấp token với `iss` là `http://evil.example`, decoder chờ `http://localhost:8080`. Kết quả thật:

```text
{"sub":"alice","scope":"read","roles":[],"iss":"http://evil.example",...}
HTTP/1.1 401
WWW-Authenticate: Bearer error="invalid_token",
  error_description="An error occurred while attempting to decode the Jwt: The iss claim is not valid"
```

Với HS256 một ứng dụng, issuer gần như không thêm bảo vệ: ai có khóa thì cũng ghi được `iss` đúng. Issuer quan trọng khi:

- Nhiều nơi cấp token dùng chung hạ tầng JWKS.
- Môi trường thử nghiệm và môi trường thật dùng khóa giống nhau do sơ suất. Issuer khác nhau chặn token thử nghiệm dùng ở môi trường thật.

---

## 3.4 Validator tự viết

`OAuth2TokenValidator<Jwt>` là một interface một method. Ví dụ chặn token đã thu hồi ở phần 03:

```java
OAuth2TokenValidator<Jwt> notRevoked = jwt -> denylist.isRevoked(jwt.getId())
        ? OAuth2TokenValidatorResult.failure(new OAuth2Error("invalid_token", "Token has been revoked", null))
        : OAuth2TokenValidatorResult.success();

decoder.setJwtValidator(new DelegatingOAuth2TokenValidator<>(
        JwtValidators.createDefaultWithIssuer(issuer),
        notRevoked));
```

`DelegatingOAuth2TokenValidator` chạy mọi validator và gộp lỗi. Kết quả thật: token sau khi gọi `POST /api/logout` nhận 401 `Token has been revoked`.

Quy tắc khi viết validator:

- Chỉ kiểm tra claim, không gọi mạng chậm: validator chạy ở **mọi** request.
- Thông báo lỗi ASCII, ghi chú 2 mục 2.4.
- Trả `failure`, không ném ngoại lệ.

---

## 3.5 Audience

Claim `aud` cho biết token dành cho service nào. Token của service thanh toán không nên dùng được ở service đơn hàng dù cùng nơi cấp.

Theo tài liệu, Spring Security 6.5 có sẵn validator:

```java
new JwtClaimValidator<List<String>>(JwtClaimNames.AUD, aud -> aud != null && aud.contains("orders-api"));
```

Ví dụ của module chỉ có một API nên không đặt `aud`. Khi có nhiều service, cấp token với `aud` và mỗi service kiểm tra đúng tên của mình.

---

## 3.6 Câu hỏi ôn tập

1. Validator mặc định của `NimbusJwtDecoder` kiểm tra những gì?
2. `setJwtValidator` thêm hay thay thế validator?
3. Token hết hạn 30 giây có được chấp nhận không? Vì sao?
4. Khi nào kiểm tra issuer có ý nghĩa?
5. Viết validator chặn token có `jti` bị thu hồi.
