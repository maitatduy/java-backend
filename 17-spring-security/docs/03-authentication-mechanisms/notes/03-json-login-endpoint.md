# 3. Endpoint đăng nhập JSON

## Mục lục

1. [Vì sao tự viết](#31-vì-sao-tự-viết)
2. [Lấy AuthenticationManager](#32-lấy-authenticationmanager)
3. [Cách viết sai](#33-cách-viết-sai)
4. [Vì sao không được nhớ](#34-vì-sao-không-được-nhớ)
5. [Cách viết đúng](#35-cách-viết-đúng)
6. [Xử lý lỗi đăng nhập](#36-xử-lý-lỗi-đăng-nhập)
7. [Câu hỏi ôn tập](#37-câu-hỏi-ôn-tập)

---

## 3.1 Vì sao tự viết

Giao diện React hay ứng dụng di động muốn:

```text
POST /auth/login
Content-Type: application/json
{"username":"alice","password":"matkhau1"}
```

và nhận lại JSON, không phải chuyển hướng 302. Form login không làm được việc này. Cách phổ biến là tự viết controller dùng `AuthenticationManager`.

Module 18 làm tương tự nhưng trả token JWT thay vì tạo session.

---

## 3.2 Lấy AuthenticationManager

Spring Boot không tạo sẵn bean `AuthenticationManager` để tiêm. Lấy từ `AuthenticationConfiguration`:

```java
@Bean
AuthenticationManager authenticationManager(AuthenticationConfiguration c) throws Exception {
    return c.getAuthenticationManager();
}
```

Manager này dùng chính `UserDetailsService` và `PasswordEncoder` của phần 02. Đường dẫn `/auth/**` phải được mở bằng `permitAll` và bỏ khỏi CSRF:

```java
.requestMatchers("/public/**", "/error", "/auth/**").permitAll()
...
.csrf(c -> c.ignoringRequestMatchers("/auth/**"))
```

---

## 3.3 Cách viết sai

```java
@PostMapping("/auth/login-naive")
public Object naive(@RequestBody LoginRequest in) {
    Authentication a = manager.authenticate(
            UsernamePasswordAuthenticationToken.unauthenticated(in.username(), in.password()));
    SecurityContextHolder.getContext().setAuthentication(a);
    return Map.of("ok", a.getName());
}
```

Kết quả thật:

```text
> curl -c cj.txt -X POST localhost:8080/auth/login-naive -d '{"username":"alice","password":"matkhau1"}' ...
{"ok":"alice"}   [200]

> curl -b cj.txt localhost:8080/me
[401]
```

Đăng nhập báo thành công, request ngay sau đó vẫn chưa đăng nhập.

---

## 3.4 Vì sao không được nhớ

`SecurityContextHolder` chỉ sống trong **một** request, phần 01 ghi chú 2. Để request sau biết bạn đã đăng nhập, `SecurityContext` phải được lưu vào session.

| Phiên bản | Ai lưu `SecurityContext` vào session |
|---|---|
| Spring Security 5 | Một filter tự động lưu cuối mỗi request |
| Spring Security 6 | Chỉ các filter xác thực tự lưu. Code của bạn phải **tự gọi** lưu |

Theo tài liệu Spring Security, thay đổi này giúp tránh ghi session không cần thiết. Nhưng hầu hết bài hướng dẫn cũ trên mạng viết theo kiểu mục 3.3 và không còn chạy.

---

## 3.5 Cách viết đúng

```java
private final SecurityContextRepository repo = new HttpSessionSecurityContextRepository();

@PostMapping("/auth/login")
public ResponseEntity<?> login(@RequestBody LoginRequest in, HttpServletRequest req, HttpServletResponse res) {
    Authentication a = manager.authenticate(
            UsernamePasswordAuthenticationToken.unauthenticated(in.username(), in.password()));
    SecurityContext ctx = SecurityContextHolder.createEmptyContext();
    ctx.setAuthentication(a);
    SecurityContextHolder.setContext(ctx);
    repo.saveContext(ctx, req, res);
    return ResponseEntity.ok(Map.of("ok", a.getName()));
}
```

Kết quả thật:

```text
> POST /auth/login           {"ok":"alice"}   [200]
> GET /me với cookie        {"type":"UsernamePasswordAuthenticationToken","authorities":"[ROLE_USER]","name":"alice"}   [200]
```

| Dòng | Vì sao |
|---|---|
| `createEmptyContext()` | Tạo context mới thay vì sửa context dùng chung, tránh lỗi khi nhiều luồng |
| `repo.saveContext(...)` | Lưu vào session, request sau mới đọc được |

Theo tài liệu, endpoint tự viết như vậy **không** tự đổi session id. Để chống session fixation như ghi chú 2, gọi `req.changeSessionId()` trước khi lưu, khi request đã có session:

```java
if (req.getSession(false) != null) req.changeSessionId();
```

Kết quả thật sau khi thêm dòng này: `JSESSIONID` đổi từ `DABDCDE6...` sang `165429F0...`, và `/me` với cookie mới vẫn trả `alice`.

---

## 3.6 Xử lý lỗi đăng nhập

`authenticate` ném `AuthenticationException` khi sai. Bắt và trả 401. Kết quả thật khi trả về tên ngoại lệ:

| Đăng nhập | Response |
|---|---|
| `alice`, sai mật khẩu | `{"error":"BadCredentialsException"}` 401 |
| `nobody` | `{"error":"BadCredentialsException"}` 401 |
| `dave` bị vô hiệu, **sai** mật khẩu | `{"error":"DisabledException"}` 401 |

Dòng cuối làm lộ việc `dave` tồn tại, phần 02 ghi chú 4 đã phân tích. Response đúng cho mọi trường hợp:

```json
{"type":"about:blank","title":"Unauthorized","status":401,"detail":"Tên đăng nhập hoặc mật khẩu không đúng"}
```

Ghi chi tiết ngoại lệ vào log, không đưa ra response.

---

## 3.7 Câu hỏi ôn tập

1. Vì sao API cần endpoint đăng nhập JSON thay vì form login?
2. Lấy bean `AuthenticationManager` thế nào?
3. Vì sao cách viết ở mục 3.3 không giữ được đăng nhập?
4. Spring Security 6 thay đổi gì về việc lưu `SecurityContext`?
5. Viết lại endpoint đăng nhập đúng và giải thích từng dòng.
6. Response lỗi đăng nhập nên chứa gì, không nên chứa gì?
