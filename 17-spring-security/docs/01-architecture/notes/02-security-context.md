# 2. SecurityContext và Authentication

## Mục lục

1. [SecurityContextHolder](#21-securitycontextholder)
2. [Đối tượng Authentication](#22-đối-tượng-authentication)
3. [Khi đã đăng nhập](#23-khi-đã-đăng-nhập)
4. [Khi ẩn danh](#24-khi-ẩn-danh)
5. [Lấy user hiện tại trong controller](#25-lấy-user-hiện-tại-trong-controller)
6. [ThreadLocal và luồng khác](#26-threadlocal-và-luồng-khác)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 SecurityContextHolder

```text
SecurityContextHolder
 └── SecurityContext
      └── Authentication
           ├── principal     ai
           ├── credentials   bằng chứng
           └── authorities   quyền
```

`SecurityContextHolder` là chỗ lưu thông tin đăng nhập của **request hiện tại**. Mọi nơi trong code đều đọc được:

```java
Authentication a = SecurityContextHolder.getContext().getAuthentication();
```

Filter xác thực ghi vào đây, `AuthorizationFilter` và `@PreAuthorize` đọc từ đây.

---

## 2.2 Đối tượng Authentication

| Method | Trả về |
|---|---|
| `getName()` | Tên đăng nhập |
| `getPrincipal()` | Đối tượng user, thường là `UserDetails` |
| `getCredentials()` | Mật khẩu hoặc token |
| `getAuthorities()` | Danh sách quyền |
| `isAuthenticated()` | Đã xác thực chưa |

Có nhiều lớp cài đặt: `UsernamePasswordAuthenticationToken` cho mật khẩu, `AnonymousAuthenticationToken` cho người lạ, `JwtAuthenticationToken` ở module 18.

---

## 2.3 Khi đã đăng nhập

Endpoint thử in ra mọi thông tin. Kết quả thật khi gọi bằng HTTP Basic:

```json
{"type":"UsernamePasswordAuthenticationToken","name":"admin","authenticated":true,
 "authorities":"[ROLE_ADMIN]","credentials":"null","principalType":"User"}
```

- `principal` là đối tượng `User` của Spring Security, cài đặt `UserDetails`.
- `credentials` là `null`: sau khi xác thực thành công, Spring **xóa mật khẩu** khỏi bộ nhớ để nó không bị lộ qua log hay lỗi.

---

## 2.4 Khi ẩn danh

Kết quả thật khi gọi `/public/whoami` không đăng nhập:

```json
{"type":"AnonymousAuthenticationToken","name":"anonymousUser","authenticated":true,
 "authorities":"[ROLE_ANONYMOUS]","credentials":"","principalType":"String"}
```

`AnonymousAuthenticationFilter` gán một user ẩn danh, nên `getAuthentication()` không trả `null` trong request bình thường. Chú ý `authenticated` là `true` dù chưa ai đăng nhập.

Vì vậy đừng kiểm tra đăng nhập bằng `auth != null && auth.isAuthenticated()`. Dùng quy tắc `authenticated()` của Spring, nó biết loại trừ user ẩn danh.

---

## 2.5 Lấy user hiện tại trong controller

| Cách | Ví dụ | Ghi chú |
|---|---|---|
| Tham số `Authentication` | `me(Authentication auth)` | Đơn giản nhất |
| Tham số `Principal` | `me(Principal p)` | Chỉ có `getName()` |
| `@AuthenticationPrincipal` | `me(@AuthenticationPrincipal UserDetails u)` | Lấy thẳng đối tượng user |
| `SecurityContextHolder` | Trong service | Không cần truyền tham số |

Trong controller nên dùng tham số để dễ test. Trong service, ưu tiên truyền tên user vào như một tham số thường.

---

## 2.6 ThreadLocal và luồng khác

Mặc định `SecurityContextHolder` dùng **ThreadLocal**: mỗi luồng có một bản riêng. Endpoint thử đọc `Authentication` từ một luồng khác qua `ExecutorService`. Kết quả thật:

```json
{"name":"admin", ..., "otherThread":null}
```

Luồng xử lý request thấy `admin`, luồng khác thấy `null`. Hậu quả: code chạy bằng `@Async`, `CompletableFuture`, hay thread pool tự tạo mất thông tin đăng nhập, và `@PreAuthorize` trong đó sẽ lỗi.

Theo tài liệu Spring Security, cách sửa là bọc executor bằng `DelegatingSecurityContextExecutorService` để sao chép context sang luồng mới.

`SecurityContextHolderFilter` dọn context khi request kết thúc, nên luồng của Tomcat không mang thông tin đăng nhập của request trước sang request sau.

---

## 2.7 Câu hỏi ôn tập

1. `SecurityContextHolder`, `SecurityContext`, `Authentication` lồng nhau thế nào?
2. Vì sao `getCredentials()` trả `null` sau khi đăng nhập?
3. User ẩn danh có `isAuthenticated()` bằng gì? Hậu quả khi tự kiểm tra?
4. Kể bốn cách lấy user hiện tại trong controller.
5. Vì sao code chạy ở luồng khác không thấy user đăng nhập?
