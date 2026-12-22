# 4. Chiến lược test bảo mật

## Mục lục

1. [Test có bắt được lỗi không](#41-test-có-bắt-được-lỗi-không)
2. [Ma trận endpoint và user](#42-ma-trận-endpoint-và-user)
3. [Viết ma trận bằng test tham số](#43-viết-ma-trận-bằng-test-tham-số)
4. [Những gì phải có test](#44-những-gì-phải-có-test)
5. [Test tích hợp](#45-test-tích-hợp)
6. [Câu hỏi ôn tập](#46-câu-hỏi-ôn-tập)

---

## 4.1 Test có bắt được lỗi không

Lấy cấu hình của phần 04 và cố ý làm sai: thêm `.requestMatchers("/z/**").authenticated()` lên đầu. Chạy lại sáu test của ghi chú 2. Kết quả thật:

```text
Tests run: 6, Failures: 1
AuthzWebMvcTest.userGets403:30 Status expected:<403> but was:<200>
```

Chỉ **một** test bắt được lỗi: test user thường vào trang admin. Năm test còn lại vẫn đạt, vì chúng kiểm tra ẩn danh, admin, hay method security, những thứ lỗi này không ảnh hưởng.

Nếu không có test `userGets403`, lỗi mở trang admin cho mọi user sẽ lọt qua với toàn bộ test xanh. Test bảo mật cần kiểm tra cả trường hợp **bị từ chối**, không chỉ trường hợp được phép.

---

## 4.2 Ma trận endpoint và user

Với mỗi endpoint, test đủ các loại user:

| Endpoint | Ẩn danh | `USER` | `USER` chủ sở hữu | `ADMIN` |
|---|---|---|---|---|
| `GET /z/products/1` | 200 | 200 | | 200 |
| `DELETE /z/products/1` | 401 | 403 | | 200 |
| `GET /z/admin/stats` | 401 | 403 | | 200 |
| `GET /z/orders/2` | 401 | 403 | 200 | 200 |

Mỗi ô là một test. Ô 401 kiểm tra cần đăng nhập, ô 403 kiểm tra phân quyền, ô 200 kiểm tra người đúng không bị chặn nhầm.

Bảng này cũng là tài liệu: người đọc thấy ngay ai được làm gì.

---

## 4.3 Viết ma trận bằng test tham số

```java
@ParameterizedTest
@CsvSource({
        "GET,    /z/admin/stats, ,      401",
        "GET,    /z/admin/stats, USER,  403",
        "GET,    /z/admin/stats, ADMIN, 200",
        "DELETE, /z/products/1,  ,      401",
        "DELETE, /z/products/1,  USER,  403",
        "DELETE, /z/products/1,  ADMIN, 200",
})
void matrix(String method, String path, String role, int expected) throws Exception {
    MockHttpServletRequestBuilder req = request(HttpMethod.valueOf(method), path);
    if (role != null) req = req.with(user("u").roles(role));
    mvc.perform(req.with(csrf())).andExpect(status().is(expected));
}
```

Thêm endpoint mới là thêm vài dòng vào bảng. Theo tài liệu JUnit, ô trống trong `@CsvSource` thành `null`.

---

## 4.4 Những gì phải có test

| Loại | Ví dụ | Phần |
|---|---|---|
| Endpoint cần đăng nhập trả 401 khi ẩn danh | `DELETE` sản phẩm | 04 |
| Endpoint cần quyền trả 403 với user thiếu quyền | Trang admin | 04 |
| Dữ liệu của người khác bị chặn | Đơn hàng của `bob` | 04 |
| Đăng nhập sai trả 401, nội dung lỗi không lộ thông tin | Endpoint đăng nhập | 03 |
| `POST` không token CSRF bị chặn, nếu CSRF bật | Bất kỳ `POST` | 05 |
| Endpoint công khai vẫn công khai | Danh sách sản phẩm | 04 |
| `/error` không bị khóa | Request gây 404 | 00 |

Dòng cuối thường bị quên. Một test đơn giản: đăng nhập, gọi đường dẫn không tồn tại, chờ 404 chứ không phải 401.

---

## 4.5 Test tích hợp

`@WebMvcTest` không chạy qua Tomcat thật. Theo tài liệu và ghi chú 4 phần 00, việc chuyển tiếp lỗi tới `/error` là của servlet container, MockMvc không làm việc đó giống hệt. Một vài lỗi chỉ lộ ra với máy chủ thật:

- `/error` bị khóa làm đổi mã trạng thái.
- Hai chain và lỗi chuyển hướng ở phần 01.
- Filter chạy hai lần do đăng ký servlet.

Viết một số test `@SpringBootTest(webEnvironment = RANDOM_PORT)` như phần 06 module 13, gọi bằng `TestRestTemplate` hoặc `RestClient` cho các luồng chính: đăng nhập, gọi endpoint cần quyền, lỗi 401 và 403 đúng định dạng.

---

## 4.6 Câu hỏi ôn tập

1. Khi đặt sai thứ tự quy tắc, bao nhiêu trong sáu test phát hiện? Vì sao?
2. Vì sao test bảo mật phải kiểm tra trường hợp bị từ chối?
3. Lập ma trận test cho ba endpoint của bạn.
4. Viết test tham số cho ma trận đó.
5. Kể năm loại test bảo mật bắt buộc.
6. Lỗi nào chỉ lộ ra với máy chủ thật?
