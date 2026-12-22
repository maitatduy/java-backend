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

Đặt code của phần này trong package `com.backend.springsecurity.authn`, cấu hình dưới profile `authn`.

```text
src/main/java/com/backend/springsecurity/
└── authn/
    ├── theory/
    │   ├── AuthnSecurityConfig.java
    │   ├── ProblemEntryPoint.java
    │   ├── ProblemAccessDeniedHandler.java
    │   ├── LoginRequest.java
    │   └── LoginController.java
    └── exercises/
        ├── Ex01...java
        └── Ex10BrokenLoginController.java
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `AuthnSecurityConfig.java` | Ghi chú 1, 2, 4 | Form login, HTTP Basic, logout trả 204, entry point và handler gắn đúng chỗ, bean `AuthenticationManager` |
| `ProblemEntryPoint.java` | Ghi chú 4 | Ghi `ProblemDetail` bằng `ObjectMapper`, UTF-8 |
| `ProblemAccessDeniedHandler.java` | Ghi chú 4 | Tương tự cho 403 |
| `LoginController.java` | Ghi chú 3 | Đăng nhập JSON, đổi session id, lưu context, cùng một thông báo cho mọi lỗi |

---

## 5.3 Lỗi thường gặp khi chạy

| Thông báo hoặc hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `No qualifying bean of type AuthenticationManager` | Chưa khai báo bean | Ghi chú 3 mục 3.2 |
| Đăng nhập JSON trả 200 nhưng request sau 401 | Không lưu `SecurityContext` | Ghi chú 3 mục 3.5 |
| `POST /auth/login` trả 403 | CSRF chặn | `ignoringRequestMatchers("/auth/**")` |
| `POST /auth/login` trả 401 trước khi vào controller | Chưa `permitAll` cho `/auth/**` | Mở đường dẫn |
| `POST /login` hay `POST /logout` trả 403 | Thiếu token CSRF | Ghi chú 2 |
| Tiếng Việt thành `?` trong lỗi 401 | Thiếu `setCharacterEncoding("UTF-8")` | Ghi chú 4 mục 4.3 |
| Basic sai mật khẩu trả lỗi mặc định | Entry point chưa gắn vào `httpBasic` | Ghi chú 4 mục 4.4 |

---

## 5.4 Cách chạy

```powershell
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.profiles=authn"
```

Đăng nhập JSON và dùng cookie:

```powershell
curl.exe -c cj.txt -X POST localhost:8080/auth/login -H "Content-Type: application/json" -d '{\"username\":\"alice\",\"password\":\"matkhau1\"}'
curl.exe -b cj.txt localhost:8080/me
```

---

## 5.5 Bài tập

1. **Basic bằng tay:** tự mã hóa Base64 chuỗi `alice:matkhau1` và gửi header `Authorization` không dùng `-u`. Giải mã ngược một header để thấy mật khẩu.
2. **Không trạng thái:** so header của response khi dùng `STATELESS` và `IF_REQUIRED` với HTTP Basic.
3. **Form login:** đi hết luồng ở ghi chú 2 bằng `curl`: lấy token, đăng nhập sai, đăng nhập đúng, gọi `/me`, logout.
4. **Session fixation:** ghi lại `JSESSIONID` trước và sau khi đăng nhập. Tìm trong tài liệu cách tắt bảo vệ này và giải thích vì sao không nên tắt.
5. **Đăng nhập sai cách:** viết endpoint như ghi chú 3 mục 3.3, chứng minh request sau vẫn 401.
6. **Đăng nhập đúng cách:** sửa lại theo mục 3.5, thêm `changeSessionId`. Kiểm tra session id đổi sau đăng nhập.
7. **Một thông báo:** sửa endpoint đăng nhập để mọi lỗi trả cùng một ProblemDetail. Thử với user sai mật khẩu, không tồn tại, bị vô hiệu.
8. **Entry point:** viết `ProblemEntryPoint` dùng `ObjectMapper`. Kiểm tra cả request không có thông tin đăng nhập và request Basic sai mật khẩu.
9. **403 dạng JSON:** thêm một endpoint chỉ ADMIN được gọi, viết `ProblemAccessDeniedHandler` và kiểm tra bằng user thường.
10. **Tìm lỗi:** đoạn code dưới đây có đúng năm lỗi. Tìm và sửa cả năm.

```java
@RestController
@RequestMapping("/auth")
public class Ex10BrokenLoginController {
    private final AuthenticationManager manager;

    public Ex10BrokenLoginController(AuthenticationManager manager) { this.manager = manager; }

    @GetMapping("/login")
    public Object login(@RequestParam String username, @RequestParam String password) {
        try {
            Authentication a = manager.authenticate(
                    UsernamePasswordAuthenticationToken.unauthenticated(username, password));
            SecurityContextHolder.getContext().setAuthentication(a);
            return Map.of("ok", a.getName());
        } catch (AuthenticationException e) {
            return Map.of("error", e.getMessage());
        }
    }
}
```

Gợi ý: phương thức HTTP và nơi đặt mật khẩu, lưu context, session id, mã trạng thái khi lỗi, nội dung lỗi.

---

## 5.6 Tự kiểm tra

Sau khi hoàn thành, bạn nên tự trả lời được mà không cần xem tài liệu:

- HTTP Basic hoạt động thế nào, ưu nhược, khi nào dùng.
- Luồng form login, token CSRF, session fixation, logout.
- Cách viết endpoint đăng nhập JSON được nhớ qua các request.
- Cách trả 401 và 403 dạng ProblemDetail và gắn chúng đúng chỗ.
