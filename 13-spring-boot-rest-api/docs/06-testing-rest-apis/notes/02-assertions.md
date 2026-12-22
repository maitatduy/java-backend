# 2. Kiểm tra response

## Mục lục

1. [Các nhóm kiểm tra](#21-các-nhóm-kiểm-tra)
2. [jsonPath](#22-jsonpath)
3. [Danh sách](#23-danh-sách)
4. [Khi test thất bại](#24-khi-test-thất-bại)
5. [Mã 201 và Location](#25-mã-201-và-location)
6. [Kiểm tra lỗi](#26-kiểm-tra-lỗi)
7. [verify: service không bị gọi](#27-verify-service-không-bị-gọi)
8. [print để xem request và response](#28-print-để-xem-request-và-response)
9. [Nên kiểm tra những gì](#29-nên-kiểm-tra-những-gì)
10. [Câu hỏi ôn tập](#210-câu-hỏi-ôn-tập)

---

## 2.1 Các nhóm kiểm tra

Mọi thứ nằm trong `MockMvcResultMatchers`:

| Kiểm tra | Ví dụ |
|---|---|
| Mã trạng thái | `status().isOk()`, `status().isCreated()`, `status().is(422)` |
| Header | `header().string("Location", "...")`, `header().exists("ETag")` |
| Kiểu nội dung | `content().contentType(MediaType.APPLICATION_JSON)` |
| Thân dạng chuỗi | `content().string("...")` |
| Thân JSON so sánh cả khối | `content().json("{\"id\":1}")` |
| Một giá trị trong JSON | `jsonPath("$.name").value("Bàn phím")` |

---

## 2.2 jsonPath

JsonPath là ngôn ngữ chỉ vị trí trong JSON, giống XPath cho XML:

| Biểu thức | Nghĩa |
|---|---|
| `$` | Gốc |
| `$.name` | Trường `name` của gốc |
| `$.items[0].price` | `price` của phần tử đầu trong `items` |
| `$[1]` | Phần tử thứ hai khi gốc là mảng |
| `$[*].name` | `name` của mọi phần tử |
| `$.errors.length()` | Số phần tử |

Các cách so sánh:

```java
jsonPath("$.price").value(450000)          // bằng
jsonPath("$.note").doesNotExist()          // không có trường này
jsonPath("$.note").isEmpty()               // null, chuỗi rỗng, mảng rỗng
jsonPath("$.name").value(startsWith("Bàn"))  // dùng Hamcrest matcher
```

---

## 2.3 Danh sách

```java
@Test
void listHasTwoItems() throws Exception {
    given(service.all()).willReturn(List.of(
            new ProductService.Product(1L, "A", 1), new ProductService.Product(2L, "B", 2)));
    mvc.perform(get("/t/products"))
       .andExpect(jsonPath("$", hasSize(2)))
       .andExpect(jsonPath("$[*].name", contains("A", "B")))
       .andExpect(jsonPath("$[1].price").value(2));
}
```

Kết quả thật: qua. `hasSize`, `contains` là Hamcrest matcher, import tĩnh từ `org.hamcrest.Matchers`. `contains` kiểm tra cả thứ tự; muốn bỏ qua thứ tự thì dùng `containsInAnyOrder`.

---

## 2.4 Khi test thất bại

Cố ý viết sai giá trị mong đợi:

```java
mvc.perform(get("/t/products/1")).andExpect(jsonPath("$.price").value(500000));
```

Kết quả thật:

```text
[ERROR] TestedControllerWebMvcTest.deliberatelyWrong:84 JSON path "$.price" expected:<500000> but was:<450000>
[ERROR] Tests run: 9, Failures: 1, Errors: 0, Skipped: 0
[ERROR] Failed to execute goal ...maven-surefire-plugin:3.5.6:test ... There are test failures.
```

Thông báo chỉ rõ đường dẫn JSON, giá trị mong đợi, giá trị thật, và dòng code. Build thất bại, nên code lỗi không thể được đóng gói.

Mẹo học: luôn thấy một test **thất bại** trước khi tin nó. Một test chưa bao giờ đỏ có thể là test không kiểm tra gì cả.

---

## 2.5 Mã 201 và Location

```java
@Test
void createReturns201WithLocation() throws Exception {
    given(service.create("Chuột", 200000)).willReturn(new ProductService.Product(5L, "Chuột", 200000));

    mvc.perform(post("/t/products").contentType(MediaType.APPLICATION_JSON)
            .content("""
                    {"name":"Chuột","price":200000}
                    """))
       .andExpect(status().isCreated())
       .andExpect(header().string("Location", "http://localhost/t/products/5"))
       .andExpect(jsonPath("$.id").value(5));
}
```

Kết quả thật: qua. Trong MockMvc, máy chủ giả có tên `localhost` và không có cổng, nên `Location` là `http://localhost/t/products/5`. Ở ghi chú 3 với máy chủ thật, cổng xuất hiện trong URL.

`given(service.create("Chuột", 200000))` chỉ khớp khi controller gọi đúng với hai giá trị đó. Đây cũng là cách gián tiếp kiểm tra controller chuyển dữ liệu từ request sang service đúng.

---

## 2.6 Kiểm tra lỗi

```java
@Test
void getMissingReturnsProblemDetail() throws Exception {
    given(service.find(9L)).willThrow(new ProductService.NotFound(9));

    mvc.perform(get("/t/products/9"))
       .andExpect(status().isNotFound())
       .andExpect(content().contentType(MediaType.APPLICATION_PROBLEM_JSON))
       .andExpect(jsonPath("$.code").value("PRODUCT_NOT_FOUND"))
       .andExpect(jsonPath("$.detail").value("Không tìm thấy sản phẩm 9"));
}
```

Kết quả thật: qua. Advice được nạp trong `@WebMvcTest`, nên test này kiểm tra luôn phần xử lý lỗi của phần 04. Mock **ném** ngoại lệ thay vì trả giá trị: `willThrow`.

Lỗi là một phần của hợp đồng API, phần 04 đã nói vậy. Mỗi mã lỗi trong tài liệu API nên có ít nhất một test.

---

## 2.7 verify: service không bị gọi

```java
@Test
void createInvalidReturns400AndNeverCallsService() throws Exception {
    mvc.perform(post("/t/products").contentType(MediaType.APPLICATION_JSON)
            .content("{\"name\":\"\",\"price\":-1}"))
       .andExpect(status().isBadRequest());
    verify(service, never()).create(anyString(), anyLong());
}
```

Kết quả thật: qua. Ngoài mã 400, test còn khẳng định dữ liệu sai **không bao giờ chạm tới** service. Đây là điều phần 03 hứa: validation chặn ở cửa vào. Nếu ai đó lỡ xóa `@Valid`, test này đỏ.

---

## 2.8 print để xem request và response

Thêm `.andDo(print())` để in toàn bộ request và response ra console. Kết quả thật, rút gọn:

```text
MockHttpServletResponse:
           Status = 201
          Headers = [Location:"http://localhost/t/products/5", Content-Type:"application/json"]
             Body = {"id":5,"name":"Chu?t","price":200000}
```

Dữ liệu vẫn đúng, test vẫn qua. `Chu?t` chỉ là do console Windows in ký tự tiếng Việt sai. Dùng `print()` khi gỡ lỗi, rồi xóa đi để log của test gọn.

---

## 2.9 Nên kiểm tra những gì

Với mỗi endpoint, một bộ test tối thiểu:

| Trường hợp | Kiểm tra |
|---|---|
| Thành công | Mã, các trường quan trọng của JSON, header như `Location`, `ETag` |
| Validation | 400, trường sai có trong `errors`, service không bị gọi |
| Không tìm thấy | 404, `code` của ProblemDetail |
| Lỗi nghiệp vụ | 409, 422 tương ứng |
| Tham số | Giá trị biên của `page`, `size` |

Không cần kiểm tra mọi trường của JSON trong mọi test. Kiểm tra những gì test đó đang nói tới. Quá nhiều kiểm tra làm test vỡ vì những thay đổi không liên quan.

---

## 2.10 Câu hỏi ôn tập

1. Kể sáu nhóm kiểm tra của `MockMvcResultMatchers`.
2. Viết biểu thức jsonPath cho tên của phần tử thứ ba trong mảng `items`.
3. Kiểm tra một danh sách có đúng hai phần tử và tên theo thứ tự thế nào?
4. Vì sao nên thấy test thất bại trước khi tin nó?
5. Vì sao `Location` trong MockMvc không có số cổng?
6. Test validation nên kiểm tra thêm gì ngoài mã 400? Viết dòng `verify` tương ứng.
