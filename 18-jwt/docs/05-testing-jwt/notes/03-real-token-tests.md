# 3. Test với token thật

## Mục lục

1. [Vì sao cần token thật](#31-vì-sao-cần-token-thật)
2. [Ký token trong test](#32-ký-token-trong-test)
3. [Token hỏng](#33-token-hỏng)
4. [Test decoder trực tiếp](#34-test-decoder-trực-tiếp)
5. [Token bị thu hồi](#35-token-bị-thu-hồi)
6. [Câu hỏi ôn tập](#36-câu-hỏi-ôn-tập)

---

## 3.1 Vì sao cần token thật

`jwt()` bỏ qua decoder, validator và converter của chain, ghi chú 2 và 4. Muốn chắc ba thứ đó đúng, phải có test đi qua đúng đường như request thật: header `Authorization`, `BearerTokenAuthenticationFilter`, `JwtDecoder`.

---

## 3.2 Ký token trong test

```java
@SpringBootTest
@AutoConfigureMockMvc
@TestPropertySource(properties = "app.jwt.denylist=true")
class RealTokenIntegrationTest {
    @Autowired MockMvc mvc;
    @Autowired TokenService tokens;
    @Autowired JwtDecoder decoder;
    @Autowired Denylist denylist;

    @Test
    void realTokenWorks() throws Exception {
        String t = tokens.accessToken("alice");
        mvc.perform(get("/api/me").header("Authorization", "Bearer " + t))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.name").value("alice"));
    }
}
```

Dùng chính `TokenService` của ứng dụng để ký: test kiểm tra cả việc cấp lẫn việc kiểm tra token khớp nhau, ví dụ issuer của hai bên giống nhau.

Kết quả thật: đạt.

---

## 3.3 Token hỏng

```java
@Test
void tamperedTokenRejected() throws Exception {
    String t = tokens.accessToken("alice");
    String bad = t.substring(0, t.length() - 2) + (t.endsWith("AA") ? "BB" : "AA");
    mvc.perform(get("/api/me").header("Authorization", "Bearer " + bad))
            .andExpect(status().isUnauthorized());
}
```

Kết quả thật: đạt. Đổi hai ký tự cuối của chữ ký là đủ để decoder từ chối.

---

## 3.4 Test decoder trực tiếp

Không cần MockMvc để kiểm tra decoder và claim:

```java
@Test
void decoderUnitCheck() {
    String t = tokens.accessToken("admin");
    assertThat(decoder.decode(t).getClaimAsStringList("roles")).containsExactly("ADMIN");
    assertThatThrownBy(() -> decoder.decode(t + "x")).isInstanceOf(BadJwtException.class);
}
```

Kết quả thật: đạt. Token sửa nhận `BadJwtException`, lớp con của `JwtException`. Lỗi từ validator như hết hạn là `JwtValidationException`, cũng là lớp con của `BadJwtException` theo tài liệu.

---

## 3.5 Token bị thu hồi

```java
@Test
void revokedRealTokenRejected() throws Exception {
    String t = tokens.accessToken("alice");
    Jwt jwt = decoder.decode(t);
    denylist.revoke(jwt.getId(), jwt.getExpiresAt());
    mvc.perform(get("/api/me").header("Authorization", "Bearer " + t))
            .andExpect(status().isUnauthorized())
            .andExpect(header().string("WWW-Authenticate", containsString("Token has been revoked")));
}
```

Kết quả thật: đạt. So với ghi chú 4: cùng `jti` bị thu hồi, `jwt()` vẫn trả 200.

Test token hết hạn cần token có `exp` trong quá khứ hơn 60 giây. `TokenService` không ký được token như vậy vì `expiresAt must be after issuedAt`, phần 01 ghi chú 2. Cách làm: thêm tham số lùi thời điểm phát hành cho môi trường test, hoặc tự ký bằng `JwtEncoder` với `issuedAt` và `expiresAt` đều trong quá khứ.

---

## 3.6 Câu hỏi ôn tập

1. Test với token thật kiểm tra được gì mà `jwt()` không?
2. Vì sao nên ký token bằng chính `TokenService` của ứng dụng?
3. Token sửa chữ ký gây ngoại lệ gì khi gọi decoder trực tiếp?
4. Viết test cho token bị thu hồi.
5. Tạo token hết hạn cho test bằng cách nào?
