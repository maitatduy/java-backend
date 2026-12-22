# 5. Thực hành

## Mục lục

1. [Cấu trúc code gợi ý](#51-cấu-trúc-code-gợi-ý)
2. [Nội dung từng file](#52-nội-dung-từng-file)
3. [Lỗi thường gặp khi chạy](#53-lỗi-thường-gặp-khi-chạy)
4. [Cách chạy](#54-cách-chạy)
5. [Bài tập](#55-bài-tập)
6. [Tự kiểm tra](#56-tự-kiểm-tra)

---

## 5.1 Cấu trúc code gợi ý

Đặt code của phần này trong package `com.backend.springsecurity.users`, cấu hình dưới profile `users`.

```text
src/main/java/com/backend/springsecurity/
└── users/
    ├── theory/
    │   ├── UsersSecurityConfig.java
    │   ├── AppUser.java
    │   ├── AppUserStore.java
    │   ├── AppUserDetailsService.java
    │   ├── AuthEventsListener.java
    │   └── HashController.java
    └── exercises/
        ├── Ex01...java
        └── Ex10BrokenUserService.java
```

Quy tắc đặt tên:

- `AppUser` là dữ liệu của bạn, không cài đặt `UserDetails`.
- `AppUserStore` giả lập bảng user, module 15 thay bằng repository.
- `AppUserDetailsService` là nơi duy nhất chuyển `AppUser` thành `UserDetails`.

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `AppUser.java` | Ghi chú 1 | Record với tên, bản băm, danh sách role, cờ `enabled`, `locked` |
| `AppUserStore.java` | Ghi chú 1, 3 | `Map` user, bản băm tạo bằng bean `PasswordEncoder` |
| `AppUserDetailsService.java` | Ghi chú 1 | Ném `UsernameNotFoundException`, trả đối tượng mới |
| `AuthEventsListener.java` | Ghi chú 4 | Ghi log thành công, thất bại, đếm số lần sai |
| `HashController.java` | Ghi chú 2 | Băm hai lần, `matches`, đo thời gian theo strength |

---

## 5.3 Lỗi thường gặp khi chạy

| Thông báo hoặc hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `each password must have a password encoding prefix`, ở bản cũ là `There is no PasswordEncoder mapped for the id "null"` | Bản băm thiếu tiền tố | Ghi chú 3 |
| Đăng nhập đúng nhưng nhận 500 | Như trên | Như trên |
| `Encoded password does not look like BCrypt` trong log | Bean BCrypt nhưng bản băm có tiền tố hoặc là chữ thường | Thống nhất một cách lưu |
| Lần đăng nhập thứ hai sai dù mật khẩu đúng | Trả lại cùng một đối tượng `UserDetails` đã bị xóa mật khẩu | Trả đối tượng mới |
| `NullPointerException` trong `DaoAuthenticationProvider` | `loadUserByUsername` trả `null` | Ném `UsernameNotFoundException` |
| Đăng nhập rất chậm | Strength quá cao | Ghi chú 2 mục 2.5 |

---

## 5.4 Cách chạy

```powershell
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.profiles=users"
```

```powershell
curl.exe "localhost:8080/public/hash?raw=matkhau1"
curl.exe -u alice:matkhau1 localhost:8080/me
curl.exe -u dave:matkhau1 localhost:8080/me
curl.exe -u nobody:sai localhost:8080/me
```

Xem log để thấy các dòng `EVENT`.

---

## 5.5 Bài tập

1. **Bộ nhớ:** khai báo `InMemoryUserDetailsManager` với ba user có role khác nhau. Gọi `/me` bằng từng user.
2. **Tự viết:** viết `AppUser`, `AppUserStore`, `AppUserDetailsService`. Thử đăng nhập với user không tồn tại và giải thích kết quả.
3. **Cờ trạng thái:** thêm một user bị vô hiệu và một user bị khóa. Ghi lại mã trạng thái và ngoại lệ trong log cho từng người.
4. **Muối:** băm cùng một mật khẩu năm lần, chỉ ra phần muối trong mỗi bản băm, rồi kiểm tra `matches` với cả năm.
5. **Strength:** đo thời gian băm với strength 8, 10, 12, 14 trên máy bạn. Chọn strength phù hợp và giải thích.
6. **Tiền tố:** lưu một user với bản băm BCrypt thiếu `{bcrypt}`. Quan sát lỗi, rồi sửa bằng hai cách khác nhau.
7. **Một encoder:** khai báo bean `PasswordEncoder` và dùng nó trong `AppUserStore` để tạo mọi bản băm. Bỏ hết `new BCryptPasswordEncoder()` khác.
8. **Sự kiện:** viết `AuthEventsListener` ghi log mọi lần đăng nhập. Gửi năm request khác nhau và đối chiếu log.
9. **Khóa tạm:** đếm số lần sai liên tiếp. Sau ba lần sai trong năm phút, `AppUserDetailsService` trả tài khoản bị khóa. Đăng nhập đúng thì xóa bộ đếm.
10. **Tìm lỗi:** đoạn code dưới đây có đúng năm lỗi. Tìm và sửa cả năm.

```java
@Service
public class Ex10BrokenUserService implements UserDetailsService {
    private final Map<String, UserDetails> db = new HashMap<>();

    public Ex10BrokenUserService() {
        String hash = DigestUtils.md5DigestAsHex("matkhau1".getBytes());
        db.put("alice", User.withUsername("alice").password(hash).roles("USER").build());
    }

    @Override
    public UserDetails loadUserByUsername(String username) {
        UserDetails u = db.get(username);
        if (u == null) return null;
        if (u.getUsername().equals("alice") && !u.isEnabled()) {
            throw new DisabledException("Tài khoản alice đã bị vô hiệu");
        }
        return u;
    }
}
```

Gợi ý: thuật toán băm, tiền tố, user không tồn tại, đối tượng trả về, thông báo làm lộ thông tin.

---

## 5.6 Tự kiểm tra

Sau khi hoàn thành, bạn nên tự trả lời được mà không cần xem tài liệu:

- `UserDetailsService` và `UserDetails` gồm những gì, viết một cài đặt đúng thế nào.
- Vì sao băm mật khẩu bằng BCrypt, muối nằm ở đâu, chọn strength ra sao.
- `DelegatingPasswordEncoder` và tiền tố, lỗi thiếu tiền tố, cách nâng cấp bản băm cũ.
- Cách dùng sự kiện đăng nhập, cách tránh lộ thông tin tài khoản, cách chống dò mật khẩu.
