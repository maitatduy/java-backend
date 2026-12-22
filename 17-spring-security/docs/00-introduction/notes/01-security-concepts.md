# 1. Khái niệm bảo mật

## Mục lục

1. [Vì sao API cần bảo mật](#11-vì-sao-api-cần-bảo-mật)
2. [Xác thực và phân quyền](#12-xác-thực-và-phân-quyền)
3. [401 và 403](#13-401-và-403)
4. [Principal, credential, authority](#14-principal-credential-authority)
5. [Các mối đe dọa chính](#15-các-mối-đe-dọa-chính)
6. [Spring Security là gì](#16-spring-security-là-gì)
7. [Bảo mật nhiều lớp](#17-bảo-mật-nhiều-lớp)
8. [Câu hỏi ôn tập](#18-câu-hỏi-ôn-tập)

---

## 1.1 Vì sao API cần bảo mật

API của module 13 cho phép bất kỳ ai tạo, sửa, xóa sản phẩm. Khi đưa lên Internet, bot sẽ tìm thấy nó trong vài giờ. Câu hỏi đầu tiên với mọi request là: **ai** đang gọi, và người đó có **được phép** làm việc này không.

---

## 1.2 Xác thực và phân quyền

| Khái niệm | Tiếng Anh | Trả lời câu hỏi | Ví dụ |
|---|---|---|---|
| Xác thực | Authentication | Bạn là ai? | Đúng tên đăng nhập và mật khẩu |
| Phân quyền | Authorization | Bạn được làm gì? | Chỉ ADMIN được xóa sản phẩm |

Xác thực luôn đến trước. Không biết bạn là ai thì không thể quyết định bạn được làm gì. Hai việc này hay bị viết tắt là **authn** và **authz**.

---

## 1.3 401 và 403

| Mã | Tên chuẩn | Ý nghĩa thật | Client nên làm gì |
|---|---|---|---|
| 401 | Unauthorized | Chưa xác thực, hoặc thông tin đăng nhập sai | Đăng nhập rồi thử lại |
| 403 | Forbidden | Đã biết bạn là ai, nhưng bạn không có quyền | Đăng nhập lại cũng vô ích |

Tên `Unauthorized` của 401 là một sai lầm lịch sử của chuẩn HTTP, ý nghĩa thật là "unauthenticated". Response 401 nên kèm header `WWW-Authenticate` cho biết cách xác thực, ví dụ `Basic realm="Realm"` hay `Bearer`.

Phân biệt đúng hai mã này giúp giao diện xử lý đúng: 401 thì chuyển tới trang đăng nhập, 403 thì báo "bạn không có quyền".

---

## 1.4 Principal, credential, authority

| Thuật ngữ | Nghĩa | Ví dụ |
|---|---|---|
| Principal | Người hoặc hệ thống đang gọi | User `alice` |
| Credential | Bằng chứng danh tính | Mật khẩu, token |
| Authority | Một quyền được cấp | `ROLE_ADMIN`, `report:read` |
| Role | Một nhóm quyền, trong Spring là authority có tiền tố `ROLE_` | `ADMIN` |

Spring Security gom cả ba thứ đầu vào một đối tượng `Authentication`. Phần 01 trình bày chi tiết.

---

## 1.5 Các mối đe dọa chính

| Mối đe dọa | Ví dụ | Phần xử lý |
|---|---|---|
| Không xác thực | Ai cũng gọi được `DELETE /products/1` | 00, 03 |
| Phân quyền hỏng | User A đọc được đơn hàng của user B bằng cách đổi id | 04 |
| Mật khẩu yếu khi lưu | Lưu mật khẩu dạng chữ thường, lộ cơ sở dữ liệu là lộ hết | 02 |
| Dò mật khẩu | Bot thử hàng triệu mật khẩu | 02 |
| CSRF | Trang độc hại gửi request kèm cookie đăng nhập của nạn nhân | 05 |
| Lộ thông tin | Thông báo lỗi tiết lộ tài khoản có tồn tại không | 02, 03 |

Trong danh sách OWASP Top 10 năm 2021, "Broken Access Control", tức phân quyền hỏng, đứng hạng nhất. Nó là lỗi của chính code ứng dụng, không thư viện nào sửa hộ được.

---

## 1.6 Spring Security là gì

Spring Security là framework bảo mật chuẩn của hệ sinh thái Spring, cung cấp:

- Xác thực: form đăng nhập, HTTP Basic, token JWT ở module 18, OAuth2 ở module 19.
- Phân quyền theo URL và theo method.
- Chống tấn công: CSRF, session fixation, header bảo mật.
- Tích hợp với Spring MVC, Spring Boot và công cụ test.

Nó hoạt động bằng một chuỗi **filter servlet** đứng trước mọi controller. Request bị từ chối ở filter thì không bao giờ tới được controller.

---

## 1.7 Bảo mật nhiều lớp

Không có một lớp nào đủ:

| Lớp | Ví dụ |
|---|---|
| Mạng | HTTPS, tường lửa, chỉ mở cổng cần thiết |
| Filter | Xác thực, phân quyền theo URL |
| Method | `@PreAuthorize` trên service |
| Dữ liệu | Truy vấn luôn lọc theo chủ sở hữu |
| Vận hành | Log đăng nhập thất bại, cảnh báo bất thường |

Nếu một lớp có lỗi cấu hình, lớp khác vẫn chặn được.

---

## 1.8 Câu hỏi ôn tập

1. Xác thực và phân quyền khác nhau thế nào? Cái nào đến trước?
2. Khi nào trả 401, khi nào trả 403? Header nào nên đi kèm 401?
3. Principal, credential, authority, role là gì?
4. Vì sao phân quyền hỏng đứng đầu OWASP Top 10?
5. Spring Security chặn request ở đâu so với controller?
