# 2. Hành vi mặc định

## Mục lục

1. [Thêm starter](#21-thêm-starter)
2. [Mật khẩu sinh tự động](#22-mật-khẩu-sinh-tự-động)
3. [Gọi API khi chưa đăng nhập](#23-gọi-api-khi-chưa-đăng-nhập)
4. [Đăng nhập bằng HTTP Basic](#24-đăng-nhập-bằng-http-basic)
5. [Header bảo mật](#25-header-bảo-mật)
6. [Những gì vẫn mở](#26-những-gì-vẫn-mở)
7. [Khi user mặc định biến mất](#27-khi-user-mặc-định-biến-mất)
8. [Câu hỏi ôn tập](#28-câu-hỏi-ôn-tập)

---

## 2.1 Thêm starter

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

Không viết thêm dòng code nào. Ứng dụng có ba endpoint:

```java
@GetMapping("/hello")       public String hello() { return "xin chào"; }
@GetMapping("/public/ping") public String ping()  { return "pong"; }
@GetMapping("/me")          public Map<String, Object> me(Authentication auth) { ... }
```

Chỉ cần có starter trong classpath, auto-configuration của phần 00 module 13 bật bảo mật cho **mọi** endpoint.

---

## 2.2 Mật khẩu sinh tự động

Kết quả thật, log khi khởi động:

```text
Using generated security password: 33d5e12d-b17b-4d4b-b7a9-72f10bc1c4e4

This generated password is for development use only. Your security configuration must be updated before running your application in production.
```

Spring Boot tạo một user tên `user` với mật khẩu ngẫu nhiên, đổi mỗi lần khởi động. Chỉ dùng để thử.

---

## 2.3 Gọi API khi chưa đăng nhập

Kết quả thật:

```text
> curl -i localhost:8080/hello
HTTP/1.1 401
WWW-Authenticate: Basic realm="Realm"

> curl -i -H "Accept: text/html" localhost:8080/hello
HTTP/1.1 302
Location: http://localhost:8080/login
```

| Client | Nhận được | Lý do |
|---|---|---|
| `curl`, ứng dụng gọi API | 401 kèm `WWW-Authenticate: Basic` | Không nhận HTML |
| Trình duyệt | 302 tới `/login` | Header `Accept: text/html` |

Spring Security chọn cách phản hồi theo header `Accept`. `/login` trả một trang HTML tên `Please sign in` do chính Spring sinh ra.

Endpoint `/public/ping` cũng bị khóa: mặc định **không có gì** là công khai.

---

## 2.4 Đăng nhập bằng HTTP Basic

Kết quả thật:

```text
> curl -u user:<mật khẩu trong log> localhost:8080/hello
xin chào   [200]

> curl -u user:sai localhost:8080/hello
[401]

> curl -u user:<mật khẩu> localhost:8080/me
{"type":"UsernamePasswordAuthenticationToken","authorities":"[]","name":"user"}
```

User mặc định **không có quyền nào**, danh sách authority rỗng. Controller nhận được đối tượng `Authentication` qua tham số, phần 01 giải thích nó đến từ đâu.

---

## 2.5 Header bảo mật

Kết quả thật, mọi response đều có thêm:

```text
X-Content-Type-Options: nosniff
X-XSS-Protection: 0
Cache-Control: no-cache, no-store, max-age=0, must-revalidate
Pragma: no-cache
Expires: 0
X-Frame-Options: DENY
```

| Header | Chống lại |
|---|---|
| `X-Content-Type-Options: nosniff` | Trình duyệt đoán sai kiểu nội dung và chạy file như script |
| `X-Frame-Options: DENY` | Nhúng trang vào iframe để lừa bấm, gọi là clickjacking |
| `Cache-Control: no-store` | Proxy hay trình duyệt lưu lại dữ liệu riêng tư |
| `X-XSS-Protection: 0` | Tắt bộ lọc XSS cũ của trình duyệt vì chính nó gây lỗ hổng |

`Cache-Control: no-store` cũng áp dụng cho API, nên `ETag` và cache của phần 05 module 13 cần cấu hình lại nếu muốn dùng. Phần 05 của module này nói thêm về header.

---

## 2.6 Những gì vẫn mở

Kết quả thật:

```text
> curl localhost:8080/actuator/health
{"status":"UP"}   [200]
```

Spring Boot tự mở `health` để hệ thống điều phối kiểm tra được. Các endpoint actuator khác vẫn bị khóa.

Mọi thứ còn lại bị khóa, kể cả đường dẫn không tồn tại. Kết quả thật:

```text
> curl localhost:8080/khong-co                  [401]
> curl -u user:<mật khẩu> localhost:8080/khong-co   [404]
```

Người lạ không biết được đường dẫn nào tồn tại.

---

## 2.7 Khi user mặc định biến mất

Ngay lần thử đầu, project có thêm `spring-boot-starter-oauth2-resource-server` để chuẩn bị cho module 18. Kết quả thật: **không có** dòng `Using generated security password` nào, và mọi request đều 401.

Theo tài liệu Spring Boot, user mặc định chỉ được tạo khi không có bean `UserDetailsService`, `AuthenticationManager` hay `AuthenticationProvider` nào, và không có thư viện resource server trong classpath. Thêm một thư viện là đủ để hành vi mặc định đổi khác, nên đừng dựa vào user mặc định.

---

## 2.8 Câu hỏi ôn tập

1. Thêm starter mà không cấu hình gì thì endpoint nào còn công khai?
2. Vì sao `curl` nhận 401 còn trình duyệt nhận 302?
3. User mặc định tên gì, có authority nào?
4. Kể bốn header bảo mật mặc định và mỗi cái chống lại điều gì.
5. Vì sao một đường dẫn không tồn tại lại trả 401 khi chưa đăng nhập?
6. Khi nào Spring Boot không tạo user mặc định?
