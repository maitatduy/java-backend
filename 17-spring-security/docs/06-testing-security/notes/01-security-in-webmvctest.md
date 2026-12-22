# 1. Security trong lát cắt MVC

## Mục lục

1. [Thư viện test](#11-thư-viện-test)
2. [WebMvcTest không có cấu hình của bạn](#12-webmvctest-không-có-cấu-hình-của-bạn)
3. [Kết quả với cấu hình mặc định](#13-kết-quả-với-cấu-hình-mặc-định)
4. [Import cấu hình thật](#14-import-cấu-hình-thật)
5. [Đừng tắt security trong test](#15-đừng-tắt-security-trong-test)
6. [Câu hỏi ôn tập](#16-câu-hỏi-ôn-tập)

---

## 1.1 Thư viện test

```xml
<dependency>
    <groupId>org.springframework.security</groupId>
    <artifactId>spring-security-test</artifactId>
    <scope>test</scope>
</dependency>
```

Thư viện cung cấp:

| Công cụ | Dùng để |
|---|---|
| `@WithMockUser` | Chạy test với một user giả |
| `user(...)`, `httpBasic(...)` | Gắn user vào một request MockMvc |
| `csrf()` | Gắn token CSRF hợp lệ vào request |
| `jwt()` | Gắn token JWT, module 18 |

---

## 1.2 WebMvcTest không có cấu hình của bạn

Phần 06 module 13 cho thấy `@WebMvcTest` chỉ nạp controller và một số bean web. Lát cắt vẫn bật auto-configuration của Spring Security, nên luôn có một chuỗi filter bảo mật. Câu hỏi là chuỗi **nào**.

Trong module này, mỗi cấu hình nằm dưới một profile và test dưới đây không bật profile nào. Kết quả thật ở mục 1.3 cho thấy test chạy với cấu hình **mặc định** của Spring Boot.

```java
@WebMvcTest(HelloController.class)
class DefaultSecurityWebMvcTest { ... }
```

Trong ứng dụng thật chỉ có một cấu hình không profile, hãy luôn kiểm tra lát cắt đang dùng cấu hình nào thay vì đoán.

---

## 1.3 Kết quả với cấu hình mặc định

Kết quả thật, bốn test đều đạt:

| Test | Kết quả |
|---|---|
| `GET /public/ping` không user | **401** |
| `POST /echo` với `@WithMockUser`, không `csrf()` | 403 |
| `POST /echo` với `@WithMockUser` và `csrf()` | 200 |
| `GET /me` với `@WithMockUser` | `name` là `user`, authority `[ROLE_USER]` |

Dòng đầu: `/public/ping` được mở trong cấu hình của bạn, nhưng trong test nó bị khóa. Test đang kiểm tra một cấu hình **không phải** cấu hình chạy thật. Test đạt vẫn không chứng minh được gì về quy tắc của bạn.

---

## 1.4 Import cấu hình thật

```java
@WebMvcTest(AuthzController.class)
@Import({AuthzConfig.class, OrderService.class})
@ActiveProfiles("t04")
class AuthzWebMvcTest {
    @Autowired MockMvc mvc;
    ...
}
```

| Dòng | Vì sao |
|---|---|
| `@Import(AuthzConfig.class)` | Nạp đúng `SecurityFilterChain`, `UserDetailsService`, `@EnableMethodSecurity` |
| `@Import(OrderService.class)` | Lát cắt không quét `@Service`. Dùng service thật để `@PostAuthorize` chạy thật |
| `@ActiveProfiles("t04")` | Cấu hình và controller có `@Profile` |

Kết quả thật: sáu test đạt, thời gian khoảng 19 giây cho lần nạp context đầu tiên.

Nếu service gọi cơ sở dữ liệu, mock nó bằng `@MockitoBean` như phần 06 module 13. Nhưng nhớ rằng `@PreAuthorize` trên một mock không chạy: proxy bảo mật bọc bean thật, còn mock thay thế hoàn toàn bean đó. Ghi chú 3 test method security riêng.

---

## 1.5 Đừng tắt security trong test

Các bài viết cũ hay dùng:

```java
@WebMvcTest(controllers = ProductController.class)
@AutoConfigureMockMvc(addFilters = false)
```

`addFilters = false` tắt mọi filter, kể cả Spring Security. Test controller dễ hơn, nhưng:

- Không có test nào kiểm tra quy tắc bảo mật.
- Thay đổi cấu hình bảo mật làm hở endpoint mà mọi test vẫn đạt.

Hãy để security bật và dùng `@WithMockUser`, `csrf()` ở ghi chú 2. Viết test với user là việc thêm một dòng annotation.

---

## 1.6 Câu hỏi ôn tập

1. `spring-security-test` cung cấp những công cụ nào?
2. `@WebMvcTest` dùng cấu hình bảo mật nào khi cấu hình của bạn không được nạp?
3. Vì sao test `/public/ping` trả 401 dù cấu hình thật mở đường dẫn này?
4. Cần `@Import` những gì để test đúng cấu hình bảo mật của phần 04?
5. Vì sao `@PreAuthorize` không chạy trên bean được mock?
6. Vì sao không nên dùng `addFilters = false`?
