# 2. Giả lập user

## Mục lục

1. [WithMockUser](#21-withmockuser)
2. [User mặc định của test](#22-user-mặc-định-của-test)
3. [Gắn user vào từng request](#23-gắn-user-vào-từng-request)
4. [httpBasic với user thật](#24-httpbasic-với-user-thật)
5. [csrf](#25-csrf)
6. [Chọn công cụ nào](#26-chọn-công-cụ-nào)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 WithMockUser

```java
@Test
void anonymousGets401() throws Exception {
    mvc.perform(get("/z/admin/stats")).andExpect(status().isUnauthorized());
}

@Test
@WithMockUser
void userGets403() throws Exception {
    mvc.perform(get("/z/admin/stats")).andExpect(status().isForbidden());
}

@Test
@WithMockUser(roles = "ADMIN")
void adminGets200() throws Exception {
    mvc.perform(get("/z/admin/stats")).andExpect(status().isOk()).andExpect(content().string("thống kê"));
}
```

Kết quả thật: cả ba đạt.

`@WithMockUser` đặt thẳng một `Authentication` vào `SecurityContextHolder` trước khi test chạy. Không có mật khẩu, không gọi `UserDetailsService`. User đó không cần tồn tại.

| Thuộc tính | Ví dụ | Kết quả |
|---|---|---|
| `username` | `"mgr"` | `getName()` trả `mgr` |
| `roles` | `"ADMIN"` | Authority `ROLE_ADMIN` |
| `authorities` | `{"ROLE_MANAGER", "report:read"}` | Đúng các authority đã ghi |

Như phần 04, `roles` thêm tiền tố, `authorities` thì không.

---

## 2.2 User mặc định của test

Kết quả thật, `@WithMockUser` không thuộc tính, gọi `/me`:

```text
name = user
authorities = [ROLE_USER]
```

User mặc định tên `user`, role `USER`. Đặt trên lớp test thì áp dụng cho mọi method, method có annotation riêng thì ghi đè.

---

## 2.3 Gắn user vào từng request

Khi một test cần nhiều user khác nhau:

```java
@Test
void ownershipWithUserPostProcessor() throws Exception {
    mvc.perform(get("/z/orders/2").with(user("alice"))).andExpect(status().isForbidden());
    mvc.perform(get("/z/orders/2").with(user("bob"))).andExpect(status().isOk());
}
```

Kết quả thật: đạt. Đơn 2 thuộc `bob`, `@PostAuthorize` ở phần 04 chặn `alice`.

`user("alice").roles("ADMIN")` cho thêm role. Theo tài liệu, có thể truyền thẳng một `UserDetails` hay `Authentication` đã dựng sẵn.

---

## 2.4 httpBasic với user thật

```java
@Test
void realUserViaHttpBasic() throws Exception {
    mvc.perform(get("/z/orders/1").with(httpBasic("alice", "p")))
       .andExpect(status().isOk())
       .andExpect(jsonPath("$.owner").value("alice"));
    mvc.perform(get("/z/orders/1").with(httpBasic("alice", "sai")))
       .andExpect(status().isUnauthorized());
}
```

Kết quả thật: đạt. `httpBasic` gửi header `Authorization` thật, request đi qua `BasicAuthenticationFilter`, `UserDetailsService` và `PasswordEncoder` thật. Dùng khi muốn test chính việc đăng nhập.

---

## 2.5 csrf

Kết quả thật ở ghi chú 1:

| Request | Kết quả |
|---|---|
| `post("/echo")` với user | 403 |
| `post("/echo").with(csrf())` với user | 200 |

`csrf()` gắn một token hợp lệ. Với cấu hình bật CSRF, **mọi** test `POST`, `PUT`, `DELETE` cần nó. Quên `csrf()` là lý do phổ biến nhất khiến test ghi dữ liệu nhận 403.

Muốn chắc CSRF đang bảo vệ, viết thêm một test **không** có `csrf()` và chờ 403. Theo tài liệu, `csrf().useInvalidToken()` gửi một token sai.

---

## 2.6 Chọn công cụ nào

| Muốn test | Dùng |
|---|---|
| Quy tắc phân quyền theo role hay authority | `@WithMockUser(roles = ...)` |
| Quy tắc theo tên user, chủ sở hữu | `with(user("alice"))` hoặc `@WithMockUser(username = ...)` |
| Đăng nhập thật, mật khẩu, tài khoản bị khóa | `with(httpBasic(...))` |
| Request ghi dữ liệu khi CSRF bật | Thêm `with(csrf())` |
| Người chưa đăng nhập | Không gắn gì |
| User có thông tin riêng như id, email | Theo tài liệu, `@WithUserDetails` hoặc annotation tự viết với `@WithSecurityContext` |

Kết quả thật, test dùng `@WithMockUser(username = "mgr", authorities = {"ROLE_MANAGER", "report:read"})`: `GET /z/report` trả 200, `DELETE /z/products/1` trả 200.

---

## 2.7 Câu hỏi ôn tập

1. `@WithMockUser` có gọi `UserDetailsService` không?
2. User mặc định của `@WithMockUser` tên gì, có authority nào?
3. Khi nào dùng `with(user(...))` thay vì annotation?
4. `httpBasic(...)` khác `@WithMockUser` thế nào?
5. Vì sao test `POST` nhận 403? Sửa thế nào?
6. Làm sao chắc CSRF đang bảo vệ endpoint?
