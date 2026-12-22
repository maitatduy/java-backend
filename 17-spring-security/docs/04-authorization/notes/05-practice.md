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

Đặt code của phần này trong package `com.backend.springsecurity.authz`, cấu hình dưới profile `authz`.

```text
src/main/java/com/backend/springsecurity/
└── authz/
    ├── theory/
    │   ├── AuthzSecurityConfig.java
    │   ├── Order.java
    │   ├── OrderService.java
    │   ├── OrderAccess.java
    │   ├── AuthzController.java
    │   └── SecurityExceptionAdvice.java
    └── exercises/
        ├── Ex01...java
        └── Ex10BrokenOrderController.java
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `AuthzSecurityConfig.java` | Ghi chú 1, 2 | Quy tắc URL theo phương thức, cụ thể trước chung sau, `anyRequest` cuối, `@EnableMethodSecurity`, bốn user |
| `OrderService.java` | Ghi chú 3, 4 | `@PreAuthorize` với tham số, `@PostAuthorize`, truy vấn lọc theo chủ sở hữu |
| `OrderAccess.java` | Ghi chú 3 | Bean quyết định quyền, gọi từ `@PreAuthorize("@orderAccess...")` |
| `AuthzController.java` | Ghi chú 4 | Lấy user từ `Authentication`, không từ thân request |
| `SecurityExceptionAdvice.java` | Ghi chú 4 | Handler riêng cho `AccessDeniedException` trước handler chung |

---

## 5.3 Lỗi thường gặp khi chạy

| Thông báo hoặc hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `Can't configure mvcMatchers after anyRequest` | `anyRequest` không đứng cuối | Ghi chú 1 mục 1.4 |
| User thường vào được trang admin | Quy tắc chung đứng trước quy tắc cụ thể | Ghi chú 1 mục 1.2 |
| Admin nhận 403 | `hasAuthority("ADMIN")` với user tạo bằng `roles` | Ghi chú 2 |
| `@PreAuthorize` không có tác dụng | Thiếu `@EnableMethodSecurity`, hoặc gọi nội bộ | Ghi chú 3 |
| Lỗi phân quyền trả 500 | Advice bắt `Exception` | Ghi chú 4 mục 4.3 |
| `Failed to evaluate expression` | Gọi method có biểu thức dùng `authentication` khi không có user, hoặc sai tên tham số | Ghi chú 3 mục 3.6 |
| `#owner` luôn là `null` | Theo tài liệu, thiếu cờ biên dịch `-parameters` nên không đọc được tên tham số | Spring Boot parent đã bật sẵn, kiểm tra cấu hình build |

---

## 5.4 Cách chạy

```powershell
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.profiles=authz"
```

```powershell
curl.exe -s -o NUL -w "%{http_code}" -X DELETE -u alice:p localhost:8080/z/products/1
curl.exe -u alice:p localhost:8080/z/orders/2
curl.exe -u admin:p localhost:8080/z/orders/2
```

Lập bảng mã trạng thái cho mọi cặp endpoint và user, rồi so với thiết kế.

---

## 5.5 Bài tập

1. **Bảng quyền:** trước khi viết code, lập bảng endpoint nào user nào được gọi. Sau khi viết, gọi đủ mọi ô bằng `curl` và đánh dấu ô sai.
2. **Thứ tự:** cố ý đặt `/z/**` trước `/z/admin/**`. Chứng minh `alice` vào được trang admin, rồi sửa.
3. **anyRequest:** đặt `anyRequest` ở đầu, ghi lại lỗi khởi động. Sau đó đổi `anyRequest().permitAll()` thành `denyAll()` và thêm một endpoint mới để thấy khác biệt.
4. **Tiền tố:** tạo user bằng `authorities("ADMIN")` và kiểm tra bằng `hasRole("ADMIN")`. Giải thích kết quả và sửa theo hai cách.
5. **Quyền chi tiết:** thay các role bằng quyền `product:read`, `product:write`, `product:delete`. Gán quyền cho ba role và chỉ kiểm tra quyền trong code.
6. **Chủ sở hữu:** viết `GET /orders/{id}` sao cho user chỉ đọc được đơn của mình, admin đọc được mọi đơn. Làm bằng `@PostAuthorize`, rồi bằng truy vấn lọc theo chủ sở hữu trả 404.
7. **Gọi nội bộ:** tái hiện lỗi `@PreAuthorize` bị bỏ qua khi gọi trong cùng lớp, rồi sửa bằng cách tách bean.
8. **Advice:** thêm advice bắt `Exception` và chứng minh lỗi `@PreAuthorize` thành 500. Thêm handler cho `AccessDeniedException` và kiểm tra lại.
9. **Bean quyết định quyền:** viết `OrderAccess.canRead(long id, Authentication a)` và dùng trong `@PreAuthorize`. Viết test đơn vị cho riêng `OrderAccess`.
10. **Tìm lỗi:** đoạn code dưới đây có đúng năm lỗi. Tìm và sửa cả năm.

```java
@Configuration
public class Ex10BrokenOrderController {
    @Bean
    SecurityFilterChain chain(HttpSecurity http) throws Exception {
        http.authorizeHttpRequests(a -> a
                .requestMatchers("/orders/**").authenticated()
                .requestMatchers("/orders/admin/**").hasAuthority("ADMIN")
                .anyRequest().permitAll())
            .httpBasic(Customizer.withDefaults())
            .csrf(c -> c.disable());
        return http.build();
    }
}

@RestController
class OrderController {
    @GetMapping("/orders/{id}")
    public Order get(@PathVariable long id) { return repo.findById(id).orElseThrow(); }

    @PostMapping("/orders")
    public Order create(@RequestBody Order in) { return repo.save(in); }
}
```

User admin được tạo bằng `roles("ADMIN")`.

Gợi ý: thứ tự quy tắc, tiền tố role, quy tắc mặc định, chủ sở hữu khi đọc, dữ liệu nhận từ client khi tạo.

---

## 5.6 Tự kiểm tra

Sau khi hoàn thành, bạn nên tự trả lời được mà không cần xem tài liệu:

- Cách viết quy tắc URL theo đường dẫn và phương thức, vì sao thứ tự quan trọng.
- Role, authority, tiền tố `ROLE_`, quyền chi tiết.
- `@PreAuthorize`, `@PostAuthorize`, tham số trong biểu thức, giới hạn của proxy.
- IDOR, lọc theo chủ sở hữu, 403 hay 404, advice nuốt lỗi, không tin dữ liệu từ client.
