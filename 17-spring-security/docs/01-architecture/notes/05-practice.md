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

Đặt code của phần này trong package `com.backend.springsecurity.architecture`, cấu hình dưới profile `arch`.

```text
src/main/java/com/backend/springsecurity/
└── architecture/
    ├── theory/
    │   ├── ArchSecurityConfig.java
    │   ├── AuditFilter.java
    │   └── WhoAmIController.java
    └── exercises/
        ├── Ex01...java
        └── Ex10BrokenChains.java
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `WhoAmIController.java` | Ghi chú 2 | In loại `Authentication`, tên, authority, credentials, kết quả đọc từ luồng khác |
| `ArchSecurityConfig.java` | Ghi chú 4 | Hai chain có `@Order`, chain API không trạng thái, chain web có form, mở `/error` |
| `AuditFilter.java` | Ghi chú 4 | Filter đếm số lần chạy, gắn bằng `addFilterBefore`, không bị đăng ký hai lần |

Gợi ý khi viết:

- Cho `WhoAmIController` hai đường dẫn `/api/whoami` và `/public/whoami` để so hai chain trên cùng một code.
- Viết `AuditFilter` có `@Component` trước, quan sát lỗi chạy hai lần, rồi mới sửa.

---

## 5.3 Lỗi thường gặp khi chạy

| Thông báo hoặc hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| Chain thứ hai không bao giờ chạy | Chain đầu không có `securityMatcher` | Ghi chú 4 mục 4.2 |
| Theo tài liệu, lỗi khởi động báo hai chain cùng khớp mọi request | Hai chain đều không có `securityMatcher` | Thêm `securityMatcher` cho chain đặc thù |
| API trả 302 tới `/login` | `/error` rơi vào chain web | Mở `/error` |
| Filter chạy hai lần | Bean `Filter` được Spring Boot đăng ký thêm | Ghi chú 4 mục 4.6 |
| `getAuthentication()` trả `null` trong `@Async` | ThreadLocal | Ghi chú 2 mục 2.6 |
| `getCredentials()` trả `null` | Spring xóa mật khẩu sau xác thực | Đúng hành vi |

---

## 5.4 Cách chạy

```powershell
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.profiles=arch"
```

```powershell
curl.exe -u admin:secret123 localhost:8080/api/whoami
curl.exe localhost:8080/public/whoami
curl.exe -i localhost:8080/api/whoami
```

---

## 5.5 Bài tập

1. **Ai đang gọi:** viết `WhoAmIController` và gọi khi đăng nhập, khi ẩn danh. Giải thích từng trường trong kết quả.
2. **Ba cách lấy user:** thêm ba endpoint lấy user hiện tại bằng tham số `Authentication`, `Principal` và `@AuthenticationPrincipal UserDetails`. So kết quả.
3. **Luồng khác:** đọc `Authentication` trong một `CompletableFuture.supplyAsync`. Sau đó sửa bằng `DelegatingSecurityContextExecutorService` và so sánh.
4. **Đếm filter:** bật log DEBUG và đếm số filter của chain API và chain web. Giải thích chênh lệch.
5. **Hai chain:** khai báo chain API và chain web như ghi chú 4. Kiểm tra chain API không trả `Set-Cookie`, chain web có.
6. **Đổi thứ tự:** đổi `@Order` của hai chain. Gọi lại `/api/whoami` với Basic đúng và giải thích kết quả.
7. **Lỗi /error:** bỏ `/error` khỏi chain web, gọi `/api/whoami` khi chưa đăng nhập. Đọc log DEBUG để tìm hai dòng `Securing`, rồi sửa.
8. **Filter tự viết:** viết `AuditFilter` ghi thời gian xử lý mỗi request API. Gắn trước `BasicAuthenticationFilter`.
9. **Chạy hai lần:** chứng minh `AuditFilter` chạy hai lần khi là `@Component`, rồi sửa bằng `FilterRegistrationBean`.
10. **Tìm lỗi:** đoạn cấu hình dưới đây có đúng năm lỗi. Tìm và sửa cả năm.

```java
@Configuration
public class Ex10BrokenChains {

    @Bean
    @Order(1)
    SecurityFilterChain webChain(HttpSecurity http) throws Exception {
        http.authorizeHttpRequests(a -> a.requestMatchers("/public/**").permitAll().anyRequest().authenticated())
            .formLogin(Customizer.withDefaults());
        return http.build();
    }

    @Bean
    @Order(2)
    SecurityFilterChain apiChain(HttpSecurity http, AuditFilter audit) throws Exception {
        http.securityMatcher("/api/**")
            .authorizeHttpRequests(a -> a.anyRequest().authenticated())
            .httpBasic(Customizer.withDefaults())
            .addFilterBefore(audit, BasicAuthenticationFilter.class);
        return http.build();
    }
}

@Component
class AuditFilter extends GenericFilterBean { ... }
```

Gợi ý: thứ tự chain, đường dẫn lỗi, CSRF và session của chain API, đăng ký filter.

---

## 5.6 Tự kiểm tra

Sau khi hoàn thành, bạn nên tự trả lời được mà không cần xem tài liệu:

- Vai trò của `DelegatingFilterProxy`, `FilterChainProxy`, `SecurityFilterChain`.
- `SecurityContextHolder` chứa gì, user ẩn danh trông thế nào, vì sao luồng khác mất thông tin đăng nhập.
- Luồng xác thực qua `ProviderManager` và `DaoAuthenticationProvider`, và khi nào trả 401 hay 403.
- Cách khai báo nhiều chain và thêm filter tự viết mà không bị chạy hai lần.
