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
src/test/java/com/backend/jwt/
├── ApiWebMvcTest.java             jwt(), scope, roles, ma trận
├── RealTokenIntegrationTest.java  token thật, hỏng, thu hồi
├── RefreshFlowTest.java           refresh, xoay vòng, dùng lại
└── TokenServiceTest.java          claim của token được cấp
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `ApiWebMvcTest.java` | Ghi chú 1, 2, 4 | `@Import` cấu hình thật, `jwt()` mặc định, `authorities`, converter thật, ma trận |
| `RealTokenIntegrationTest.java` | Ghi chú 3 | Token ký bằng `TokenService`, token sửa, decoder trực tiếp, thu hồi |
| `RefreshFlowTest.java` | Ghi chú 3 | Gọi `/auth/token`, `/auth/refresh` hai lần, kiểm tra `invalid_grant` |
| `TokenServiceTest.java` | Ghi chú 3 | Giải mã token được cấp, kiểm tra `iss`, `sub`, `scope`, `exp - iat` |

---

## 5.3 Lỗi thường gặp khi chạy

| Thông báo hoặc hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `NoSuchBeanDefinitionException` cho `JwtDecoder` | Lát cắt không có bean khóa | `@Import` lớp cấu hình khóa, ghi chú 1 |
| Test `roles` mong 200 nhận 403 | `jwt()` không dùng converter của chain | Ghi chú 2 mục 2.3 |
| Test token hết hạn mong 401 nhận 200 | `jwt()` bỏ qua validator | Dùng token thật, ghi chú 3 |
| `Status expected:<200> but was:<403>` với `authorities("write")` | Thiếu tiền tố `SCOPE_` | Phần 02 ghi chú 4 |
| `NullPointerException` ở `jwt.getClaims()` | Test dùng `@WithMockUser`, principal không phải `Jwt` | Dùng `jwt()` |
| Cannot resolve `jwt` | Thiếu `spring-security-test` hoặc import tĩnh | Ghi chú 1 mục 1.1 |

Kết quả thật của dòng `NullPointerException`, test gọi `/api/me` với `@WithMockUser(username = "alice")`:

```text
ServletException ... NullPointerException: Cannot invoke "org.springframework.security.oauth2.jwt.Jwt.getClaims()"
because "jwt" is null
```

---

## 5.4 Cách chạy

```powershell
.\mvnw.cmd test
.\mvnw.cmd test "-Dtest=ApiWebMvcTest"
```

Kết quả thật của bộ test mẫu:

```text
Tests run: 14, Failures: 0  -- ApiWebMvcTest
Tests run: 4, Failures: 0   -- RealTokenIntegrationTest
Tests run: 18, Failures: 0
```

---

## 5.5 Bài tập

1. **Token mặc định:** in body của `/api/me` với `jwt()`. Ghi lại `sub`, `scope`, authority.
2. **Scope:** test `POST /api/write` với `SCOPE_read` và `SCOPE_write`.
3. **Roles:** viết test `roles` không có converter, rồi có converter thật. Giải thích sự khác nhau.
4. **Chủ sở hữu:** thêm endpoint trả đơn hàng theo `sub`. Test `alice` đọc đơn của mình 200, của `bob` 403 hoặc 404.
5. **Token thật:** viết `RealTokenIntegrationTest` với token đúng, token sửa, token bị thu hồi.
6. **Hết hạn:** tạo token thật đã hết hạn hơn 60 giây bằng `JwtEncoder`. Test nhận 401 và đọc `WWW-Authenticate`.
7. **Refresh:** viết `RefreshFlowTest` cho kịch bản dùng lại ở phần 03 ghi chú 3.
8. **Ma trận:** mở rộng ma trận cho mọi endpoint của bạn.
9. **Đột biến:** lần lượt bỏ `SCOPE_` khỏi một quy tắc, bỏ converter, bỏ validator thu hồi, bỏ validator issuer. Ghi lại test nào bắt được. Thêm test cho lỗi chưa bị bắt.
10. **Tìm lỗi:** bộ test dưới đây có đúng năm lỗi. Tìm và sửa cả năm.

```java
@WebMvcTest(ApiController.class)
class Ex10JwtTest {
    @Autowired MockMvc mvc;
    @MockitoBean Denylist denylist;

    @Test
    void writeWithScope() throws Exception {
        mvc.perform(post("/api/write").with(jwt().authorities(new SimpleGrantedAuthority("write"))))
                .andExpect(status().isOk());
    }

    @Test
    void adminFromRolesClaim() throws Exception {
        mvc.perform(get("/api/admin").with(jwt().jwt(j -> j.claim("roles", List.of("ADMIN")))))
                .andExpect(status().isOk());
    }

    @Test
    void expiredTokenRejected() throws Exception {
        mvc.perform(get("/api/me").with(jwt().jwt(j -> j
                        .issuedAt(Instant.parse("2001-01-01T00:00:00Z"))
                        .expiresAt(Instant.parse("2001-01-01T00:05:00Z")))))
                .andExpect(status().isUnauthorized());
    }

    @Test
    @WithMockUser(username = "alice")
    void meShowsName() throws Exception {
        mvc.perform(get("/api/me")).andExpect(jsonPath("$.name").value("alice"));
    }
}
```

Gợi ý: cấu hình nào được nạp, tên authority, converter, điều `jwt()` bỏ qua, kiểu principal mà controller chờ.

---

## 5.6 Tự kiểm tra

Sau khi hoàn thành, bạn nên tự trả lời được mà không cần xem tài liệu:

- Cách dùng `jwt()` và token mặc định của nó.
- Cách đặt authority, claim, và chạy converter thật trong test.
- Những gì `jwt()` bỏ qua và cách test chúng bằng token thật.
- Cách chia việc giữa test lát cắt và test tích hợp cho API dùng JWT.
