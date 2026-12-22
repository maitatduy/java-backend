# 4. Response lỗi cho API

## Mục lục

1. [Response mặc định](#41-response-mặc-định)
2. [AuthenticationEntryPoint dạng JSON](#42-authenticationentrypoint-dạng-json)
3. [Lỗi phông chữ](#43-lỗi-phông-chữ)
4. [Basic sai mật khẩu bỏ qua entry point](#44-basic-sai-mật-khẩu-bỏ-qua-entry-point)
5. [AccessDeniedHandler](#45-accessdeniedhandler)
6. [Vì sao không dùng @ControllerAdvice](#46-vì-sao-không-dùng-controlleradvice)
7. [Câu hỏi ôn tập](#47-câu-hỏi-ôn-tập)

---

## 4.1 Response mặc định

Kết quả thật, chưa tùy biến gì:

| Request chưa đăng nhập | Response |
|---|---|
| `Accept: application/json` | 401, thân `{"timestamp":"...","status":401,"error":"Unauthorized","path":"/me"}` |
| `Accept: text/html` | 302 tới `/login` |

Thân JSON là của Spring Boot qua `/error`, không theo dạng ProblemDetail mà module 13 đã thống nhất. Client phải xử lý hai kiểu lỗi khác nhau.

---

## 4.2 AuthenticationEntryPoint dạng JSON

```java
AuthenticationEntryPoint ep = (req, res, ex) -> {
    res.setStatus(401);
    res.setContentType("application/problem+json");
    res.setCharacterEncoding("UTF-8");
    res.getWriter().write("""
        {"type":"about:blank","title":"Unauthorized","status":401,
         "detail":"Cần đăng nhập","code":"AUTH_REQUIRED"}""");
};

http.exceptionHandling(e -> e.authenticationEntryPoint(ep));
```

Kết quả thật:

```text
> curl localhost:8080/me
{"type":"about:blank","title":"Unauthorized","status":401,"detail":"Cần đăng nhập","code":"AUTH_REQUIRED"}   [401]

> curl -H "Accept: text/html" localhost:8080/me
{"type":"about:blank", ... }   [401]
```

Khi đã đặt entry point, nó dùng cho mọi request, kể cả trình duyệt: không còn chuyển hướng tới `/login`. Ứng dụng có cả trang web và API thì tách hai chain như phần 01 ghi chú 4.

Trong code thật, dùng `ObjectMapper` để ghi `ProblemDetail` thay vì viết chuỗi JSON bằng tay.

---

## 4.3 Lỗi phông chữ

Phiên bản đầu thiếu dòng `setCharacterEncoding`. Kết quả thật:

```text
{"type":"about:blank","title":"Unauthorized","status":401,"detail":"C?n ??ng nh?p","code":"AUTH_REQUIRED"}
```

Ghi thẳng vào `HttpServletResponse` thì không có Spring MVC lo bảng mã. Mặc định của servlet là ISO-8859-1, các ký tự tiếng Việt thành dấu hỏi. Luôn đặt `UTF-8` trước khi gọi `getWriter()`.

---

## 4.4 Basic sai mật khẩu bỏ qua entry point

Kết quả thật với entry point ở mục 4.2:

```text
> curl -u alice:sai localhost:8080/me
{"timestamp":"...","status":401,"error":"Unauthorized","path":"/me"}
```

Request **sai mật khẩu** vẫn nhận thân lỗi mặc định. `BasicAuthenticationFilter` có entry point riêng, không dùng cái khai báo trong `exceptionHandling`. Phải gắn thêm:

```java
http.httpBasic(b -> b.authenticationEntryPoint(ep));
```

Kết quả thật sau khi gắn: cả hai trường hợp đều trả ProblemDetail với `"detail":"Cần đăng nhập"`.

| Lỗi | Ai xử lý |
|---|---|
| Chưa có thông tin đăng nhập | Entry point của `exceptionHandling` |
| Có header Basic nhưng sai | Entry point của `httpBasic` |
| Đăng nhập JSON tự viết sai | Controller của bạn, ghi chú 3 |

---

## 4.5 AccessDeniedHandler

Tương tự cho 403:

```java
http.exceptionHandling(e -> e
        .authenticationEntryPoint(ep)
        .accessDeniedHandler((req, res, ex) -> {
            res.setStatus(403);
            res.setContentType("application/problem+json");
            res.setCharacterEncoding("UTF-8");
            res.getWriter().write("""
                {"type":"about:blank","title":"Forbidden","status":403,"code":"ACCESS_DENIED"}""");
        }));
```

Bảng mã nên thống nhất với phần 04 module 13:

| Tình huống | Mã | `code` gợi ý |
|---|---|---|
| Chưa đăng nhập | 401 | `AUTH_REQUIRED` |
| Sai thông tin đăng nhập | 401 | `BAD_CREDENTIALS` |
| Không đủ quyền | 403 | `ACCESS_DENIED` |
| Thiếu hoặc sai token CSRF | 403 | `CSRF_INVALID` |

---

## 4.6 Vì sao không dùng @ControllerAdvice

Lỗi xác thực và phân quyền theo URL xảy ra **trong filter**, trước `DispatcherServlet`. `@RestControllerAdvice` của module 13 chỉ bắt lỗi trong controller, nên không bao giờ thấy chúng.

Ngoại lệ là `@PreAuthorize`: nó chạy trong controller hoặc service, nên advice **có** thấy. Phần 04 cho thấy kết quả thật khi advice bắt `Exception` nuốt mất lỗi phân quyền và trả 500.

---

## 4.7 Câu hỏi ôn tập

1. Response 401 mặc định khác ProblemDetail thế nào?
2. Viết một `AuthenticationEntryPoint` trả ProblemDetail.
3. Vì sao tiếng Việt bị thành dấu hỏi? Sửa thế nào?
4. Vì sao request Basic sai mật khẩu không đi qua entry point của `exceptionHandling`?
5. Lỗi 403 tùy biến ở đâu?
6. Vì sao `@RestControllerAdvice` không bắt được lỗi 401 của filter?
