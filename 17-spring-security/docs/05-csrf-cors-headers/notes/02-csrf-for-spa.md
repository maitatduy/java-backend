# 2. CSRF cho ứng dụng một trang

## Mục lục

1. [Vấn đề](#21-vấn-đề)
2. [Token mặc định nằm trong session](#22-token-mặc-định-nằm-trong-session)
3. [Token trong cookie](#23-token-trong-cookie)
4. [Token chỉ sinh khi cần](#24-token-chỉ-sinh-khi-cần)
5. [Token được che](#25-token-được-che)
6. [Cấu hình hoàn chỉnh](#26-cấu-hình-hoàn-chỉnh)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 Vấn đề

Giao diện React đăng nhập bằng cookie session qua endpoint JSON của phần 03. CSRF phải bật vì dùng cookie. Nhưng không có trang HTML do server render để chèn ô `_csrf` ẩn. JavaScript cần một cách lấy token và gửi trong header.

---

## 2.2 Token mặc định nằm trong session

Kết quả thật, cấu hình CSRF mặc định:

| Request | Kết quả |
|---|---|
| `GET /hello`, đăng nhập Basic | 200, không có cookie token |
| `GET /public/csrf` trả token | 200, chỉ có `Set-Cookie: JSESSIONID` |
| `POST /echo` không có token | 403 |

Mặc định token lưu trong session phía server. JavaScript chỉ lấy được nếu có endpoint trả token, như `/public/csrf`:

```java
@GetMapping("/public/csrf")
public Map<String, String> csrf(CsrfToken token) {
    return Map.of("headerName", token.getHeaderName(), "token", token.getToken());
}
```

---

## 2.3 Token trong cookie

```java
http.csrf(c -> c
        .csrfTokenRepository(CookieCsrfTokenRepository.withHttpOnlyFalse())
        .csrfTokenRequestHandler(new CsrfTokenRequestAttributeHandler()));
```

Kết quả thật:

```text
> GET /public/csrf
Set-Cookie: XSRF-TOKEN=559cbd0c-ac4c-4db1-8ee7-167b66b960f8; Path=/
```

| Request | Kết quả |
|---|---|
| `POST /echo` không có header | 403 |
| `POST /echo` với `X-XSRF-TOKEN` bằng giá trị cookie | 200 `nhận: a` |
| `POST /echo` với `X-XSRF-TOKEN: abc` | 403 |

| Thành phần | Ý nghĩa |
|---|---|
| Cookie `XSRF-TOKEN` | Server gửi token qua cookie |
| `withHttpOnlyFalse()` | JavaScript đọc được cookie này. Đây là chủ ý, khác cookie session |
| Header `X-XSRF-TOKEN` | JavaScript đọc cookie rồi gửi lại trong header |

Trang `evil.example` cũng làm trình duyệt gửi cookie `XSRF-TOKEN`, nhưng không **đọc** được nó để đặt vào header. Server so header với cookie.

Tên `XSRF-TOKEN` và `X-XSRF-TOKEN` trùng với quy ước mà Angular và axios tự hỗ trợ.

---

## 2.4 Token chỉ sinh khi cần

Kết quả thật với cấu hình ở mục 2.3:

| Request | Có `Set-Cookie: XSRF-TOKEN`? |
|---|---|
| `GET /hello` | **Không** |
| `GET /public/csrf`, endpoint đọc `CsrfToken` | Có |

Từ Spring Security 6, token chỉ được tạo khi có code đọc nó. Giao diện mở trang đầu tiên rồi gửi `POST` ngay sẽ không có cookie để đọc, và nhận 403.

Cách xử lý: khi giao diện khởi động, gọi một endpoint như `/public/csrf` để chắc chắn đã có cookie. Theo tài liệu, cách khác là một filter đọc token ở mọi request.

---

## 2.5 Token được che

Mục 2.3 đặt `CsrfTokenRequestAttributeHandler`. Bỏ dòng đó, dùng handler mặc định. Kết quả thật:

| | Độ dài | Gửi trong header |
|---|---|---|
| Giá trị cookie `XSRF-TOKEN` | 36 ký tự | **403** |
| Token trả từ endpoint `/public/csrf` | 96 ký tự | 200 |

Handler mặc định từ Spring Security 6 là `XorCsrfTokenRequestAttributeHandler`. Nó **che** token bằng phép XOR với một chuỗi ngẫu nhiên mới ở mỗi lần đưa ra, nên giá trị đưa vào trang khác giá trị gốc trong cookie, và đổi mỗi lần. Theo tài liệu, việc này chống tấn công BREACH, dò token qua độ dài response đã nén.

Hậu quả: ứng dụng React đọc thẳng cookie rồi gửi lại, chạy tốt với Spring Security 5, nhận 403 sau khi nâng lên 6.

| Cách | Ghi chú |
|---|---|
| Đặt `CsrfTokenRequestAttributeHandler` như mục 2.3 | Header chứa đúng giá trị cookie |
| Giữ handler che, giao diện lấy token từ endpoint | An toàn hơn, thêm một request |
| Theo tài liệu Spring Security 6.4, `csrf.spa()` | Cấu hình sẵn cho ứng dụng một trang |

---

## 2.6 Cấu hình hoàn chỉnh

```java
http.csrf(c -> c
        .csrfTokenRepository(CookieCsrfTokenRepository.withHttpOnlyFalse())
        .csrfTokenRequestHandler(new CsrfTokenRequestAttributeHandler())
        .ignoringRequestMatchers("/auth/login"));
```

Phía giao diện:

```javascript
await fetch("/public/csrf", { credentials: "include" });
const token = document.cookie.split("; ").find(c => c.startsWith("XSRF-TOKEN=")).split("=")[1];
await fetch("/api/orders", {
  method: "POST",
  credentials: "include",
  headers: { "Content-Type": "application/json", "X-XSRF-TOKEN": token },
  body: JSON.stringify(order)
});
```

Theo tài liệu, bỏ qua CSRF cho endpoint đăng nhập vẫn để ngỏ kiểu tấn công "login CSRF": trang khác đăng nhập trình duyệt của nạn nhân vào tài khoản của kẻ tấn công. Với ứng dụng nhạy cảm, nên kiểm tra CSRF cả ở đăng nhập.

---

## 2.7 Câu hỏi ôn tập

1. Vì sao ứng dụng một trang dùng cookie session vẫn cần CSRF?
2. Mặc định token CSRF lưu ở đâu? JavaScript lấy nó thế nào?
3. Vì sao cookie `XSRF-TOKEN` phải đọc được bằng JavaScript mà vẫn an toàn?
4. Vì sao `GET /hello` không trả cookie token?
5. Vì sao gửi đúng giá trị cookie trong header vẫn bị 403 với handler mặc định?
6. Login CSRF là gì?
