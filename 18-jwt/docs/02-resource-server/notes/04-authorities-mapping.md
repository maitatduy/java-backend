# 4. Ánh xạ quyền

## Mục lục

1. [scope thành SCOPE_](#41-scope-thành-scope_)
2. [hasAuthority với scope](#42-hasauthority-với-scope)
3. [Claim roles bị bỏ qua](#43-claim-roles-bị-bỏ-qua)
4. [Converter tự viết](#44-converter-tự-viết)
5. [Đổi claim làm tên](#45-đổi-claim-làm-tên)
6. [Câu hỏi ôn tập](#46-câu-hỏi-ôn-tập)

---

## 4.1 scope thành SCOPE_

`JwtAuthenticationConverter` mặc định dùng `JwtGrantedAuthoritiesConverter`:

- Đọc claim `scope`, nếu không có thì đọc `scp`.
- Tách theo dấu cách, hoặc đọc mảng.
- Thêm tiền tố `SCOPE_`.

Kết quả thật:

| User | Claim `scope` | Authorities |
|---|---|---|
| `alice` | `"read"` | `[SCOPE_read]` |
| `admin` | `"read write"` | `[SCOPE_read, SCOPE_write]` |

Authority gốc `read` trên `UserDetails` trở thành `SCOPE_read` ở resource server. Tên khác nhau vì chúng đến từ hai nguồn: một từ user trong cơ sở dữ liệu, một từ token.

---

## 4.2 hasAuthority với scope

```java
.requestMatchers("/api/write").hasAuthority("SCOPE_write")
.requestMatchers("/api/read").hasAuthority("SCOPE_read")
```

Kết quả thật:

| Request | Token | Mã |
|---|---|---|
| `GET /api/read` | `alice` | 200 |
| `POST /api/write` | `alice` | 403 `insufficient_scope` |
| `POST /api/write` | `admin` | 200 |

Lỗi hay gặp, giống module 17 phần 04: viết `hasAuthority("write")` hay `hasRole("write")` thì **mọi** token đều 403, vì authority thật là `SCOPE_write`.

---

## 4.3 Claim roles bị bỏ qua

Token của `admin` có `"roles":["ADMIN"]`. Endpoint:

```java
@GetMapping("/admin")
@PreAuthorize("hasRole('ADMIN')")
String admin() { return "chỉ ADMIN"; }
```

Kết quả thật với converter mặc định:

```text
authorities: [SCOPE_read, SCOPE_write]
GET /api/admin -> 403, error="insufficient_scope"
```

Converter mặc định **chỉ** đọc `scope`. Mọi claim khác, kể cả `roles`, bị bỏ qua. Không có lỗi khởi động, không có cảnh báo.

---

## 4.4 Converter tự viết

```java
public static Converter<Jwt, Collection<GrantedAuthority>> scopeAndRolesAuthorities() {
    JwtGrantedAuthoritiesConverter scopes = new JwtGrantedAuthoritiesConverter();
    return jwt -> {
        Collection<GrantedAuthority> out = new ArrayList<>(scopes.convert(jwt));
        List<String> roles = jwt.getClaimAsStringList("roles");
        if (roles != null) roles.forEach(r -> out.add(new SimpleGrantedAuthority("ROLE_" + r)));
        return out;
    };
}

static Converter<Jwt, AbstractAuthenticationToken> scopeAndRoles() {
    JwtAuthenticationConverter c = new JwtAuthenticationConverter();
    c.setJwtGrantedAuthoritiesConverter(scopeAndRolesAuthorities());
    return c;
}
```

```java
.oauth2ResourceServer(o -> o.jwt(j -> j.jwtAuthenticationConverter(scopeAndRoles())))
```

Kết quả thật:

```text
authorities: [SCOPE_read, SCOPE_write, ROLE_ADMIN]
GET /api/admin -> 200
```

| Cách | Kết quả |
|---|---|
| Giữ `scopes` và thêm `roles` | Cả `SCOPE_` và `ROLE_`, nên dùng |
| Chỉ đọc `roles` | Mất toàn bộ `SCOPE_`, các quy tắc `hasAuthority("SCOPE_...")` thành 403 |
| `scopes.setAuthorityPrefix("")` | `scope` thành `read`, `write`, theo tài liệu. Dễ trùng tên với role |

Tách hàm `scopeAndRolesAuthorities` ra riêng để test ở phần 05 dùng lại được.

---

## 4.5 Đổi claim làm tên

Mặc định `Authentication.getName()` là claim `sub`. Theo tài liệu, đổi sang claim khác:

```java
JwtAuthenticationConverter c = new JwtAuthenticationConverter();
c.setPrincipalClaimName("preferred_username");
```

Hữu ích với máy chủ xác thực đặt `sub` là một UUID, còn tên đăng nhập nằm ở claim khác. Module 19 gặp trường hợp này với Keycloak.

Nguyên tắc với `sub`:

- Nên là định danh **không đổi**: id người dùng tốt hơn email.
- Dữ liệu sở hữu trong cơ sở dữ liệu liên kết theo `sub`, như kiểm tra chủ sở hữu ở module 17 phần 04.

---

## 4.6 Câu hỏi ôn tập

1. Claim `scope` `"read write"` thành những authority nào?
2. Vì sao `hasAuthority("write")` luôn trả 403 với resource server?
3. Claim `roles` có tự thành `ROLE_` không?
4. Viết converter giữ `SCOPE_` và thêm `ROLE_` từ claim `roles`.
5. Vì sao `sub` nên là id chứ không phải email?
