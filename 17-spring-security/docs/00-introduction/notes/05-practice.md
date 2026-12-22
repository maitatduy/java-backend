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

Cả module 17 dùng **một** ứng dụng Spring Boot trong thư mục `17-spring-security`, lớp main ở package gốc `com.backend.springsecurity`. Mỗi phần là một package con, chia hai package `theory` và `exercises`.

Vì một ứng dụng chỉ nên có một bộ cấu hình bảo mật đang chạy, mỗi phần đặt cấu hình của mình dưới một **profile** riêng, ví dụ `@Profile("intro")`, và chạy với `--spring.profiles.active=intro`.

```text
17-spring-security/
├── pom.xml
└── src/main/
    ├── java/com/backend/springsecurity/
    │   ├── SecurityLabApplication.java
    │   └── introduction/
    │       ├── theory/
    │       │   ├── HelloController.java
    │       │   └── IntroSecurityConfig.java
    │       └── exercises/
    │           ├── Ex01...java
    │           └── Ex10BrokenIntroConfig.java
    └── resources/
        └── application.properties
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `HelloController.java` | Ghi chú 2 | `GET /hello`, `GET /public/ping`, `GET /me` nhận `Authentication`, `POST /echo` |
| `IntroSecurityConfig.java` | Ghi chú 3, 4 | Bean `SecurityFilterChain` mở `/public/**` và `/error`, HTTP Basic, CSRF tắt |
| `application.properties` | Ghi chú 3 | `spring.security.user.*`, log DEBUG của Spring Security |

Gợi ý khi viết:

- Viết `HelloController` trước, chạy với cấu hình mặc định để thấy mọi thứ bị khóa, rồi mới thêm `IntroSecurityConfig`.
- Mỗi lần đổi cấu hình, gọi lại đủ bốn endpoint bằng `curl` và ghi lại mã trạng thái.

---

## 5.3 Lỗi thường gặp khi chạy

| Thông báo hoặc hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| Mọi endpoint trả 401 ngay sau khi thêm starter | Đúng hành vi mặc định | Ghi chú 2, 3 |
| Không thấy `Using generated security password` | Đã có user khai báo, hoặc có thư viện resource server | Ghi chú 2 mục 2.7 |
| Trình duyệt chuyển tới `/login` còn `curl` nhận 401 | Phản hồi theo header `Accept` | Ghi chú 2 |
| `POST` đúng mật khẩu vẫn 401 | CSRF chặn trước, `/error` bị khóa | Ghi chú 4 |
| API trả 302 tới `/login` | `/error` rơi vào chain có form đăng nhập | Mở `/error` |
| `cannot find symbol WebSecurityConfigurerAdapter` | Lớp đã bị xóa từ Spring Security 6 | Ghi chú 3 mục 3.6 |
| `Can't configure mvcMatchers after anyRequest` | `anyRequest` không đứng cuối | Phần 04 |

---

## 5.4 Cách chạy

```powershell
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.profiles=intro"
```

Gọi thử:

```powershell
curl.exe -i localhost:8080/hello
curl.exe -i -H "Accept: text/html" localhost:8080/hello
curl.exe -u admin:secret123 localhost:8080/me
curl.exe -i -u admin:secret123 -X POST localhost:8080/echo -H "Content-Type: text/plain" -d abc
```

---

## 5.5 Bài tập

1. **Mặc định:** thêm `spring-boot-starter-security` vào một ứng dụng có sẵn. Ghi lại mã trạng thái của mọi endpoint khi chưa đăng nhập, khi dùng `curl` và khi dùng trình duyệt.
2. **User mặc định:** đăng nhập bằng mật khẩu trong log. Gọi `/me` và giải thích vì sao danh sách authority rỗng.
3. **Header:** liệt kê mọi header bảo mật trong một response và giải thích từng cái.
4. **Thuộc tính:** khai báo user `admin` với role `ADMIN` qua thuộc tính. Xác nhận log không còn mật khẩu sinh tự động và `/me` trả `ROLE_ADMIN`.
5. **Chain đầu tiên:** viết `IntroSecurityConfig` mở `/public/**`. Kiểm tra `/public/ping` trả 200 khi chưa đăng nhập, `/hello` vẫn 401.
6. **Danh sách filter:** bật log DEBUG, tìm dòng `Will secure any request with filters`. So danh sách khi có và không có `formLogin`, `httpBasic`, `csrf`.
7. **CSRF và /error:** dùng cấu hình mặc định, gửi `POST /echo` đúng mật khẩu. Đọc log DEBUG và viết lại chuỗi sự kiện bằng lời của bạn.
8. **Mở /error:** trong chain của bạn, bỏ `/error` khỏi `permitAll` rồi gửi một request gây lỗi 404 khi đã đăng nhập và một request sai mật khẩu. Ghi lại khác biệt, rồi mở lại `/error`.
9. **Chuyển cấu hình cũ:** viết lại đoạn cấu hình kiểu `WebSecurityConfigurerAdapter` ở ghi chú 3 mục 3.6 theo cách mới.
10. **Tìm lỗi:** đoạn cấu hình dưới đây có đúng năm lỗi. Tìm và sửa cả năm.

```java
@Configuration
public class Ex10BrokenIntroConfig extends WebSecurityConfigurerAdapter {

    @Bean
    SecurityFilterChain chain(HttpSecurity http) throws Exception {
        http.authorizeHttpRequests(a -> a
                .anyRequest().authenticated()
                .requestMatchers("/public/**").permitAll())
            .httpBasic(Customizer.withDefaults());
        return http.build();
    }
}
```

```properties
spring.security.user.name=admin
spring.security.user.password=123
```

Gợi ý: lớp cha, thứ tự quy tắc, đường dẫn lỗi, `POST` của API dùng HTTP Basic, mật khẩu nằm trong file cấu hình dùng cho môi trường thật.

---

## 5.6 Tự kiểm tra

Sau khi hoàn thành, bạn nên tự trả lời được mà không cần xem tài liệu:

- Xác thực, phân quyền, 401 và 403 khác nhau thế nào.
- Spring Boot làm gì khi chỉ thêm starter security.
- Cách khai báo bean `SecurityFilterChain` và đọc từng dòng của nó.
- Thứ tự các filter chính và vì sao thứ tự quan trọng.
- Cách dùng log DEBUG để tìm filter đã từ chối một request.
