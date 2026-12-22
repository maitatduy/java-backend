# 3. DelegatingPasswordEncoder

## Mục lục

1. [Vấn đề đổi thuật toán](#31-vấn-đề-đổi-thuật-toán)
2. [Tiền tố trong bản băm](#32-tiền-tố-trong-bản-băm)
3. [Encoder mặc định](#33-encoder-mặc-định)
4. [Lỗi thiếu tiền tố](#34-lỗi-thiếu-tiền-tố)
5. [Khai báo PasswordEncoder riêng](#35-khai-báo-passwordencoder-riêng)
6. [Nâng cấp bản băm cũ](#36-nâng-cấp-bản-băm-cũ)
7. [Câu hỏi ôn tập](#37-câu-hỏi-ôn-tập)

---

## 3.1 Vấn đề đổi thuật toán

Một hệ thống lưu mật khẩu bằng SHA-256 từ năm 2015 muốn chuyển sang BCrypt. Không thể băm lại vì không có mật khẩu gốc. Phải giữ cả hai thuật toán: user cũ đăng nhập bằng SHA-256, user mới bằng BCrypt.

`DelegatingPasswordEncoder` giải quyết việc đó bằng cách ghi tên thuật toán vào chính bản băm.

---

## 3.2 Tiền tố trong bản băm

```java
PasswordEncoder enc = PasswordEncoderFactories.createDelegatingPasswordEncoder();
enc.encode("matkhau1");
```

Kết quả thật:

```text
{bcrypt}$2a$10$NmI5RbFAqGEH4az4cspufOCBm9xR9CE1KFmqa/oLMygDHVPn/j.vO
```

| Tiền tố | Thuật toán |
|---|---|
| `{bcrypt}` | BCrypt |
| `{argon2@SpringSecurity_v5_8}` | Argon2 |
| `{pbkdf2@SpringSecurity_v5_8}` | PBKDF2 |
| `{noop}` | Không băm |

Khi so mật khẩu, nó đọc tiền tố để chọn đúng encoder. Băm mới luôn dùng BCrypt.

---

## 3.3 Encoder mặc định

Khi bạn **không** khai báo bean `PasswordEncoder`, Spring Security dùng `DelegatingPasswordEncoder`. Kết quả thật:

| User | Mật khẩu lưu | Đăng nhập đúng |
|---|---|---|
| `alice` | `{bcrypt}$2a$10$...` | 200 |
| `bob` | `{noop}matkhau1` | 200 |
| `carol` | `$2a$10$...` không có tiền tố | **500** |

---

## 3.4 Lỗi thiếu tiền tố

Kết quả thật, log khi `carol` đăng nhập:

```text
java.lang.IllegalArgumentException: Given that there is no default password encoder configured,
each password must have a password encoding prefix. Please either prefix this password with '{noop}'
or set a default password encoder in `DelegatingPasswordEncoder`.
```

Client nhận **500**, không phải 401. Lỗi hay gặp khi:

- Bản băm được tạo bằng `new BCryptPasswordEncoder()` rồi lưu thẳng vào cơ sở dữ liệu.
- Dữ liệu chuyển từ hệ thống cũ không có tiền tố.

Ba cách sửa:

| Cách | Khi nào |
|---|---|
| Thêm `{bcrypt}` vào đầu các bản băm cũ bằng một câu `UPDATE` | Mọi bản băm đều là BCrypt |
| Khai báo bean `BCryptPasswordEncoder` | Chỉ dùng một thuật toán, ghi chú 3.5 |
| Đặt encoder mặc định cho bản băm không tiền tố | Theo tài liệu, `setDefaultPasswordEncoderForMatches` |

---

## 3.5 Khai báo PasswordEncoder riêng

```java
@Bean
PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder(12);
}
```

Theo tài liệu, khi có bean này `DaoAuthenticationProvider` dùng nó thay cho `DelegatingPasswordEncoder`. Bản băm không cần, và **không được** có, tiền tố.

Dùng chính bean này ở mọi nơi tạo mật khẩu, ví dụ endpoint đăng ký:

```java
String hash = passwordEncoder.encode(request.password());
```

Đừng tạo `new BCryptPasswordEncoder()` rải rác trong code: đổi strength hay thuật toán sẽ phải sửa nhiều nơi, và dễ lệch với encoder dùng khi đăng nhập.

| Lựa chọn | Ưu | Nhược |
|---|---|---|
| Delegating mặc định | Đổi thuật toán sau này dễ | Bản băm phải có tiền tố |
| Bean BCrypt | Đơn giản | Đổi thuật toán sau này phải chuyển dữ liệu |

Dự án mới nên dùng Delegating.

---

## 3.6 Nâng cấp bản băm cũ

Theo tài liệu Spring Security, nếu `UserDetailsService` của bạn cài đặt thêm `UserDetailsPasswordService`, sau mỗi lần đăng nhập thành công với bản băm cũ, Spring gọi:

```java
UserDetails updatePassword(UserDetails user, String newEncodedPassword);
```

với bản băm mới bằng thuật toán hiện tại. Bạn lưu nó vào cơ sở dữ liệu. Sau một thời gian, phần lớn user đã được chuyển sang thuật toán mới mà không ai phải đổi mật khẩu.

Đây cũng là cách tăng strength của BCrypt cho user cũ.

---

## 3.7 Câu hỏi ôn tập

1. Vì sao không thể băm lại mật khẩu khi đổi thuật toán?
2. `{bcrypt}` trong bản băm dùng để làm gì?
3. Không khai báo `PasswordEncoder` thì Spring dùng encoder nào?
4. Bản băm không có tiền tố gây lỗi gì? Client nhận mã nào?
5. Vì sao nên dùng một bean `PasswordEncoder` duy nhất?
6. `UserDetailsPasswordService` giúp nâng cấp bản băm thế nào?
