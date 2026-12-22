# 4. Sự kiện và tấn công

## Mục lục

1. [Sự kiện đăng nhập](#41-sự-kiện-đăng-nhập)
2. [Dò tài khoản](#42-dò-tài-khoản)
3. [Tài khoản vô hiệu bị lộ](#43-tài-khoản-vô-hiệu-bị-lộ)
4. [Dò mật khẩu](#44-dò-mật-khẩu)
5. [Khóa tài khoản và giới hạn tốc độ](#45-khóa-tài-khoản-và-giới-hạn-tốc-độ)
6. [Chính sách mật khẩu](#46-chính-sách-mật-khẩu)
7. [Câu hỏi ôn tập](#47-câu-hỏi-ôn-tập)

---

## 4.1 Sự kiện đăng nhập

Spring Security phát sự kiện sau mỗi lần xác thực. Lắng nghe bằng `@EventListener`:

```java
@EventListener
void ok(AuthenticationSuccessEvent e) {
    log.warn("EVENT success " + e.getAuthentication().getName());
}

@EventListener
void fail(AbstractAuthenticationFailureEvent e) {
    log.warn("EVENT fail " + e.getAuthentication().getName() + " "
            + e.getException().getClass().getSimpleName() + ": " + e.getException().getMessage());
}
```

Kết quả thật:

```text
EVENT success alice
EVENT success bob
EVENT fail dave DisabledException: User is disabled
EVENT fail eve LockedException: User account is locked
EVENT fail nobody BadCredentialsException: Bad credentials
EVENT fail alice BadCredentialsException: Bad credentials
```

Dùng sự kiện để ghi nhật ký kiểm toán, đếm số lần sai, gửi cảnh báo, thay vì sửa filter.

---

## 4.2 Dò tài khoản

Kẻ tấn công thử đăng nhập với nhiều email để biết email nào có tài khoản, rồi tập trung dò mật khẩu những tài khoản đó.

Kết quả thật ở dòng `nobody` phía trên: user **không tồn tại** cũng cho `BadCredentialsException`, giống hệt sai mật khẩu. `UserDetailsService` ném `UsernameNotFoundException`, nhưng `DaoAuthenticationProvider` đổi nó thành `BadCredentialsException`. Theo tài liệu, đó là thiết lập `hideUserNotFoundExceptions`, mặc định bật.

Theo tài liệu, provider còn băm một mật khẩu giả khi user không tồn tại, để thời gian phản hồi hai trường hợp xấp xỉ nhau.

Những nơi khác vẫn có thể làm lộ:

| Chỗ hở | Cách đúng |
|---|---|
| Đăng ký báo "email đã tồn tại" | Luôn báo "đã gửi email xác nhận" |
| Quên mật khẩu báo "email không tồn tại" | Luôn báo "nếu email tồn tại, bạn sẽ nhận được thư" |
| Thông báo lỗi khác nhau khi đăng nhập | Cùng một thông báo cho mọi lỗi |

---

## 4.3 Tài khoản vô hiệu bị lộ

Phần 03 viết endpoint đăng nhập JSON trả về tên ngoại lệ. Kết quả thật:

```text
> POST /auth/login {"username":"dave","password":"sai"}
{"error":"DisabledException"}   [401]

> POST /auth/login {"username":"nobody","password":"sai"}
{"error":"BadCredentialsException"}   [401]
```

`dave` bị vô hiệu, mật khẩu **sai**, nhưng vẫn nhận `DisabledException`. `DaoAuthenticationProvider` kiểm tra trạng thái tài khoản **trước** khi so mật khẩu. Kẻ tấn công không cần mật khẩu đúng vẫn biết `dave` tồn tại.

Bài học: không bao giờ đưa tên ngoại lệ hay thông báo của nó ra response. Mọi lỗi xác thực trả cùng một nội dung, chỉ ghi chi tiết vào log.

---

## 4.4 Dò mật khẩu

| Kiểu | Cách làm | Phòng chống |
|---|---|---|
| Vét cạn | Thử mọi tổ hợp cho một tài khoản | Khóa tạm, giới hạn tốc độ |
| Từ điển | Thử mật khẩu phổ biến | Cấm mật khẩu phổ biến khi đăng ký |
| Rải mật khẩu | Thử vài mật khẩu phổ biến cho rất nhiều tài khoản | Giới hạn theo địa chỉ IP, phát hiện bất thường |
| Nhồi thông tin lộ | Dùng cặp email và mật khẩu lộ từ trang khác | Xác thực hai lớp, kiểm tra mật khẩu đã lộ |

BCrypt làm mỗi lần thử ở phía kẻ tấn công chậm, nhưng chỉ khi họ đã có bản băm. Thử trực tiếp qua API thì BCrypt làm **máy chủ của bạn** chậm. Phải chặn ở tầng request.

---

## 4.5 Khóa tài khoản và giới hạn tốc độ

Một thiết kế đơn giản dùng sự kiện ở mục 4.1:

```java
@EventListener
void onFail(AuthenticationFailureBadCredentialsEvent e) {
    attempts.increment(e.getAuthentication().getName());   // đếm trong bảng hoặc Redis
}

@EventListener
void onSuccess(AuthenticationSuccessEvent e) {
    attempts.reset(e.getAuthentication().getName());
}
```

`UserDetailsService` trả `accountLocked(true)` khi số lần sai vượt ngưỡng trong một khoảng thời gian. Kết quả thật ở ghi chú 1: tài khoản bị khóa nhận `LockedException`.

| Cân nhắc | Lý do |
|---|---|
| Khóa có thời hạn, ví dụ 15 phút | Khóa vĩnh viễn cho phép kẻ xấu khóa tài khoản người khác |
| Giới hạn theo IP song song với theo tài khoản | Chặn kiểu rải mật khẩu |
| Không báo "tài khoản đã bị khóa" cho người chưa chứng minh được danh tính | Tránh lộ như mục 4.3 |

Giới hạn tốc độ thường đặt ở API gateway hoặc reverse proxy, module 26.

---

## 4.6 Chính sách mật khẩu

Theo hướng dẫn NIST SP 800-63B:

- Tối thiểu 8 ký tự, cho phép ít nhất 64 ký tự.
- Không bắt buộc trộn chữ hoa, số, ký tự đặc biệt.
- Không bắt đổi mật khẩu định kỳ nếu không có dấu hiệu lộ.
- Kiểm tra mật khẩu mới với danh sách mật khẩu phổ biến hoặc đã lộ.

Ràng buộc độ dài kiểm tra bằng Bean Validation của module 13. Nhớ giới hạn 72 byte của BCrypt.

---

## 4.7 Câu hỏi ôn tập

1. Lắng nghe sự kiện đăng nhập thành công và thất bại thế nào? Dùng để làm gì?
2. User không tồn tại nhận ngoại lệ gì? Vì sao?
3. Vì sao tài khoản vô hiệu với mật khẩu sai vẫn bị lộ? Cách tránh?
4. Kể bốn kiểu dò mật khẩu và cách phòng chống.
5. Vì sao khóa tài khoản phải có thời hạn?
6. Theo NIST, chính sách mật khẩu nên thế nào?
