# 1. HTTP Basic

## Mục lục

1. [Header Authorization](#11-header-authorization)
2. [Base64 không phải mã hóa](#12-base64-không-phải-mã-hóa)
3. [Bật HTTP Basic](#13-bật-http-basic)
4. [Không trạng thái](#14-không-trạng-thái)
5. [Ưu và nhược](#15-ưu-và-nhược)
6. [Câu hỏi ôn tập](#16-câu-hỏi-ôn-tập)

---

## 1.1 Header Authorization

HTTP Basic là cách xác thực đơn giản nhất do chuẩn HTTP định nghĩa. Client gửi kèm **mỗi** request:

```text
Authorization: Basic YWxpY2U6bWF0a2hhdTE=
```

Phần sau chữ `Basic` là Base64 của chuỗi `tên:mật khẩu`. `curl -u alice:matkhau1` tự tạo header này.

Khi thiếu hoặc sai, server trả:

```text
HTTP/1.1 401
WWW-Authenticate: Basic realm="Realm"
```

Trình duyệt thấy header `WWW-Authenticate` sẽ hiện hộp thoại hỏi tên và mật khẩu.

---

## 1.2 Base64 không phải mã hóa

```text
YWxpY2U6bWF0a2hhdTE=   giải Base64   alice:matkhau1
```

Ai đọc được request là đọc được mật khẩu. Vì vậy HTTP Basic **chỉ** được dùng qua HTTPS. Điều này đúng với mọi cách xác thực: form login gửi mật khẩu trong thân request, token JWT ở module 18 cũng đọc được nếu bị chặn giữa đường.

---

## 1.3 Bật HTTP Basic

```java
http.httpBasic(Customizer.withDefaults());
```

Thêm `BasicAuthenticationFilter` vào chain. Filter này:

1. Không có header `Authorization: Basic` thì bỏ qua, để filter sau quyết định.
2. Có header thì giải mã, gọi `AuthenticationManager`.
3. Đúng thì lưu `Authentication` vào `SecurityContextHolder`.
4. Sai thì gọi entry point trả 401 ngay.

Kết quả thật ở phần 01: request đúng mật khẩu trả 200, sai mật khẩu trả 401.

---

## 1.4 Không trạng thái

Mỗi request tự chứng minh danh tính bằng header, server không nhớ gì. Kết quả thật ở phần 01, chain API có `SessionCreationPolicy.STATELESS`: response **không** có `Set-Cookie`. Kết quả thật ở phần 05, chain dùng Basic mà không đặt `STATELESS`: cũng không có `Set-Cookie`, và gửi lại chỉ cookie thì nhận 401. Spring Security 6 không lưu đăng nhập Basic vào session.

Vẫn nên đặt `STATELESS` cho chain API: nó bảo đảm không thành phần nào khác trong chain tạo session, ví dụ khi sau này thêm một cách đăng nhập khác.

| Chính sách | Hành vi |
|---|---|
| `IF_REQUIRED`, mặc định | Tạo session khi cần, ví dụ sau đăng nhập bằng form |
| `STATELESS` | Không tạo, không dùng session để lưu đăng nhập |
| `NEVER` | Không tạo, nhưng dùng nếu đã có |
| `ALWAYS` | Luôn tạo |

Không có session thì cũng không có cookie, nên không có rủi ro CSRF. Phần 05 giải thích.

Cái giá: mỗi request đều chạy BCrypt. Ở phần 02, một lần băm với strength 10 mất khoảng 160 ms. API gọi một trăm request mỗi giây bằng Basic sẽ dành phần lớn CPU để băm mật khẩu. Token ở module 18 giải quyết việc này: chỉ kiểm tra mật khẩu một lần khi đăng nhập.

---

## 1.5 Ưu và nhược

| Ưu | Nhược |
|---|---|
| Mọi client HTTP đều hỗ trợ | Gửi mật khẩu theo mỗi request |
| Không cần session | Mỗi request tốn một lần BCrypt |
| Dễ thử bằng `curl` | Không có cách đăng xuất, trình duyệt nhớ mật khẩu |
| | Lộ một request là lộ mật khẩu, không phải chỉ một token có hạn |

Hợp với: gọi giữa các service nội bộ, công cụ quản trị, môi trường thử. Không hợp với ứng dụng cho người dùng cuối.

---

## 1.6 Câu hỏi ôn tập

1. Header `Authorization: Basic` chứa gì?
2. Vì sao Base64 không bảo vệ mật khẩu? Điều kiện bắt buộc khi dùng Basic là gì?
3. `BasicAuthenticationFilter` làm gì khi không có header? Khi có header sai?
4. `STATELESS` khác `IF_REQUIRED` thế nào?
5. Vì sao HTTP Basic tốn CPU với API có nhiều request?
