# 3. Phân quyền theo method

## Mục lục

1. [Vì sao cần](#31-vì-sao-cần)
2. [Bật method security](#32-bật-method-security)
3. [PreAuthorize với tham số](#33-preauthorize-với-tham-số)
4. [PostAuthorize với kết quả](#34-postauthorize-với-kết-quả)
5. [Gọi nội bộ bị bỏ qua](#35-gọi-nội-bộ-bị-bỏ-qua)
6. [Không có user](#36-không-có-user)
7. [URL hay method](#37-url-hay-method)
8. [Câu hỏi ôn tập](#38-câu-hỏi-ôn-tập)

---

## 3.1 Vì sao cần

Quy tắc URL chỉ biết đường dẫn và phương thức. Nó không trả lời được "alice có được xem **đơn hàng số 2** không", vì việc đó phụ thuộc vào dữ liệu: đơn hàng thuộc về ai.

Method security đặt quy tắc ngay trên method của service, nơi có đủ thông tin.

---

## 3.2 Bật method security

```java
@Configuration
@EnableMethodSecurity
public class AuthzConfig { ... }
```

Thiếu `@EnableMethodSecurity` thì mọi `@PreAuthorize` bị **bỏ qua** hoàn toàn, không báo lỗi. Kết quả thật khi bỏ annotation này: `alice` gọi `/z/users/bob/orders` nhận 200 `đơn của bob`, gọi `/z/orders/2` nhận 200 với đơn của `bob`. Quy tắc URL vẫn chạy: `/z/admin/stats` vẫn 403. Đây là lỗi đầu tiên cần kiểm tra khi annotation "không có tác dụng".

Theo tài liệu, `@EnableMethodSecurity` thay cho `@EnableGlobalMethodSecurity` cũ và bật sẵn `@PreAuthorize`, `@PostAuthorize`.

---

## 3.3 PreAuthorize với tham số

```java
@PreAuthorize("#owner == authentication.name")
public String listOf(String owner) { return "đơn của " + owner; }

@PreAuthorize("hasAuthority('report:read')")
public String report() { return "báo cáo"; }
```

Kết quả thật:

| Request | User | Mã |
|---|---|---|
| `GET /z/users/alice/orders` | `alice` | 200 |
| `GET /z/users/bob/orders` | `alice` | 403 |

| Trong biểu thức | Nghĩa |
|---|---|
| `#owner` | Tham số tên `owner` của method |
| `authentication` | Đối tượng `Authentication` hiện tại |
| `principal` | `authentication.principal` |
| `hasRole`, `hasAuthority` | Như quy tắc URL |
| `@beanName.method(...)` | Gọi một bean để quyết định |

`@PreAuthorize` kiểm tra **trước** khi method chạy. Không đạt thì method không chạy, ném `AuthorizationDeniedException`, và client nhận 403.

Điều kiện dài nên đưa vào một bean: `@PreAuthorize("@orderAccess.canRead(#id, authentication)")`. Dễ đọc và dễ test hơn chuỗi biểu thức dài.

---

## 3.4 PostAuthorize với kết quả

```java
@PostAuthorize("returnObject.owner == authentication.name or hasRole('ADMIN')")
public Order find(long id) { return db.get(id); }
```

Kết quả thật, đơn 1 của `alice`, đơn 2 của `bob`:

| Request | User | Kết quả |
|---|---|---|
| `GET /z/orders/1` | `alice` | 200 `{"id":1,"owner":"alice","total":500000}` |
| `GET /z/orders/2` | `alice` | 403 |
| `GET /z/orders/2` | `admin` | 200 |

`@PostAuthorize` cho method **chạy xong** rồi mới kiểm tra `returnObject`. Hai hệ quả:

- Method đã đọc dữ liệu. Chỉ dùng cho method chỉ đọc, không dùng cho method thay đổi dữ liệu hay gửi email.
- Chỉ áp dụng được khi có kết quả. Danh sách thì theo tài liệu dùng `@PostFilter`, nhưng lọc sau khi đã tải hết là chậm. Tốt hơn là lọc ngay trong truy vấn, ghi chú 4.

---

## 3.5 Gọi nội bộ bị bỏ qua

```java
public String callInternal() { return internal(); }

@PreAuthorize("hasRole('ADMIN')")
public String internal() { return "nội bộ, chỉ ADMIN"; }
```

Kết quả thật, controller gọi `callInternal()` với user `alice`:

```text
200  nội bộ, chỉ ADMIN
```

Method security hoạt động bằng **proxy** của AOP. Controller gọi qua proxy, nhưng `internal()` được gọi qua `this`, đi thẳng vào đối tượng thật, không qua proxy. Quy tắc bị bỏ qua.

| Cách sửa | Ghi chú |
|---|---|
| Đặt `@PreAuthorize` trên method public được gọi từ bên ngoài | Cách đơn giản nhất |
| Tách method cần bảo vệ sang bean khác | Gọi qua bean thì qua proxy |

Cùng quy tắc với `@Transactional` của module 15. Cũng theo tài liệu, method `private` không được bảo vệ.

`@PreAuthorize` cũng dùng được trên controller. Kết quả thật: `GET /z/ctrl-admin` có `@PreAuthorize("hasRole('ADMIN')")`, user `alice` nhận 403.

---

## 3.6 Không có user

Gọi service trực tiếp, không qua request, ví dụ trong một test hay một tác vụ định kỳ. Kết quả thật:

| Method | Ngoại lệ |
|---|---|
| `report()` có `hasAuthority(...)` | `AuthenticationCredentialsNotFoundException: An Authentication object was not found in the SecurityContext` |
| `listOf(...)` có `#owner == authentication.name` | `IllegalArgumentException: Failed to evaluate expression` |
| `find(...)` có `@PostAuthorize` | `IllegalArgumentException: Failed to evaluate expression`, **sau khi** method đã chạy |

Tác vụ định kỳ gọi service có method security cần tự đặt một `Authentication` của hệ thống vào `SecurityContextHolder`, hoặc gọi một method khác không có annotation.

---

## 3.7 URL hay method

| Tiêu chí | URL | Method |
|---|---|---|
| Kiểm tra ở | Filter, trước controller | Proxy, trước hoặc sau method |
| Biết dữ liệu | Không | Có, qua tham số và kết quả |
| Bảo vệ khi gọi từ nơi khác | Không | Có, nếu gọi qua proxy |
| Nhìn tổng thể | Một chỗ | Rải rác |

Dùng cả hai: URL cho quy tắc thô như "`/admin/**` cần ADMIN", method cho quy tắc theo dữ liệu.

---

## 3.8 Câu hỏi ôn tập

1. Vì sao quy tắc URL không đủ để bảo vệ "đơn hàng của tôi"?
2. Thiếu `@EnableMethodSecurity` thì sao?
3. Viết `@PreAuthorize` chỉ cho chủ sở hữu gọi method `listOf(String owner)`.
4. `@PostAuthorize` khác `@PreAuthorize` thế nào? Vì sao không dùng cho method ghi dữ liệu?
5. Vì sao `@PreAuthorize` bị bỏ qua khi gọi trong cùng lớp? Sửa thế nào?
6. Gọi method có `@PreAuthorize` khi không có user thì sao?
