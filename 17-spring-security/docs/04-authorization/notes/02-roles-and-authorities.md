# 2. Role và authority

## Mục lục

1. [Authority là chuỗi](#21-authority-là-chuỗi)
2. [Tiền tố ROLE_](#22-tiền-tố-role_)
3. [Lỗi hasAuthority với role](#23-lỗi-hasauthority-với-role)
4. [Quyền chi tiết](#24-quyền-chi-tiết)
5. [Phân cấp role](#25-phân-cấp-role)
6. [Thiết kế quyền](#26-thiết-kế-quyền)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 Authority là chuỗi

Với Spring Security, một quyền chỉ là một chuỗi, gói trong `GrantedAuthority`. Không có khái niệm role riêng: role chỉ là authority có tiền tố `ROLE_`.

```java
User.withUsername("mgr").password("{noop}p").authorities("ROLE_MANAGER", "report:read").build();
```

User `mgr` có hai authority: một role là `MANAGER`, một quyền chi tiết là `report:read`.

---

## 2.2 Tiền tố ROLE_

| Viết | Spring thêm `ROLE_`? | So với |
|---|---|---|
| `roles("ADMIN")` khi tạo user | Có | Lưu `ROLE_ADMIN` |
| `authorities("ADMIN")` khi tạo user | Không | Lưu `ADMIN` |
| `hasRole("ADMIN")` khi kiểm tra | Có | Cần `ROLE_ADMIN` |
| `hasAuthority("ADMIN")` khi kiểm tra | Không | Cần `ADMIN` |

Quy tắc: tạo bằng `roles` thì kiểm tra bằng `hasRole`. Tạo bằng `authorities` thì kiểm tra bằng `hasAuthority`.

Theo tài liệu, `hasRole("ROLE_ADMIN")` cũng được chấp nhận, nhưng viết vậy dễ gây nhầm, nên tránh.

---

## 2.3 Lỗi hasAuthority với role

Kết quả thật ở ghi chú 1: user `admin` tạo bằng `roles("ADMIN")` gọi đường dẫn có quy tắc `hasAuthority("ADMIN")` nhận **403**. User có authority `ROLE_ADMIN`, quy tắc tìm `ADMIN`, hai chuỗi khác nhau.

Không có lỗi khởi động hay cảnh báo nào. Lỗi chỉ lộ ra khi có người thử, nên phần 06 test mọi quy tắc phân quyền.

Lỗi ngược lại cũng hay gặp: lưu role trong cơ sở dữ liệu là `ADMIN`, nạp bằng `authorities(...)` rồi kiểm tra bằng `hasRole`. Kết quả cũng là 403.

---

## 2.4 Quyền chi tiết

Kết quả thật:

| Request | User | Quy tắc | Mã |
|---|---|---|---|
| `GET /z/report` | `mgr` có `report:read` | `hasAuthority('report:read')` | 200 |
| `GET /z/report` | `admin` | `hasAuthority('report:read')` | **403** |

Admin không tự động có mọi quyền. Nếu muốn admin cũng xem được báo cáo, phải cấp `report:read` cho admin, hoặc khai báo phân cấp.

| Kiểu | Ví dụ | Hợp khi |
|---|---|---|
| Role | `ADMIN`, `USER` | Ít loại người dùng, quyền gắn chặt với loại |
| Quyền chi tiết | `product:write`, `report:read` | Nhiều chức năng, cần gán linh hoạt |

Hệ thống lớn thường dùng cả hai: user có role, mỗi role là một tập quyền chi tiết, và code chỉ kiểm tra quyền chi tiết. Thêm role mới không phải sửa code.

---

## 2.5 Phân cấp role

Theo tài liệu Spring Security, khai báo phân cấp để ADMIN tự có mọi quyền của MANAGER và USER:

```java
@Bean
static RoleHierarchy roleHierarchy() {
    return RoleHierarchyImpl.fromHierarchy("""
            ROLE_ADMIN > ROLE_MANAGER
            ROLE_MANAGER > ROLE_USER
            """);
}
```

Phân cấp chỉ ảnh hưởng tới việc **kiểm tra**. `getAuthorities()` của user vẫn trả đúng những gì đã gán.

---

## 2.6 Thiết kế quyền

| Nguyên tắc | Ý nghĩa |
|---|---|
| Quyền tối thiểu | Mỗi user chỉ có quyền cần cho công việc |
| Mặc định từ chối | `anyRequest().authenticated()` hoặc `denyAll()` |
| Kiểm tra quyền, không kiểm tra tên user | `hasAuthority('report:read')` thay vì `authentication.name == 'boss'` |
| Đặt tên nhất quán | `tài nguyên:hành động`, ví dụ `order:read`, `order:refund` |
| Quyền là dữ liệu | Lưu trong cơ sở dữ liệu, không hard-code danh sách user trong code |

---

## 2.7 Câu hỏi ôn tập

1. Role trong Spring Security thực chất là gì?
2. `roles("ADMIN")` lưu authority nào? `hasRole("ADMIN")` tìm authority nào?
3. Vì sao `admin` bị 403 ở quy tắc `hasAuthority("ADMIN")`?
4. Vì sao admin không tự động có quyền `report:read`? Có những cách nào để cấp?
5. Khi nào dùng role, khi nào dùng quyền chi tiết?
6. Phân cấp role có làm thay đổi `getAuthorities()` không?
