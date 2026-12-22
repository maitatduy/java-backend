# 4. RSA và kid

## Mục lục

1. [Tạo cặp khóa](#41-tạo-cặp-khóa)
2. [Encoder với JWKSource](#42-encoder-với-jwksource)
3. [Nhiều khóa cần kid](#43-nhiều-khóa-cần-kid)
4. [Công bố khóa công khai](#44-công-bố-khóa-công-khai)
5. [Khóa thật lấy từ đâu](#45-khóa-thật-lấy-từ-đâu)
6. [Câu hỏi ôn tập](#46-câu-hỏi-ôn-tập)

---

## 4.1 Tạo cặp khóa

Trong ví dụ học, cặp khóa được sinh lúc khởi động bằng Nimbus:

```java
RSAKey k1 = new RSAKeyGenerator(2048).keyID("k1").generate();
RSAKey k2 = new RSAKeyGenerator(2048).keyID("k2").generate();
```

`RSAKey` là một JWK: chứa cả khóa riêng và khóa công khai, kèm `kid`. `toPublicJWK()` trả bản chỉ có phần công khai.

Kết quả thật, lấy token rồi khởi động lại ứng dụng và gửi lại token cũ:

| Thuật toán | Cùng lần chạy | Sau khi khởi động lại |
|---|---|---|
| RS256, khóa sinh lúc khởi động | 200 | 401, `Signed JWT rejected: Invalid signature` |
| HS256, khóa trong cấu hình | 200 | 200 |

Khóa mới vẫn mang `kid` là `k1`, nên decoder tìm thấy khóa nhưng chữ ký không khớp. Trong môi trường thật, khóa phải được nạp từ nơi lưu trữ bền vững, mục 4.5.

---

## 4.2 Encoder với JWKSource

```java
@Bean
JwtEncoder jwtEncoder(KeyStore ks) {
    JWKSource<SecurityContext> source =
            (selector, ctx) -> selector.select(new JWKSet(new ArrayList<>(ks.all.values())));
    return new NimbusJwtEncoder(source);
}
```

`JWKSource` là nguồn khóa. Khi ký, Nimbus tạo một `JWKSelector` từ header: thuật toán, `kid`. Bộ chọn lọc ra khóa phù hợp trong nguồn.

Header phải ghi rõ thuật toán và `kid`:

```java
JwsHeader header = JwsHeader.with(SignatureAlgorithm.RS256).keyId("k1").build();
```

Kết quả thật, header của token:

```text
{"kid":"k1","alg":"RS256"}
```

---

## 4.3 Nhiều khóa cần kid

Nguồn có hai khóa `k1` và `k2`, header **không** có `kid`. Kết quả thật: `POST /auth/token` trả 500, log:

```text
JwtEncodingException: Failed to select a key since there are multiple for the signing algorithm [null];
please specify a selector in NimbusJwsEncoder#setJwkSelector
```

Nimbus không đoán khóa nào. Hai cách sửa:

| Cách | Khi nào |
|---|---|
| Luôn đặt `keyId` trong header | Khi chủ động xoay khóa, nên dùng |
| `encoder.setJwkSelector(...)` | Khi muốn chọn khóa theo quy tắc riêng, theo tài liệu |

Nguồn chỉ có một khóa thì không cần `kid` để ký, nhưng vẫn nên đặt: resource server dùng `kid` để tìm khóa kiểm tra.

---

## 4.4 Công bố khóa công khai

```java
@GetMapping("/.well-known/jwks.json")
Map<String, Object> jwks() {
    return ks.publicSet().toJSONObject();
}
```

`publicSet()` gọi `toPublicJWK()` cho từng khóa. Kết quả thật:

```text
{"keys":[{"kty":"RSA","e":"AQAB","kid":"k1","n":"s0Y5WVa8uH6ye82MPVFNfHik-xZOA1KJlidnvfQgmRUD..."}]}
```

| Trường | Ý nghĩa |
|---|---|
| `kty` | Loại khóa, RSA |
| `kid` | Mã khóa, khớp với header token |
| `n`, `e` | Modulus và số mũ công khai |

Không có `d`, `p`, `q`: các thành phần của khóa riêng. Nếu thấy `d` trong JWKS công khai là khóa riêng đã bị lộ.

Đường dẫn này phải `permitAll`, vì service khác cần tải nó **trước** khi kiểm tra được bất kỳ token nào.

---

## 4.5 Khóa thật lấy từ đâu

| Cách | Ghi chú |
|---|---|
| Sinh lúc khởi động | Chỉ để học. Khởi động lại là mất mọi token |
| File PEM, đường dẫn trong biến môi trường | Đơn giản, nhớ không commit file khóa riêng |
| Keystore Java, kho bí mật | Môi trường thật |
| Máy chủ xác thực như Keycloak | Bạn không giữ khóa, chỉ kiểm tra bằng JWKS, module 19 |

Tạo cặp khóa PEM bằng OpenSSL:

```bash
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out private.pem
openssl rsa -in private.pem -pubout -out public.pem
```

Theo tài liệu, Spring Boot đọc được khóa công khai bằng thuộc tính `spring.security.oauth2.resourceserver.jwt.public-key-location`.

---

## 4.6 Câu hỏi ôn tập

1. `RSAKey` chứa những gì? `toPublicJWK()` bỏ đi phần nào?
2. `JWKSource` và `JWKSelector` phối hợp thế nào khi ký?
3. Nhiều khóa mà không có `kid` thì lỗi gì?
4. JWKS công khai không được chứa trường nào?
5. Vì sao endpoint JWKS phải mở công khai?
