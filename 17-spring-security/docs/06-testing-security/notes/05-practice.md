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

Test đặt trong `src/test/java`, cùng cấu trúc package với code được test.

```text
src/test/java/com/backend/springsecurity/
├── authz/
│   ├── AuthzWebMvcTest.java
│   ├── AuthzMatrixTest.java
│   ├── OrderServiceSecurityTest.java
│   └── OrderAccessTest.java
├── authn/
│   └── LoginControllerTest.java
└── introduction/
    └── DefaultSecurityWebMvcTest.java
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `DefaultSecurityWebMvcTest.java` | Ghi chú 1 | Lát cắt không có cấu hình của bạn, `/public` bị khóa |
| `AuthzWebMvcTest.java` | Ghi chú 1, 2 | `@Import` cấu hình thật, `@WithMockUser`, `user()`, `httpBasic()` |
| `AuthzMatrixTest.java` | Ghi chú 4 | Test tham số cho ma trận endpoint và user |
| `OrderServiceSecurityTest.java` | Ghi chú 3 | `@SpringBootTest`, chủ sở hữu, người khác, không có user |
| `OrderAccessTest.java` | Ghi chú 3 | Test đơn vị cho bean quyết định quyền |
| `LoginControllerTest.java` | Ghi chú 2, 4 | Đăng nhập đúng, sai, cùng một nội dung lỗi |

---

## 5.3 Lỗi thường gặp khi chạy

| Thông báo hoặc hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| Endpoint công khai trả 401 trong test | Lát cắt không nạp cấu hình của bạn | Ghi chú 1 mục 1.4 |
| `Status expected:<200> but was:<403>` cho `POST` | Thiếu `csrf()` | Ghi chú 2 mục 2.5 |
| `@PreAuthorize` không chặn trong test | Service bị mock, hoặc thiếu `@EnableMethodSecurity` trong cấu hình được nạp | Ghi chú 1, 3 |
| `NoSuchBeanDefinitionException` cho service | Lát cắt không quét `@Service` | `@Import` hoặc `@MockitoBean` |
| `AuthenticationCredentialsNotFoundException` khi gọi service | Test không có user | `@WithMockUser` |
| Cannot resolve `WithMockUser` | Thiếu `spring-security-test` | Ghi chú 1 mục 1.1 |
| Mọi test đạt sau khi cố ý làm sai quy tắc | Thiếu test cho trường hợp bị từ chối | Ghi chú 4 |

---

## 5.4 Cách chạy

```powershell
.\mvnw.cmd test
.\mvnw.cmd test "-Dtest=AuthzWebMvcTest"
```

Kết quả thật của bộ test mẫu:

```text
Tests run: 6, Failures: 0  -- AuthzWebMvcTest
Tests run: 4, Failures: 0  -- DefaultSecurityWebMvcTest
Tests run: 3, Failures: 0  -- OrderServiceSecurityTest
Tests run: 13, Failures: 0
```

---

## 5.5 Bài tập

1. **Lát cắt mặc định:** viết `DefaultSecurityWebMvcTest` cho controller của phần 00 mà không import cấu hình. Ghi lại test nào khác với kỳ vọng và giải thích.
2. **Import cấu hình:** viết `AuthzWebMvcTest` import cấu hình của phần 04. Kiểm tra ẩn danh 401, user 403, admin 200 cho trang admin.
3. **Ba cách gắn user:** viết cùng một kiểm tra bằng `@WithMockUser`, `with(user(...))` và `with(httpBasic(...))`. So sánh thời gian chạy và điều mỗi cách thật sự kiểm tra.
4. **CSRF:** viết test `POST` không có `csrf()` chờ 403 và có `csrf()` chờ 200 với một cấu hình bật CSRF.
5. **Chủ sở hữu:** viết test cho `GET /orders/{id}`: chủ sở hữu 200, người khác 403 hoặc 404 theo thiết kế của bạn, admin 200.
6. **Method security:** viết `OrderServiceSecurityTest` gọi service trực tiếp. Đoán trước ngoại lệ khi không có user, chạy, rồi ghi lại đoán đúng hay sai.
7. **Bean quyết định quyền:** viết test đơn vị cho `OrderAccess` không dùng Spring, bao phủ mọi nhánh.
8. **Ma trận:** viết `AuthzMatrixTest` bằng `@ParameterizedTest` cho mọi endpoint của phần 04.
9. **Đột biến:** lần lượt làm năm lỗi trong cấu hình: đảo thứ tự quy tắc, `hasAuthority` thay `hasRole`, bỏ `@EnableMethodSecurity`, `anyRequest().permitAll()`, bỏ `/error` khỏi `permitAll`. Với mỗi lỗi, ghi lại test nào bắt được. Thêm test cho lỗi chưa bị bắt.
10. **Tìm lỗi:** bộ test dưới đây có đúng năm lỗi làm nó không bảo vệ được gì. Tìm và sửa cả năm.

```java
@WebMvcTest(AuthzController.class)
@AutoConfigureMockMvc(addFilters = false)
class Ex10BrokenSecurityTest {
    @Autowired MockMvc mvc;
    @MockitoBean OrderService orders;

    @Test
    @WithMockUser(authorities = "ADMIN")
    void adminCanDelete() throws Exception {
        mvc.perform(delete("/z/products/1")).andExpect(status().isOk());
    }

    @Test
    @WithMockUser(roles = "ADMIN")
    void adminCanSeeStats() throws Exception {
        mvc.perform(get("/z/admin/stats")).andExpect(status().isOk());
    }
}
```

Gợi ý: filter bị tắt, cấu hình nào được nạp, cách khai báo role của user giả, chỉ test người được phép, thiếu người chưa đăng nhập.

---

## 5.6 Tự kiểm tra

Sau khi hoàn thành, bạn nên tự trả lời được mà không cần xem tài liệu:

- `@WebMvcTest` dùng cấu hình bảo mật nào và cách nạp đúng cấu hình của bạn.
- Khi nào dùng `@WithMockUser`, `user()`, `httpBasic()`, `csrf()`.
- Cách test method security và đọc thông báo thất bại.
- Cách lập ma trận test endpoint và user, và vì sao phải test trường hợp bị từ chối.
