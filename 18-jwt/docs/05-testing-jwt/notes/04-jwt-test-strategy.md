# 4. Chiến lược test JWT

## Mục lục

1. [jwt bỏ qua những gì](#41-jwt-bỏ-qua-những-gì)
2. [Kết quả thật](#42-kết-quả-thật)
3. [Chia việc giữa hai loại test](#43-chia-việc-giữa-hai-loại-test)
4. [Ma trận cho resource server](#44-ma-trận-cho-resource-server)
5. [Bộ test của module](#45-bộ-test-của-module)
6. [Câu hỏi ôn tập](#46-câu-hỏi-ôn-tập)

---

## 4.1 jwt bỏ qua những gì

```text
request thật:   header -> BearerTokenAuthenticationFilter -> JwtDecoder -> validator -> converter -> SecurityContext
jwt() trong test:                                                                                 SecurityContext
```

| Thành phần | Request thật | `jwt()` |
|---|---|---|
| Đọc header `Authorization` | Có | Không |
| Kiểm tra chữ ký | Có | Không |
| Validator thời gian, issuer, thu hồi | Có | Không |
| Converter của chain | Có | Không, dùng converter mặc định hoặc cái bạn truyền vào |
| Quy tắc URL, `@PreAuthorize` | Có | Có |

`jwt()` chỉ kiểm tra phần **phân quyền** sau khi đã có `Authentication`.

---

## 4.2 Kết quả thật

Cấu hình test bật cả converter và danh sách thu hồi:

| Test | Kết quả |
|---|---|
| `jwt()` với `issuedAt` và `expiresAt` năm 2001 | **200** |
| `jwt()` với `jti` đã đưa vào danh sách thu hồi | **200** |
| `jwt()` với claim `roles` `["ADMIN"]` gọi `/api/admin` | **403** |
| Token thật có `jti` đã thu hồi | 401 `Token has been revoked` |

```java
@Test
void expiredJwtStillPassesInTest() throws Exception {
    mvc.perform(get("/api/me").with(jwt().jwt(j -> j
                    .issuedAt(Instant.parse("2001-01-01T00:00:00Z"))
                    .expiresAt(Instant.parse("2001-01-01T00:05:00Z")))))
            .andExpect(status().isOk());
}
```

Ba dòng đầu không phải lỗi của Spring, mà là thiết kế: `jwt()` giả lập token **đã được kiểm tra xong**. Nhưng nếu bạn viết test "token hết hạn phải 401" bằng `jwt()`, test sẽ đỏ và bạn có thể nghĩ sai rằng cấu hình hỏng.

---

## 4.3 Chia việc giữa hai loại test

| Kiểm tra | `@WebMvcTest` với `jwt()` | `@SpringBootTest` với token thật |
|---|---|---|
| Scope nào vào được endpoint nào | Nhiều trường hợp, chạy nhanh | Một vài |
| `@PreAuthorize`, chủ sở hữu theo `sub` | Có | Một vài |
| Không có token trả 401 | Có | Có |
| Chữ ký sai, `alg none` | Không làm được | Có |
| Hết hạn, issuer sai, bị thu hồi | Không làm được | Có |
| Converter đọc `roles` | Chỉ khi truyền converter thật | Có |
| Cấp và kiểm tra token khớp nhau | Không | Có |

Quy tắc: `jwt()` cho **ma trận phân quyền**, token thật cho **đường đi của token**.

---

## 4.4 Ma trận cho resource server

```java
@ParameterizedTest
@CsvSource({
        "GET,  /api/read,  ,            401",
        "GET,  /api/read,  SCOPE_read,  200",
        "POST, /api/write, SCOPE_read,  403",
        "POST, /api/write, SCOPE_write, 200",
        "GET,  /api/admin, SCOPE_read,  403",
        "GET,  /api/admin, ROLE_ADMIN,  200",
})
void matrix(String method, String path, String authority, int expected) throws Exception {
    MockHttpServletRequestBuilder req = request(HttpMethod.valueOf(method), path);
    if (authority != null) req = req.with(jwt().authorities(new SimpleGrantedAuthority(authority)));
    mvc.perform(req).andExpect(status().is(expected));
}
```

Kết quả thật: sáu trường hợp đều đạt. Ô trống trong `@CsvSource` thành `null`, nên dòng đầu là request không có token. Không cần `csrf()` vì chain resource server đã tắt CSRF.

---

## 4.5 Bộ test của module

Kết quả thật:

```text
Tests run: 14, Failures: 0  -- ApiWebMvcTest
Tests run: 4, Failures: 0   -- RealTokenIntegrationTest
Tests run: 18, Failures: 0
```

| Lớp | Test |
|---|---|
| `ApiWebMvcTest` | Không token, `jwt()` mặc định, scope, `roles` bị bỏ qua, converter thật, claim, hết hạn vẫn qua, thu hồi vẫn qua, ma trận sáu trường hợp |
| `RealTokenIntegrationTest` | Token thật, token sửa, decoder trực tiếp, token bị thu hồi |

---

## 4.6 Câu hỏi ôn tập

1. `jwt()` bỏ qua những bước nào của request thật?
2. Vì sao token hết hạn tạo bằng `jwt()` vẫn được 200?
3. Kiểm tra nào chỉ làm được với token thật?
4. Viết ma trận test cho ba endpoint và ba scope.
5. Vì sao test resource server không cần `csrf()`?
