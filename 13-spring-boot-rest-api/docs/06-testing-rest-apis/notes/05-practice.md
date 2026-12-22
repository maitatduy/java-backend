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

Test nằm trong `src/test/java`, **cùng package** với lớp được test. Phần này test lại code của phần 04 và 05.

```text
src/test/java/com/backend/springbootrestapi/
├── RestApiApplicationTests.java              contextLoads
├── design/
│   └── theory/product/
│       ├── ProductServiceTest.java           unit test thuần
│       ├── ProductControllerWebMvcTest.java  @WebMvcTest
│       └── ProductApiIT.java                 @SpringBootTest RANDOM_PORT
└── testing/
    └── exercises/
        ├── Ex01...java
        └── Ex10BrokenTest.java
```

Quy tắc đặt tên và tổ chức:

- `...Test` cho unit test và test lát cắt, `...IT` cho test toàn bộ có máy chủ thật.
- Tên method mô tả hành vi: `createInvalidReturns400AndNeverCallsService`, không phải `test1`.
- Mỗi lớp test kiểm tra một lớp code.

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `ProductServiceTest.java` | Ghi chú 4 | Tạo `new ProductService()`, test lọc, phân trang, kiểm tra phiên bản, không có Spring |
| `ProductControllerWebMvcTest.java` | Ghi chú 1, 2 | Mỗi endpoint một test thành công, test validation có `verify(never())`, test 404, 412, 415 |
| `ProductApiIT.java` | Ghi chú 3 | Tạo, đọc lại qua `Location`, sửa với `If-Match`, xóa, đọc lại thấy 404 |
| `RestApiApplicationTests.java` | Ghi chú 4 | `contextLoads()` |

Gợi ý khi viết:

- Viết test thất bại trước, xem thông báo lỗi, rồi mới sửa cho đúng.
- Đặt dữ liệu mẫu dùng chung vào method tạo dữ liệu trong lớp test, không dùng lại giữa các lớp.

---

## 5.3 Lỗi thường gặp khi chạy

| Thông báo hoặc hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `NoSuchBeanDefinitionException: No qualifying bean of type '...Service'` trong `@WebMvcTest` | Thiếu `@MockitoBean` | Ghi chú 1 |
| `@MockBean` bị gạch ngang trong IDE | Ngừng hỗ trợ từ Spring Boot 3.4 | Dùng `@MockitoBean` |
| `jsonPath` báo `No value at JSON path` | Sai đường dẫn, hoặc trường bị bỏ vì `null` | In bằng `andDo(print())` |
| Mong 200 nhận 404 trong `@WebMvcTest` | Controller không được nạp, sai tên trong `@WebMvcTest(...)` | Kiểm tra lớp được chỉ định |
| Mock trả `null`, controller ném `NullPointerException` | Quên `given(...)`, hoặc tham số không khớp | Kiểm tra giá trị truyền vào |
| `Location` khác mong đợi | MockMvc không có cổng, máy chủ thật có cổng | Ghi chú 2, 3 |
| Test đúng khi chạy riêng, sai khi chạy cả bộ | Trạng thái dùng chung giữa các test | Ghi chú 3 |
| Bộ test chậm dần | Nhiều cấu hình context khác nhau | Ghi chú 4 |
| `Chu?t` trong `print()` | Console Windows | Không ảnh hưởng kết quả |

---

## 5.4 Cách chạy

```powershell
.\mvnw.cmd test
.\mvnw.cmd test -Dtest=ProductControllerWebMvcTest
.\mvnw.cmd test -Dtest="Product*"
```

Báo cáo chi tiết từng test nằm ở `target/surefire-reports`, gồm file `.txt` tóm tắt và file `.xml` có thời gian từng test cùng toàn bộ log. IDE như IntelliJ IDEA hay VS Code có nút chạy từng test và hiển thị kết quả trực quan.

---

## 5.5 Bài tập

1. **Test đầu tiên:** viết `@WebMvcTest` cho `GET /api/v1/products/{id}` của phần 05. Kiểm tra mã, kiểu nội dung, ba trường JSON và header `ETag`.
2. **Thấy lỗi trước:** sửa giá trị mong đợi của bài 1 thành sai, chạy, chép lại thông báo lỗi. Sau đó bỏ `@MockitoBean` và chép lại lỗi khởi động.
3. **Tạo mới:** test `POST` trả 201, `Location` đúng, thân có `id`. Dùng `given` với đúng tham số để kiểm tra controller chuyển dữ liệu sang service đúng.
4. **Validation:** với mỗi trường bắt buộc, một test gửi thiếu trường đó. Kiểm tra 400, `errors` có đúng trường, và service không bị gọi.
5. **Lỗi:** test 404 với `code` của ProblemDetail, 412 khi `If-Match` cũ, 415 khi gửi `PATCH` với `application/json`.
6. **Danh sách:** mock service trả ba sản phẩm. Kiểm tra số phần tử, tên theo thứ tự, và các trường phân trang của `PageResponse`.
7. **Unit test service:** viết `ProductServiceTest` không có annotation Spring nào. Test lọc theo danh mục, sắp xếp có tiêu chí phụ, kiểm tra phiên bản ném ngoại lệ.
8. **Test toàn bộ:** viết `ProductApiIT` với `RANDOM_PORT` đi hết vòng đời tạo, đọc, sửa, xóa, đọc lại thấy 404. Không dùng id cố định.
9. **Đo context:** thêm một lớp `@SpringBootTest` có `@MockitoBean` và một lớp không có. Chạy cả bộ, ghi lại dòng `Started ... in` của từng lớp và giải thích.
10. **Tìm lỗi:** đoạn test dưới đây có đúng năm lỗi. Tìm và sửa cả năm.

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.DEFINED_PORT)
class Ex10BrokenTest {

    @Autowired TestRestTemplate rest;

    @Test
    void test1() {
        rest.postForEntity("/api/v1/products", Map.of("name", "A", "price", 1), Map.class);
        ResponseEntity<Map> r = rest.getForEntity("/api/v1/products/1", Map.class);
    }

    @Test
    void test2() {
        ResponseEntity<Map> r = rest.postForEntity("/api/v1/products", Map.of("name", ""), Map.class);
        assertThat(r.getStatusCode().value()).isEqualTo(400);
    }
}
```

Gợi ý: cổng, tên test, id cố định, một test thiếu kiểm tra, kiểm tra validation ở tầng quá nặng.

---

## 5.6 Tự kiểm tra

Sau khi hoàn thành, bạn nên tự trả lời được mà không cần xem tài liệu:

- `@WebMvcTest` nạp gì, vì sao cần `@MockitoBean`, và MockMvc gửi request thế nào.
- Cách kiểm tra mã, header, JSON bằng `jsonPath`, ProblemDetail, và việc service không bị gọi.
- Khác biệt giữa MockMvc, `TestRestTemplate`, `RestClient` khi gặp lỗi 4xx.
- Context được dùng lại khi nào và cái giá của mỗi cấu hình context mới.
- Nên test gì ở unit test, `@WebMvcTest` và `@SpringBootTest`.
