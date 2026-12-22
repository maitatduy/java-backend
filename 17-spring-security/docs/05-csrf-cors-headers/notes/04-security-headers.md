# 4. Header bảo mật

## Mục lục

1. [Header mặc định](#41-header-mặc-định)
2. [Content-Security-Policy](#42-content-security-policy)
3. [HSTS](#43-hsts)
4. [Cache-Control và API](#44-cache-control-và-api)
5. [Cookie an toàn](#45-cookie-an-toàn)
6. [Kiểm tra header](#46-kiểm-tra-header)
7. [Câu hỏi ôn tập](#47-câu-hỏi-ôn-tập)

---

## 4.1 Header mặc định

Kết quả thật, mọi response:

```text
X-Content-Type-Options: nosniff
X-XSS-Protection: 0
Cache-Control: no-cache, no-store, max-age=0, must-revalidate
Pragma: no-cache
Expires: 0
X-Frame-Options: DENY
```

Phần 00 đã giải thích từng header. Chúng do `HeaderWriterFilter` ghi, cấu hình bằng `http.headers(...)`.

---

## 4.2 Content-Security-Policy

CSP cho trình duyệt biết trang được tải script, ảnh, font từ đâu. Nếu kẻ tấn công chèn được `<script src="https://evil.example/x.js">` vào trang, trình duyệt từ chối tải.

```java
http.headers(h -> h.contentSecurityPolicy(c -> c.policyDirectives("default-src 'self'")));
```

Kết quả thật:

```text
Content-Security-Policy: default-src 'self'
```

| Chỉ thị | Ý nghĩa |
|---|---|
| `default-src 'self'` | Mọi loại tài nguyên chỉ từ cùng nguồn |
| `script-src 'self' https://cdn.example` | Script từ cùng nguồn và một CDN |
| `frame-ancestors 'none'` | Không cho nhúng vào iframe, thay thế `X-Frame-Options` |

CSP quan trọng với trang HTML. API chỉ trả JSON vẫn nên có `default-src 'none'`, theo tài liệu OWASP, để response bị mở thẳng trong trình duyệt cũng không chạy được gì.

Bắt đầu bằng `Content-Security-Policy-Report-Only` để xem chính sách chặn những gì mà chưa làm hỏng trang.

---

## 4.3 HSTS

`Strict-Transport-Security` bảo trình duyệt: trong một khoảng thời gian, chỉ được kết nối tên miền này bằng HTTPS, kể cả khi người dùng gõ `http://`.

Kết quả thật: response qua `http://localhost` **không có** header này. Theo tài liệu, Spring Security chỉ ghi HSTS cho request HTTPS, vì trình duyệt bỏ qua HSTS trên HTTP.

Theo tài liệu, giá trị mặc định là `max-age=31536000 ; includeSubDomains`, tức một năm. Khi ứng dụng chạy sau reverse proxy làm HTTPS, Spring chỉ thấy HTTP. Cần `server.forward-headers-strategy=native` hoặc `framework` để Spring đọc header `X-Forwarded-Proto` và biết request gốc là HTTPS.

---

## 4.4 Cache-Control và API

`Cache-Control: no-store` trên mọi response là an toàn cho dữ liệu riêng tư, nhưng tắt luôn cache có chủ đích. Phần 05 module 13 dùng `ETag` và cache cho danh sách sản phẩm công khai.

Khi controller tự đặt `Cache-Control`, theo tài liệu Spring Security giữ nguyên giá trị đó thay vì ghi đè. Ví dụ endpoint công khai:

```java
return ResponseEntity.ok()
        .cacheControl(CacheControl.maxAge(Duration.ofMinutes(5)).cachePublic())
        .eTag(etag)
        .body(products);
```

Chỉ làm vậy với dữ liệu giống nhau cho mọi người. Dữ liệu của từng user không bao giờ được `public`.

---

## 4.5 Cookie an toàn

Kết quả thật, cookie session mặc định:

```text
Set-Cookie: JSESSIONID=...; Path=/; HttpOnly
```

| Thuộc tính | Có sẵn | Ý nghĩa |
|---|---|---|
| `HttpOnly` | Có | JavaScript không đọc được |
| `Secure` | Không, vì đang chạy HTTP | Chỉ gửi qua HTTPS |
| `SameSite` | Không | Ghi chú 1 mục 1.6 |

Trên môi trường thật, theo tài liệu Spring Boot:

```properties
server.servlet.session.cookie.secure=true
server.servlet.session.cookie.same-site=lax
```

Cookie `XSRF-TOKEN` của ghi chú 2 cố ý không có `HttpOnly`. Không bao giờ bỏ `HttpOnly` khỏi cookie session.

---

## 4.6 Kiểm tra header

```powershell
curl.exe -s -D - -o NUL -u alice:p localhost:8080/hello
```

Danh sách cần có trên môi trường thật:

| Header | Giá trị gợi ý |
|---|---|
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` |
| `Content-Security-Policy` | Theo ứng dụng, tối thiểu `default-src 'self'` |
| `X-Content-Type-Options` | `nosniff` |
| `X-Frame-Options` hoặc `frame-ancestors` | `DENY` hoặc `'none'` |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |
| Cookie session | `HttpOnly; Secure; SameSite=Lax` |

Không gửi header lộ thông tin như `Server: Apache/2.4.1` hay `X-Powered-By`.

---

## 4.7 Câu hỏi ôn tập

1. Header bảo mật mặc định do filter nào ghi? Cấu hình ở đâu?
2. CSP chống lại điều gì? Viết một chính sách chỉ cho phép tài nguyên cùng nguồn.
3. Vì sao response qua `http://localhost` không có HSTS?
4. Ứng dụng sau reverse proxy cần gì để HSTS và cookie `Secure` hoạt động?
5. Làm sao để một endpoint công khai vẫn được cache?
6. Cookie session nên có những thuộc tính nào?
