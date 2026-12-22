# 1. Post processor jwt

## Mục lục

1. [Thư viện và import](#11-thư-viện-và-import)
2. [Lát cắt MVC với cấu hình thật](#12-lát-cắt-mvc-với-cấu-hình-thật)
3. [Không có token](#13-không-có-token)
4. [Token mặc định của test](#14-token-mặc-định-của-test)
5. [Đặt claim](#15-đặt-claim)
6. [Câu hỏi ôn tập](#16-câu-hỏi-ôn-tập)

---

## 1.1 Thư viện và import

`jwt()` nằm trong `spring-security-test`, cùng chỗ với `user()`, `csrf()` của module 17 phần 06:

```xml
<dependency>
    <groupId>org.springframework.security</groupId>
    <artifactId>spring-security-test</artifactId>
    <scope>test</scope>
</dependency>
```

```java
import static org.springframework.security.test.web.servlet.request.SecurityMockMvcRequestPostProcessors.jwt;
```

---

## 1.2 Lát cắt MVC với cấu hình thật

```java
@WebMvcTest(ApiController.class)
@Import({SecurityConfig.class, HsKeysConfig.class, Denylist.class})
@TestPropertySource(properties = {"app.jwt.roles-converter=true", "app.jwt.denylist=true"})
class ApiWebMvcTest {
    @Autowired MockMvc mvc;
    @Autowired Denylist denylist;
}
```

| Import | Vì sao |
|---|---|
| `SecurityConfig` | Hai chain, quy tắc `hasAuthority("SCOPE_...")`, `@EnableMethodSecurity` |
| `HsKeysConfig` | `SecurityConfig` cần bean `JwtDecoder` |
| `Denylist` | Controller và validator thu hồi cần nó |

Giống module 17: quên `@Import` thì lát cắt dùng cấu hình mặc định, test đạt mà không chứng minh gì.

---

## 1.3 Không có token

```java
@Test
void noToken401() throws Exception {
    mvc.perform(get("/api/me"))
            .andExpect(status().isUnauthorized())
            .andExpect(header().string("WWW-Authenticate", "Bearer"));
}
```

Kết quả thật: đạt. Header giống hệt khi chạy máy chủ thật ở phần 00.

---

## 1.4 Token mặc định của test

```java
@Test
void defaultJwt() throws Exception {
    mvc.perform(get("/api/me").with(jwt())).andDo(print()).andExpect(status().isOk());
}
```

Kết quả thật, body in ra:

```text
{"claims":"[sub, scope]","authorities":"[SCOPE_read]","type":"JwtAuthenticationToken","name":"user"}
```

| Mặc định | Giá trị |
|---|---|
| `sub` | `user` |
| `scope` | `read` |
| Authorities | `[SCOPE_read]` |
| Kiểu `Authentication` | `JwtAuthenticationToken`, giống khi chạy thật |

Tương tự `@WithMockUser` mặc định là `user` với `ROLE_USER`, `jwt()` mặc định là `user` với `SCOPE_read`.

---

## 1.5 Đặt claim

```java
@Test
void subjectAndClaims() throws Exception {
    mvc.perform(get("/api/me").with(jwt().jwt(j -> j.subject("alice").claim("scope", "read"))))
            .andExpect(jsonPath("$.name").value("alice"))
            .andExpect(jsonPath("$.authorities").value(containsString("SCOPE_read")));
}
```

`jwt().jwt(builder -> ...)` nhận `Jwt.Builder`: đặt `subject`, `claim`, `issuedAt`, `expiresAt`, `jti`. Kết quả thật: đạt, tên là `alice`.

Không cần khóa, không cần ký: `jwt()` tạo thẳng đối tượng `Jwt` đã giải mã và đặt `JwtAuthenticationToken` vào `SecurityContext`. Ghi chú 4 phân tích hệ quả của điều này.

---

## 1.6 Câu hỏi ôn tập

1. `jwt()` nằm trong thư viện nào?
2. Cần `@Import` những gì để test đúng cấu hình resource server?
3. Token mặc định của `jwt()` có `sub`, `scope`, authority gì?
4. Đặt `sub` là `alice` trong test thế nào?
5. `jwt()` có ký token không?
