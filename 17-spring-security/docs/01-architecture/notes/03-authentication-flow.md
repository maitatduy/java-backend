# 3. Luồng xác thực

## Mục lục

1. [Các thành phần](#31-các-thành-phần)
2. [Luồng khi đúng mật khẩu](#32-luồng-khi-đúng-mật-khẩu)
3. [Luồng khi sai mật khẩu](#33-luồng-khi-sai-mật-khẩu)
4. [ExceptionTranslationFilter](#34-exceptiontranslationfilter)
5. [AuthorizationFilter](#35-authorizationfilter)
6. [Tùy biến ở đâu](#36-tùy-biến-ở-đâu)
7. [Câu hỏi ôn tập](#37-câu-hỏi-ôn-tập)

---

## 3.1 Các thành phần

| Thành phần | Việc |
|---|---|
| Filter xác thực | Đọc thông tin đăng nhập từ request, ví dụ `BasicAuthenticationFilter` |
| `AuthenticationManager` | Interface với một method `authenticate` |
| `ProviderManager` | Cài đặt mặc định, hỏi lần lượt từng provider |
| `AuthenticationProvider` | Kiểm tra một loại thông tin đăng nhập |
| `DaoAuthenticationProvider` | Provider cho tên và mật khẩu, dùng `UserDetailsService` và `PasswordEncoder` |
| `UserDetailsService` | Tải user theo tên, phần 02 |
| `PasswordEncoder` | So mật khẩu với bản băm, phần 02 |

---

## 3.2 Luồng khi đúng mật khẩu

```text
BasicAuthenticationFilter
  │ tạo UsernamePasswordAuthenticationToken chưa xác thực: alice / matkhau1
  ▼
ProviderManager.authenticate
  ▼
DaoAuthenticationProvider
  ├── UserDetailsService.loadUserByUsername("alice")
  ├── kiểm tra tài khoản: khóa, vô hiệu, hết hạn
  └── PasswordEncoder.matches("matkhau1", bản băm)
  ▼
Authentication đã xác thực: principal = User, authorities = [ROLE_USER], credentials = null
  ▼
SecurityContextHolder.getContext().setAuthentication(...)
```

Phần 02 cho thấy sự kiện `AuthenticationSuccessEvent` được phát ra ở bước cuối.

---

## 3.3 Luồng khi sai mật khẩu

Provider ném một lớp con của `AuthenticationException`. Kết quả thật ở phần 02:

| Trường hợp | Ngoại lệ |
|---|---|
| Sai mật khẩu | `BadCredentialsException: Bad credentials` |
| User không tồn tại | `BadCredentialsException: Bad credentials` |
| Tài khoản vô hiệu | `DisabledException: User is disabled` |
| Tài khoản bị khóa | `LockedException: User account is locked` |

Filter xác thực bắt ngoại lệ, gọi **entry point** để trả 401, và không chuyển request đi tiếp.

---

## 3.4 ExceptionTranslationFilter

Filter này bọc các filter sau nó. Khi có lỗi bảo mật xảy ra phía sau:

| Lỗi | User hiện tại | Kết quả |
|---|---|---|
| `AuthenticationException` | Bất kỳ | Gọi `AuthenticationEntryPoint`, thường là 401 |
| `AccessDeniedException` | Ẩn danh | Coi như chưa đăng nhập, gọi entry point, 401 |
| `AccessDeniedException` | Đã đăng nhập | Gọi `AccessDeniedHandler`, 403 |

Đây là lý do người lạ vào trang admin nhận 401, còn user thường vào trang admin nhận 403. Kết quả thật ở phần 04: `DELETE` sản phẩm khi ẩn danh trả 401, khi đăng nhập bằng user thường trả 403.

| Thành phần | Mặc định |
|---|---|
| `AuthenticationEntryPoint` | Basic: 401 kèm `WWW-Authenticate`. Form: 302 tới `/login` |
| `AccessDeniedHandler` | 403 rồi chuyển tới `/error` |

---

## 3.5 AuthorizationFilter

Filter cuối cùng của chain. Nó lấy `Authentication` từ `SecurityContextHolder`, áp quy tắc `authorizeHttpRequests`, và ném `AccessDeniedException` nếu không đạt.

Vì đứng cuối, nó chạy sau mọi filter xác thực: lúc này đã biết chắc user là ai, hoặc là ẩn danh.

---

## 3.6 Tùy biến ở đâu

| Muốn | Tùy biến |
|---|---|
| Tải user từ cơ sở dữ liệu | Bean `UserDetailsService`, phần 02 |
| Đổi thuật toán băm | Bean `PasswordEncoder`, phần 02 |
| Tự viết endpoint đăng nhập | Dùng `AuthenticationManager`, phần 03 |
| Trả 401 dạng JSON | `AuthenticationEntryPoint`, phần 03 |
| Trả 403 dạng JSON | `AccessDeniedHandler`, phần 03 |
| Xác thực bằng token | Filter và provider riêng, module 18 |

Chỉ thay đúng mảnh cần thay. Phần còn lại của luồng vẫn do Spring lo.

---

## 3.7 Câu hỏi ôn tập

1. `AuthenticationManager`, `ProviderManager`, `AuthenticationProvider` liên quan thế nào?
2. `DaoAuthenticationProvider` cần hai bean nào?
3. Kể lại luồng xác thực khi đúng mật khẩu.
4. Vì sao người ẩn danh nhận 401 còn user thường nhận 403 khi vào trang admin?
5. Vì sao `AuthorizationFilter` đứng cuối chain?
