# 2. Form login và session

## Mục lục

1. [Bật form login](#21-bật-form-login)
2. [Lấy trang và token CSRF](#22-lấy-trang-và-token-csrf)
3. [Gửi form](#23-gửi-form)
4. [Session fixation](#24-session-fixation)
5. [Dùng cookie cho request sau](#25-dùng-cookie-cho-request-sau)
6. [Logout](#26-logout)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 Bật form login

```java
http.formLogin(Customizer.withDefaults())
    .logout(l -> l.logoutSuccessHandler(new HttpStatusReturningLogoutSuccessHandler(HttpStatus.NO_CONTENT)));
```

Thêm `UsernamePasswordAuthenticationFilter` xử lý `POST /login`, filter sinh trang `GET /login`, và `LogoutFilter` xử lý `POST /logout`.

Form login hợp với ứng dụng web render phía server, module 16. Ghi chú này đi hết luồng bằng `curl` để thấy từng bước.

---

## 2.2 Lấy trang và token CSRF

```text
curl -c cj.txt localhost:8080/login > login.html
```

Kết quả thật:

- Trang có ô ẩn `<input name="_csrf" type="hidden" value="...">`, token dài 96 ký tự.
- File cookie có `JSESSIONID`, ví dụ bắt đầu bằng `D8AD128E`.

Token CSRF gắn với session. Phần 05 giải thích vì sao cần nó.

---

## 2.3 Gửi form

Kết quả thật:

| Request | Kết quả |
|---|---|
| `POST /login` không có `_csrf` | 403 |
| `POST /login` có `_csrf`, sai mật khẩu | 302 tới `/login?error` |
| `POST /login` có `_csrf`, đúng mật khẩu | 302 tới `/`, kèm `Set-Cookie: JSESSIONID=F8C61302...` |

Form login phản hồi bằng chuyển hướng, vì nó dành cho trình duyệt. Client API cần JSON thì dùng ghi chú 3.

---

## 2.4 Session fixation

So hai giá trị `JSESSIONID`: `D8AD128E` trước khi đăng nhập, `F8C61302` sau khi đăng nhập. Kết quả thật: **đã đổi**.

Tấn công session fixation:

1. Kẻ xấu lấy một session id hợp lệ chưa đăng nhập.
2. Lừa nạn nhân dùng session id đó, ví dụ qua một đường link.
3. Nạn nhân đăng nhập. Nếu session id giữ nguyên, kẻ xấu đang có session đã đăng nhập.

Spring Security đổi session id ngay khi đăng nhập thành công, nên session id cũ trở nên vô dụng. Theo tài liệu, đó là chiến lược `changeSessionId`, mặc định bật.

---

## 2.5 Dùng cookie cho request sau

```text
> curl -b cj.txt localhost:8080/me
{"type":"UsernamePasswordAuthenticationToken","authorities":"[ROLE_USER]","name":"alice"}
```

Không gửi mật khẩu nữa. `SecurityContextHolderFilter` đọc `SecurityContext` từ session theo cookie và đặt vào `SecurityContextHolder`.

Cookie `JSESSIONID` có cờ `HttpOnly`: JavaScript không đọc được, giảm thiệt hại khi trang bị chèn script. Trên HTTPS nên có thêm cờ `Secure` và thuộc tính `SameSite`.

Session lưu trong bộ nhớ của một máy chủ. Chạy nhiều máy chủ thì cần lưu session chung, theo tài liệu là Spring Session với Redis hoặc cơ sở dữ liệu.

---

## 2.6 Logout

Kết quả thật:

| Request | Kết quả |
|---|---|
| `GET /logout` | 200, trang hỏi "Are you sure you want to log out?" |
| `POST /logout` không có token CSRF | 403 |

Logout bắt buộc là `POST` kèm token CSRF. Nếu `GET` cũng đăng xuất được, một thẻ `<img src="/logout">` trên trang bất kỳ sẽ đăng xuất người dùng của bạn.

Khi logout thành công, `LogoutFilter` hủy session, xóa `SecurityContext`, và gọi `logoutSuccessHandler`. Ví dụ ở mục 2.1 trả 204 thay vì chuyển hướng.

---

## 2.7 Câu hỏi ôn tập

1. Form login thêm những filter và đường dẫn nào?
2. Token CSRF nằm ở đâu trong trang đăng nhập? Gửi form thiếu nó thì sao?
3. Đăng nhập sai và đúng thì nhận phản hồi gì?
4. Session fixation là gì? Spring chống nó thế nào?
5. Sau khi đăng nhập, request sau chứng minh danh tính bằng gì?
6. Vì sao logout phải là `POST`?
