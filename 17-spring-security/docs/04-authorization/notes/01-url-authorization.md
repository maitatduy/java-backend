# 1. Phân quyền theo URL

## Mục lục

1. [Cấu hình mẫu](#11-cấu-hình-mẫu)
2. [Quy tắc đầu tiên khớp thì thắng](#12-quy-tắc-đầu-tiên-khớp-thì-thắng)
3. [Kết quả thật](#13-kết-quả-thật)
4. [anyRequest phải đứng cuối](#14-anyrequest-phải-đứng-cuối)
5. [Các quy tắc có sẵn](#15-các-quy-tắc-có-sẵn)
6. [Mẫu đường dẫn](#16-mẫu-đường-dẫn)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Cấu hình mẫu

```java
http.authorizeHttpRequests(a -> a
        .requestMatchers("/error").permitAll()
        .requestMatchers(HttpMethod.GET, "/z/products/**").permitAll()
        .requestMatchers("/z/admin/**").hasRole("ADMIN")
        .requestMatchers("/z/reports/**").hasAuthority("ADMIN")
        .requestMatchers(HttpMethod.DELETE, "/z/products/**").hasAnyRole("ADMIN", "MANAGER")
        .anyRequest().authenticated());
```

Bốn user:

| User | Authority |
|---|---|
| `alice`, `bob` | `ROLE_USER` |
| `admin` | `ROLE_ADMIN` |
| `mgr` | `ROLE_MANAGER`, `report:read` |

---

## 1.2 Quy tắc đầu tiên khớp thì thắng

`AuthorizationFilter` duyệt quy tắc **từ trên xuống** và dừng ở quy tắc đầu tiên khớp với request. Các quy tắc sau không được xét.

Vì vậy viết quy tắc **cụ thể trước, chung sau**:

```java
// sai: quy tắc thứ hai không bao giờ được xét
.requestMatchers("/z/**").authenticated()
.requestMatchers("/z/admin/**").hasRole("ADMIN")

// đúng
.requestMatchers("/z/admin/**").hasRole("ADMIN")
.requestMatchers("/z/**").authenticated()
```

Với cách sai, mọi user đã đăng nhập đều vào được trang admin, và không có lỗi hay cảnh báo nào. Kết quả thật khi thêm `/z/**` lên đầu cấu hình ở mục 1.1: `alice` gọi `GET /z/admin/stats` nhận **200** `thống kê`.

---

## 1.3 Kết quả thật

| Request | User | Mã |
|---|---|---|
| `GET /z/products/1` | Ẩn danh | 200 |
| `DELETE /z/products/1` | Ẩn danh | 401 |
| `DELETE /z/products/1` | `alice` | 403 |
| `DELETE /z/products/1` | `mgr` | 200 |
| `GET /z/admin/stats` | `alice` | 403 |
| `GET /z/admin/stats` | `admin` | 200 |
| `GET /z/reports/x` | `admin` | **403** |

- Cùng đường dẫn `/z/products/1`, phương thức khác thì quy tắc khác. `GET` công khai, `DELETE` cần role.
- Ẩn danh nhận 401, đã đăng nhập mà thiếu quyền nhận 403, đúng như phần 01 ghi chú 3.
- Dòng cuối: `admin` bị từ chối ở quy tắc `hasAuthority("ADMIN")`. Ghi chú 2 giải thích.

---

## 1.4 anyRequest phải đứng cuối

```java
http.authorizeHttpRequests(a -> a
        .anyRequest().authenticated()
        .requestMatchers("/public/**").permitAll());
```

Kết quả thật: ứng dụng **không khởi động được**.

```text
Caused by: java.lang.IllegalStateException: Can't configure mvcMatchers after anyRequest
```

Thông báo vẫn dùng tên cũ `mvcMatchers` dù code gọi `requestMatchers`. Lỗi này tốt: Spring chặn được một cấu hình sai thay vì im lặng chạy sai như mục 1.2.

Luôn kết thúc bằng `anyRequest()`. Nên chọn `authenticated()` hoặc `denyAll()`, **không** chọn `permitAll()`: endpoint mới thêm sau này sẽ mặc định bị khóa thay vì mặc định mở.

---

## 1.5 Các quy tắc có sẵn

| Quy tắc | Cho qua khi |
|---|---|
| `permitAll()` | Luôn luôn, kể cả ẩn danh |
| `denyAll()` | Không bao giờ |
| `authenticated()` | Đã đăng nhập, không tính ẩn danh |
| `anonymous()` | Chỉ ẩn danh, ví dụ trang đăng ký |
| `hasRole("ADMIN")` | Có authority `ROLE_ADMIN` |
| `hasAnyRole("ADMIN", "MANAGER")` | Có một trong các role |
| `hasAuthority("report:read")` | Có đúng authority này |
| `access(...)` | Theo một `AuthorizationManager` tùy ý |

Với điều kiện phức tạp như "STAFF nhưng không phải INTERN", dùng `access` với biểu thức:

```java
.requestMatchers("/z/staff/**").access(
        new WebExpressionAuthorizationManager("hasRole('STAFF') and !hasRole('INTERN')"))
```

Điều kiện kiểu này thường dễ đọc hơn khi viết bằng `@PreAuthorize`, ghi chú 3.

---

## 1.6 Mẫu đường dẫn

| Mẫu | Khớp |
|---|---|
| `/z/admin` | Đúng `/z/admin` |
| `/z/admin/*` | `/z/admin/stats`, không khớp `/z/admin/a/b` |
| `/z/admin/**` | `/z/admin` và mọi đường dẫn con |
| `/z/*/orders` | `/z/alice/orders` |

Kết quả thật: `GET /z/admin/stats/` có dấu `/` cuối, user `alice`, vẫn nhận 403 vì mẫu `/**` khớp. Dùng `/**` cho cả nhánh thay vì liệt kê từng endpoint, để endpoint mới trong nhánh tự được bảo vệ.

---

## 1.7 Câu hỏi ôn tập

1. `AuthorizationFilter` duyệt quy tắc theo thứ tự nào? Dừng khi nào?
2. Vì sao phải viết quy tắc cụ thể trước?
3. Viết quy tắc cho phép mọi người `GET` sản phẩm nhưng chỉ ADMIN được `DELETE`.
4. `anyRequest` không đứng cuối thì sao? Nên dùng quy tắc nào cho `anyRequest`?
5. `authenticated()` và `permitAll()` khác nhau thế nào với user ẩn danh?
6. `/z/admin/*` và `/z/admin/**` khác nhau thế nào?
