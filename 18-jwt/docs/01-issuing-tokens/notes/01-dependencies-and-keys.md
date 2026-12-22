# 1. Thư viện và khóa

## Mục lục

1. [Một starter là đủ](#11-một-starter-là-đủ)
2. [Vì sao không dùng jjwt](#12-vì-sao-không-dùng-jjwt)
3. [Khóa HS256 từ cấu hình](#13-khóa-hs256-từ-cấu-hình)
4. [Khóa quá ngắn](#14-khóa-quá-ngắn)
5. [Giữ khóa ở đâu](#15-giữ-khóa-ở-đâu)
6. [Câu hỏi ôn tập](#16-câu-hỏi-ôn-tập)

---

## 1.1 Một starter là đủ

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-oauth2-resource-server</artifactId>
</dependency>
```

Starter này kéo theo:

| Thư viện | Vai trò |
|---|---|
| `spring-boot-starter-security` | Toàn bộ Spring Security của module 17 |
| `spring-security-oauth2-resource-server` | `oauth2ResourceServer`, filter đọc Bearer token |
| `spring-security-oauth2-jose` | `JwtEncoder`, `JwtDecoder`, `Jwt`, `JwtClaimsSet` |
| `nimbus-jose-jwt` | Thư viện ký và kiểm tra thật sự, bản 9.37 với Boot 3.5 |

Một ứng dụng vừa **cấp** vừa **kiểm tra** token chỉ cần starter này. Tên resource server có thể gây nhầm, nhưng `JwtEncoder` nằm trong cùng thư viện jose.

Lưu ý từ module 17: khi có starter này, Spring Boot **không** tạo user mặc định với mật khẩu sinh ngẫu nhiên nữa. Bạn phải tự khai báo `UserDetailsService`.

---

## 1.2 Vì sao không dùng jjwt

Nhiều bài hướng dẫn dùng thư viện jjwt và tự viết filter đọc header. Cách đó chạy được, nhưng:

- Bạn tự viết lại thứ Spring đã có: filter, xử lý lỗi, header `WWW-Authenticate`.
- Dễ quên kiểm tra: thuật toán, hạn, issuer. Phần 04 cho thấy các tấn công nhắm vào chỗ quên.
- Không dùng được công cụ test `jwt()` ở phần 05.

Module này chỉ dùng API của Spring Security. Nimbus làm phần mật mã bên dưới.

---

## 1.3 Khóa HS256 từ cấu hình

```properties
app.jwt.secret=day-la-mot-bi-mat-dai-it-nhat-32-byte-cho-hs256
app.jwt.issuer=http://localhost:8080
app.jwt.ttl=300
```

```java
@Configuration
public class HsKeysConfig {
    private final SecretKey key;

    HsKeysConfig(@Value("${app.jwt.secret}") String secret) {
        this.key = new SecretKeySpec(secret.getBytes(StandardCharsets.UTF_8), "HmacSHA256");
    }

    @Bean
    JwtEncoder jwtEncoder() {
        return new NimbusJwtEncoder(new ImmutableSecret<>(key));
    }

    @Bean
    NimbusJwtDecoder jwtDecoder() {
        return NimbusJwtDecoder.withSecretKey(key).macAlgorithm(MacAlgorithm.HS256).build();
    }
}
```

| Dòng | Ý nghĩa |
|---|---|
| `SecretKeySpec(..., "HmacSHA256")` | Bọc chuỗi byte thành khóa HMAC |
| `ImmutableSecret` | Nguồn khóa của Nimbus chứa đúng một khóa bí mật |
| `withSecretKey(key)` | Decoder dùng cùng khóa, phần 02 |
| `macAlgorithm(HS256)` | Chỉ chấp nhận HS256, không thuật toán khác |

Encoder và decoder dùng **cùng một** khóa: đây là đặc điểm của HMAC.

---

## 1.4 Khóa quá ngắn

Chạy với `app.jwt.secret=bi-mat-ngan`, 11 byte. Kết quả thật:

- Ứng dụng **khởi động bình thường**, không có cảnh báo.
- Lần đầu gọi `POST /auth/token` trả **500**.
- Log:

```text
com.nimbusds.jose.KeyLengthException: The secret length must be at least 256 bits
```

Lỗi chỉ lộ ra khi có request đầu tiên. Nếu không có test cấp token, bạn sẽ phát hiện khi đã triển khai. Thêm một kiểm tra lúc khởi động:

```java
if (secret.getBytes(StandardCharsets.UTF_8).length < 32) {
    throw new IllegalStateException("app.jwt.secret phải dài ít nhất 32 byte");
}
```

Dài ít nhất 32 byte chưa đủ: khóa phải **ngẫu nhiên**. Chuỗi ví dụ ở trên dễ đoán, chỉ dùng khi học. Tạo khóa thật:

```bash
openssl rand -base64 48
```

---

## 1.5 Giữ khóa ở đâu

| Cách | Đánh giá |
|---|---|
| Viết thẳng trong `application.properties` rồi commit | Không bao giờ. Ai đọc được repo đều cấp được token |
| Biến môi trường `APP_JWT_SECRET` | Tối thiểu chấp nhận được |
| Kho bí mật như Vault, AWS Secrets Manager | Tốt nhất cho môi trường thật |

Spring Boot tự ánh xạ biến môi trường `APP_JWT_SECRET` vào `app.jwt.secret` theo quy tắc relaxed binding. Trong repo chỉ để giá trị ví dụ hoặc để trống.

---

## 1.6 Câu hỏi ôn tập

1. Starter nào cung cấp `JwtEncoder`? Nimbus đóng vai trò gì?
2. Vì sao encoder và decoder HS256 dùng cùng một khóa?
3. Khóa HS256 ngắn gây lỗi gì, lúc nào?
4. Vì sao khóa dài 32 byte nhưng dễ đoán vẫn nguy hiểm?
5. Nên giữ khóa ở đâu khi triển khai?
