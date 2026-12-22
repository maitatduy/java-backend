# 2. JwtEncoder

## Mục lục

1. [Ba thành phần](#21-ba-thành-phần)
2. [TokenService](#22-tokenservice)
3. [scope và roles](#23-scope-và-roles)
4. [Token được tạo ra](#24-token-được-tạo-ra)
5. [Lỗi khi tạo claim](#25-lỗi-khi-tạo-claim)
6. [Câu hỏi ôn tập](#26-câu-hỏi-ôn-tập)

---

## 2.1 Ba thành phần

| Lớp | Vai trò |
|---|---|
| `JwtClaimsSet` | Payload: `iss`, `sub`, `exp`, claim tự đặt |
| `JwsHeader` | Header: thuật toán, `kid` |
| `JwtEncoder` | Ký và trả về `Jwt`, lấy chuỗi bằng `getTokenValue()` |

```java
String token = encoder.encode(JwtEncoderParameters.from(header, claims)).getTokenValue();
```

---

## 2.2 TokenService

```java
@Service
public class TokenService {
    private final JwtEncoder encoder;
    private final String issuer;
    private final long ttl;

    TokenService(JwtEncoder encoder,
                 @Value("${app.jwt.issuer}") String issuer,
                 @Value("${app.jwt.ttl}") long ttl) {
        this.encoder = encoder;
        this.issuer = issuer;
        this.ttl = ttl;
    }

    public String accessToken(String username, Collection<? extends GrantedAuthority> authorities) {
        List<String> all = authorities.stream().map(GrantedAuthority::getAuthority).toList();
        String scope = String.join(" ", all.stream().filter(a -> !a.startsWith("ROLE_")).toList());
        List<String> roles = all.stream().filter(a -> a.startsWith("ROLE_")).map(a -> a.substring(5)).toList();

        Instant now = Instant.now();
        JwtClaimsSet claims = JwtClaimsSet.builder()
                .issuer(issuer)
                .subject(username)
                .issuedAt(now)
                .expiresAt(now.plusSeconds(ttl))
                .id(UUID.randomUUID().toString())
                .claim("scope", scope)
                .claim("roles", roles)
                .build();
        JwsHeader header = JwsHeader.with(MacAlgorithm.HS256).build();
        return encoder.encode(JwtEncoderParameters.from(header, claims)).getTokenValue();
    }
}
```

| Claim | Lấy từ | Vì sao |
|---|---|---|
| `issuer` | Cấu hình | Resource server kiểm tra token do đúng nơi phát hành |
| `subject` | Username | Thành `Authentication.getName()` ở resource server |
| `expiresAt` | Bây giờ cộng `ttl` | Token ngắn hạn, 5 phút |
| `id` | UUID ngẫu nhiên | Thành `jti`, dùng để thu hồi ở phần 03 |

---

## 2.3 scope và roles

User trong ví dụ:

```java
User.withUsername("alice").password("{noop}matkhau1").authorities("read").build();
User.withUsername("admin").password("{noop}matkhau1").authorities("read", "write", "ROLE_ADMIN").build();
```

`{noop}` chỉ để học, module 17 phần 02 đã giải thích vì sao phải băm mật khẩu.

| Authority của user | Thành claim |
|---|---|
| `read`, `write` | `"scope":"read write"`, một chuỗi cách nhau bởi dấu cách |
| `ROLE_ADMIN` | `"roles":["ADMIN"]` |

Vì sao `scope` là chuỗi cách nhau bởi dấu cách: đây là định dạng của OAuth2 trong RFC 6749, và `JwtGrantedAuthoritiesConverter` của Spring đọc đúng định dạng đó. Phần 02 cho thấy `scope` tự thành `SCOPE_read`, còn `roles` thì không.

---

## 2.4 Token được tạo ra

Kết quả thật, giải mã payload token của `admin`:

```text
{"sub":"admin","scope":"read write","roles":["ADMIN"],"iss":"http://localhost:8080",
 "exp":1797931161,"iat":1797930861,"jti":"25b86b20-9054-4191-acbb-259ff2104f0a"}
```

Và của `alice`:

```text
{"sub":"alice","scope":"read","roles":[],"iss":"http://localhost:8080",
 "exp":1797931145,"iat":1797930845,"jti":"11093b9a-fbb4-4196-b779-baf7186d5362"}
```

`roles` của `alice` là mảng rỗng chứ không vắng mặt. Nếu muốn token gọn hơn, chỉ thêm claim khi danh sách không rỗng.

Header chỉ có `{"alg":"HS256"}`, đúng như `JwsHeader.with(MacAlgorithm.HS256)`.

---

## 2.5 Lỗi khi tạo claim

Thử cấp token đã hết hạn để quan sát resource server, bằng cách đặt `app.jwt.ttl=-30`. Kết quả thật: `POST /auth/token` trả **500**, log:

```text
java.lang.IllegalArgumentException: expiresAt must be after issuedAt
```

`JwtClaimsSet` kiểm tra `exp` phải sau `iat` ngay khi `build()`. Để thử token hết hạn ở phần 02, ví dụ lùi cả `iat` về quá khứ:

```java
Instant now = Instant.now().minusSeconds(backdate);
```

Các lỗi khác hay gặp:

| Thông báo | Nguyên nhân |
|---|---|
| `KeyLengthException: The secret length must be at least 256 bits` | Khóa HS256 ngắn, ghi chú 1 |
| `Failed to select a key since there are multiple for the signing algorithm` | Nhiều khóa RSA, header không có `kid`, ghi chú 4 |
| `No qualifying bean of type JwtEncoder` | Chưa khai báo bean encoder. Theo tài liệu, Boot không tự tạo |

Theo tài liệu, Spring Boot tự tạo `JwtDecoder` khi có thuộc tính `spring.security.oauth2.resourceserver.jwt.*`, nhưng không bao giờ tự tạo `JwtEncoder`.

---

## 2.6 Câu hỏi ôn tập

1. `JwtClaimsSet`, `JwsHeader`, `JwtEncoder` làm gì?
2. Vì sao `scope` là một chuỗi cách nhau bởi dấu cách?
3. `jti` dùng để làm gì?
4. Đặt `ttl` âm thì chuyện gì xảy ra?
5. Spring Boot có tự tạo `JwtEncoder` không?
