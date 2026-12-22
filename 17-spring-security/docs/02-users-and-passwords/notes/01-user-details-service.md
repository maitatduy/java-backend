# 1. UserDetailsService

## Mục lục

1. [UserDetails](#11-userdetails)
2. [User trong bộ nhớ](#12-user-trong-bộ-nhớ)
3. [Tự viết UserDetailsService](#13-tự-viết-userdetailsservice)
4. [Cờ trạng thái tài khoản](#14-cờ-trạng-thái-tài-khoản)
5. [Entity của bạn và UserDetails](#15-entity-của-bạn-và-userdetails)
6. [Câu hỏi ôn tập](#16-câu-hỏi-ôn-tập)

---

## 1.1 UserDetails

`DaoAuthenticationProvider` của phần 01 không biết user của bạn lưu ở đâu. Nó chỉ hỏi một bean:

```java
public interface UserDetailsService {
    UserDetails loadUserByUsername(String username) throws UsernameNotFoundException;
}
```

`UserDetails` là thông tin tối thiểu Spring cần:

| Method | Ý nghĩa |
|---|---|
| `getUsername()` | Tên đăng nhập |
| `getPassword()` | Mật khẩu **đã băm** |
| `getAuthorities()` | Danh sách quyền |
| `isEnabled()` | Tài khoản đang hoạt động |
| `isAccountNonLocked()` | Không bị khóa |
| `isAccountNonExpired()` | Tài khoản chưa hết hạn |
| `isCredentialsNonExpired()` | Mật khẩu chưa hết hạn |

Spring có sẵn lớp `User` cài đặt interface này, tạo bằng builder.

---

## 1.2 User trong bộ nhớ

```java
@Bean
UserDetailsService users() {
    return new InMemoryUserDetailsManager(
            User.withUsername("alice").password("{noop}matkhau1").roles("USER").build(),
            User.withUsername("admin").password("{noop}p").roles("ADMIN").build());
}
```

Khi có bean `UserDetailsService`, Spring Boot không tạo user mặc định nữa.

| Method của builder | Kết quả |
|---|---|
| `roles("USER")` | Authority `ROLE_USER` |
| `authorities("ROLE_MANAGER", "report:read")` | Đúng các authority đã ghi |

Gọi cả `roles` và `authorities` thì cái gọi sau ghi đè cái trước. Kết quả thật: `roles("USER").authorities("report:read")` cho `[report:read]`, đảo thứ tự cho `[ROLE_USER]`. Phần 04 nói thêm về role và authority.

`{noop}` nghĩa là mật khẩu không băm, chỉ dùng cho thử nghiệm. Ghi chú 3 giải thích tiền tố này.

---

## 1.3 Tự viết UserDetailsService

Thực tế user nằm trong cơ sở dữ liệu. Ví dụ dưới đây dùng một `Map` thay cho bảng, module 15 thay bằng repository JPA:

```java
@Bean
UserDetailsService users() {
    Map<String, UserDetails> db = new HashMap<>();
    db.put("alice", User.withUsername("alice").password(bcrypt).roles("USER").build());
    db.put("dave",  User.withUsername("dave").password(bcrypt).roles("USER").disabled(true).build());
    db.put("eve",   User.withUsername("eve").password(bcrypt).roles("USER").accountLocked(true).build());
    return username -> {
        UserDetails u = db.get(username);
        if (u == null) throw new UsernameNotFoundException("không có " + username);
        return User.withUserDetails(u).build();
    };
}
```

Ba quy tắc:

- Không tìm thấy thì ném `UsernameNotFoundException`, **không** trả `null`.
- Trả một đối tượng **mới** mỗi lần. Spring xóa mật khẩu khỏi đối tượng sau khi xác thực. Kết quả thật khi trả lại cùng một đối tượng: lần đăng nhập đầu thành công, lần thứ hai nhận `BadCredentialsException` với log `Empty encoded password`, vì mật khẩu trong đối tượng đã thành `null`.
- Không kiểm tra mật khẩu ở đây. Việc đó của `PasswordEncoder`.

---

## 1.4 Cờ trạng thái tài khoản

Kết quả thật, đăng nhập đúng mật khẩu:

| User | Cờ | Kết quả | Ngoại lệ trong sự kiện |
|---|---|---|---|
| `alice` | Bình thường | 200 | Không có, sự kiện thành công |
| `dave` | `disabled(true)` | 401 | `DisabledException: User is disabled` |
| `eve` | `accountLocked(true)` | 401 | `LockedException: User account is locked` |
| `nobody` | Không tồn tại | 401 | `BadCredentialsException: Bad credentials` |

| Cờ | Dùng khi |
|---|---|
| `disabled` | Chưa xác nhận email, admin vô hiệu hóa |
| `accountLocked` | Sai mật khẩu quá nhiều lần, ghi chú 4 |
| `accountExpired` | Tài khoản dùng thử hết hạn |
| `credentialsExpired` | Bắt buộc đổi mật khẩu định kỳ |

Client chỉ thấy 401 giống nhau. Ngoại lệ cụ thể chỉ nằm ở phía server. Ghi chú 4 cho thấy khi nào điều đó không còn đúng.

---

## 1.5 Entity của bạn và UserDetails

Có hai cách nối entity `AppUser` của bạn với Spring:

| Cách | Ưu | Nhược |
|---|---|---|
| `AppUser implements UserDetails` | Ít code | Entity phụ thuộc Spring Security |
| `UserDetailsService` chuyển `AppUser` thành `User` | Entity sạch | Thêm một bước chuyển đổi |

Cách thứ hai được khuyến nghị. Nếu cần thêm thông tin như id hay email trong `Authentication`, tạo lớp riêng kế thừa `User`.

Theo tài liệu, `JdbcUserDetailsManager` của Spring đọc thẳng từ bảng `users` và `authorities` theo một cấu trúc có sẵn, hợp với ví dụ nhỏ.

---

## 1.6 Câu hỏi ôn tập

1. `UserDetailsService` có mấy method? Trả về gì?
2. Kể bảy method của `UserDetails`.
3. Không tìm thấy user thì nên làm gì?
4. `roles("USER")` và `authorities("USER")` khác nhau thế nào?
5. Kể bốn cờ trạng thái tài khoản và ví dụ khi dùng từng cờ.
6. Vì sao nên tách entity user khỏi `UserDetails`?
