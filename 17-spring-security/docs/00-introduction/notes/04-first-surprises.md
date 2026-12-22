# 4. Bất ngờ đầu tiên

## Mục lục

1. [POST đúng mật khẩu vẫn 401](#41-post-đúng-mật-khẩu-vẫn-401)
2. [Đọc log để tìm nguyên nhân](#42-đọc-log-để-tìm-nguyên-nhân)
3. [Chuỗi sự kiện](#43-chuỗi-sự-kiện)
4. [Hai cách sửa](#44-hai-cách-sửa)
5. [Trang /error bị khóa](#45-trang-error-bị-khóa)
6. [Quy trình gỡ lỗi](#46-quy-trình-gỡ-lỗi)
7. [Câu hỏi ôn tập](#47-câu-hỏi-ôn-tập)

---

## 4.1 POST đúng mật khẩu vẫn 401

Với cấu hình mặc định, `GET /hello` kèm mật khẩu đúng trả 200. Thử `POST`. Kết quả thật:

```text
> curl -i -u user:<mật khẩu> -X POST localhost:8080/echo -H "Content-Type: text/plain" -d abc
HTTP/1.1 401
WWW-Authenticate: Basic realm="Realm"
```

Mật khẩu đúng, user đúng, cùng ứng dụng, chỉ khác phương thức. Response nói "chưa đăng nhập". Đây là câu hỏi phổ biến nhất của người mới dùng Spring Security.

---

## 4.2 Đọc log để tìm nguyên nhân

Kết quả thật với log DEBUG:

```text
FilterChainProxy               : Securing POST /echo
CsrfFilter                     : Invalid CSRF token found for http://localhost:8080/echo
AccessDeniedHandlerImpl        : Responding with 403 status code
FilterChainProxy               : Securing POST /error
DelegatingAuthenticationEntryPoint : ... Using default entry point ...BasicAuthenticationEntryPoint
```

Có hai request trong log: `POST /echo` rồi `POST /error`. Lỗi thật là **CSRF**, mã thật là **403**, nhưng client nhận 401.

---

## 4.3 Chuỗi sự kiện

| Bước | Chuyện gì xảy ra |
|---|---|
| 1 | `CsrfFilter` chạy, không thấy token CSRF trong request `POST` |
| 2 | Nó từ chối với 403. Lúc này `BasicAuthenticationFilter` **chưa chạy**, vì nó đứng sau `CsrfFilter` |
| 3 | Tomcat chuyển tiếp lỗi tới `/error` để dựng thân lỗi, như phần 04 module 13 |
| 4 | Request `/error` cũng đi qua chuỗi filter, lần này với tư cách người chưa đăng nhập |
| 5 | `/error` không được mở nên bị từ chối với 401 |

Client nhận kết quả của bước 5 và mất hoàn toàn thông tin về bước 2.

Nhìn lại thứ tự filter ở ghi chú 3: `CsrfFilter` đứng thứ sáu, `BasicAuthenticationFilter` thứ mười hai. Header `Authorization` hoàn toàn không được đọc.

---

## 4.4 Hai cách sửa

**Gửi token CSRF.** Đúng khi ứng dụng dùng cookie session, phần 05 chỉ cách.

**Tắt CSRF.** Đúng với API không dùng cookie, chỉ dùng header `Authorization`:

```java
http.csrf(c -> c.disable());
```

Sau khi tắt, kết quả thật với cấu hình của phần 01: `POST /api/echo` trả `nhận: abc` với 200.

Đừng tắt CSRF chỉ vì nó gây phiền. Phần 05 giải thích khi nào tắt là an toàn.

---

## 4.5 Trang /error bị khóa

Bước 5 ở mục 4.3 là lỗi cấu hình thứ hai: `/error` không được mở. Hậu quả lớn hơn ở phần 01, kết quả thật: request API chưa đăng nhập nhận **302 tới trang `/login`** thay vì 401, vì `/error` rơi vào một chain khác có form đăng nhập.

Luôn thêm `/error` vào danh sách `permitAll`:

```java
.requestMatchers("/public/**", "/error").permitAll()
```

Mở `/error` không làm lộ gì: nó chỉ hiển thị lỗi của request trước, và Spring Boot vẫn ẩn chi tiết theo cấu hình `server.error.include-*` của module 13.

Theo tài liệu, khi mọi đường dẫn đều cần đăng nhập, một cách khác là cho phép mọi request chuyển tiếp nội bộ bằng `dispatcherTypeMatchers(DispatcherType.ERROR).permitAll()`.

---

## 4.6 Quy trình gỡ lỗi

Khi nhận 401 hay 403 không hiểu được:

1. Bật `logging.level.org.springframework.security=DEBUG`.
2. Tìm dòng `Securing <phương thức> <đường dẫn>` của request.
3. Đọc các dòng ngay sau nó: filter nào từ chối, với lý do gì.
4. Nếu có dòng `Securing ... /error` ngay sau, mã thật là của request đầu, không phải mã client nhận.
5. So thứ tự filter với dòng `Will secure any request with filters`.

---

## 4.7 Câu hỏi ôn tập

1. Vì sao `POST` đúng mật khẩu lại nhận 401 với cấu hình mặc định?
2. Filter nào từ chối request đầu tiên? Với mã gì?
3. Vì sao header `Authorization` không được đọc?
4. Vì sao client nhận 401 chứ không phải 403?
5. Khi nào được tắt CSRF?
6. Vì sao phải mở `/error`?
