# 2. Quyền trong test

## Mục lục

1. [Đặt authority trực tiếp](#21-đặt-authority-trực-tiếp)
2. [Claim roles bị bỏ qua trong test](#22-claim-roles-bị-bỏ-qua-trong-test)
3. [Dùng lại converter thật](#23-dùng-lại-converter-thật)
4. [Chọn cách nào](#24-chọn-cách-nào)
5. [Câu hỏi ôn tập](#25-câu-hỏi-ôn-tập)

---

## 2.1 Đặt authority trực tiếp

```java
@Test
void writeNeedsScope() throws Exception {
    mvc.perform(post("/api/write").with(jwt())).andExpect(status().isForbidden());
    mvc.perform(post("/api/write").with(jwt().authorities(new SimpleGrantedAuthority("SCOPE_write"))))
            .andExpect(status().isOk());
}
```

Kết quả thật: đạt. Token mặc định chỉ có `SCOPE_read` nên 403, thêm `SCOPE_write` thì 200.

Theo tài liệu, `authorities(...)` **thay thế** authority mặc định, không cộng thêm. Sau dòng trên, token không còn `SCOPE_read`.

---

## 2.2 Claim roles bị bỏ qua trong test

Cấu hình thật đã bật converter cho `roles` qua `app.jwt.roles-converter=true`. Test:

```java
@Test
void rolesClaimIgnoredByDefault() throws Exception {
    mvc.perform(get("/api/admin").with(jwt().jwt(j -> j.claim("roles", List.of("ADMIN")))))
            .andExpect(status().isForbidden());
}
```

Kết quả thật: đạt, tức là **403**, dù token có `"roles":["ADMIN"]` và chain thật có converter.

`jwt()` không dùng `JwtAuthenticationConverter` của chain. Nó tự chuyển claim bằng `JwtGrantedAuthoritiesConverter` mặc định, chỉ đọc `scope`. Đây là bẫy: bạn tưởng đang test converter, thật ra không.

---

## 2.3 Dùng lại converter thật

Phần 02 đã tách converter thành hàm riêng. Truyền nó vào `jwt()`:

```java
@Test
void rolesClaimWithConverter() throws Exception {
    mvc.perform(get("/api/admin").with(jwt()
                    .jwt(j -> j.claim("roles", List.of("ADMIN")))
                    .authorities(SecurityConfig.scopeAndRolesAuthorities())))
            .andExpect(status().isOk());
}
```

Kết quả thật: đạt, 200. `authorities(Converter<Jwt, Collection<GrantedAuthority>>)` chạy converter trên token của test.

Nếu converter nằm sâu trong lambda của `SecurityConfig` thì không dùng lại được, và test phải lặp lại logic. Tách hàm ra là thay đổi nhỏ giúp test đúng code thật.

---

## 2.4 Chọn cách nào

| Muốn test | Dùng |
|---|---|
| Quy tắc URL theo scope | `jwt().authorities(new SimpleGrantedAuthority("SCOPE_write"))` |
| `@PreAuthorize` theo role | `jwt().authorities(new SimpleGrantedAuthority("ROLE_ADMIN"))` |
| Converter có đọc đúng claim không | `jwt().jwt(...claim...).authorities(converterThật)` |
| Controller đọc claim | `jwt().jwt(j -> j.claim(...))` |
| Chủ sở hữu theo `sub` | `jwt().jwt(j -> j.subject("alice"))` |

---

## 2.5 Câu hỏi ôn tập

1. `authorities(...)` thay thế hay cộng thêm authority mặc định?
2. Vì sao token test có `roles` vẫn bị 403 dù chain có converter?
3. Làm sao để test chạy converter thật?
4. Vì sao nên tách converter thành hàm `static` riêng?
5. Test `@PreAuthorize("hasRole('ADMIN')")` nhanh nhất bằng cách nào?
