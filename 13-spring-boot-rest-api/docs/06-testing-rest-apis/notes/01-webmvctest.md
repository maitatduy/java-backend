# 1. @WebMvcTest và MockMvc

## Mục lục

1. [Vì sao test API bằng code](#11-vì-sao-test-api-bằng-code)
2. [spring-boot-starter-test](#12-spring-boot-starter-test)
3. [Controller cần test](#13-controller-cần-test)
4. [@WebMvcTest](#14-webmvctest)
5. [Những gì được nạp](#15-những-gì-được-nạp)
6. [@MockitoBean](#16-mockitobean)
7. [MockMvc](#17-mockmvc)
8. [Chạy test](#18-chạy-test)
9. [Câu hỏi ôn tập](#19-câu-hỏi-ôn-tập)

---

## 1.1 Vì sao test API bằng code

Từ phần 00 tới phần 05, mọi thứ được kiểm tra bằng `curl`: chạy ứng dụng, gõ lệnh, nhìn kết quả bằng mắt. Cách đó có ba vấn đề:

- Phải làm lại bằng tay sau mỗi lần sửa code.
- Mắt người bỏ sót: một trường đổi tên, mã 200 thành 201, ai để ý?
- Không chạy được trong CI ở module 30.

Test tự động biến mỗi lệnh `curl` thành một đoạn code chạy được hàng trăm lần mỗi ngày, và **báo lỗi** khi kết quả khác mong đợi.

---

## 1.2 spring-boot-starter-test

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>
```

Một starter kéo về đủ bộ: JUnit 5, Mockito, AssertJ, Hamcrest, JsonPath, Spring Test, Spring Boot Test. Project tạo từ Spring Initializr luôn có sẵn starter này.

---

## 1.3 Controller cần test

```java
@RestController
@RequestMapping("/t/products")
public class TestedController {
    public record CreateRequest(@NotBlank String name, @NotNull @Positive Long price) {}

    private final ProductService service;
    public TestedController(ProductService service) { this.service = service; }

    @GetMapping("/{id}")
    public ProductService.Product get(@PathVariable long id) { return service.find(id); }

    @PostMapping
    public ResponseEntity<ProductService.Product> create(@Valid @RequestBody CreateRequest r) {
        ProductService.Product p = service.create(r.name(), r.price());
        return ResponseEntity.created(ServletUriComponentsBuilder.fromCurrentRequest()
                .path("/{id}").buildAndExpand(p.id()).toUri()).body(p);
    }
}
```

Kèm một advice kế thừa `ResponseEntityExceptionHandler`, đổi `ProductService.NotFound` thành ProblemDetail 404 có `"code":"PRODUCT_NOT_FOUND"`, như phần 04.

Controller có một phụ thuộc là `ProductService`. Test controller nghĩa là kiểm tra phần **web**: đường dẫn, đọc JSON, validation, mã trạng thái, header, JSON trả về, xử lý lỗi. Nghiệp vụ trong service được test riêng.

---

## 1.4 @WebMvcTest

```java
@WebMvcTest(TestedController.class)
class TestedControllerWebMvcTest {
    @Autowired MockMvc mvc;
    @MockitoBean ProductService service;
    ...
}
```

`@WebMvcTest` là một **test lát cắt**, slice test: chỉ dựng phần Spring MVC của ứng dụng, không dựng toàn bộ. Không có máy chủ Tomcat thật, request được gửi qua `MockMvc` vào thẳng `DispatcherServlet`.

Đưa tên controller vào `@WebMvcTest(TestedController.class)` để chỉ nạp controller đó. Bỏ trống thì nạp mọi controller, và phải mock phụ thuộc của tất cả.

---

## 1.5 Những gì được nạp

Kết quả thật, in từ trong một test lát cắt và một test nạp toàn bộ ứng dụng:

```text
SLICE beans=115 controllers=[testedController] advices=[testedAdvice] hasService=1 serviceIsMock=true
SECONDIT                                                     beans=349
```

| Được nạp | Không được nạp |
|---|---|
| Controller được chỉ định | Controller khác |
| `@RestControllerAdvice` | `@Service`, `@Repository`, `@Component` thường |
| Jackson, bộ chuyển đổi, validation | Cơ sở dữ liệu |
| Filter, `WebMvcConfigurer` | Máy chủ web thật |

Riêng dòng filter và `WebMvcConfigurer` là theo tài liệu Spring Boot. Các dòng còn lại thấy được trong kết quả thật ở trên và trong các test của ghi chú 2: validation và Jackson chạy, advice trả ProblemDetail.

115 bean thay vì 349. Ít bean hơn thì khởi động nhanh hơn, ghi chú 4 có số đo.

---

## 1.6 @MockitoBean

Service không được nạp, nhưng controller cần nó qua constructor. Bỏ `@MockitoBean` đi, kết quả thật:

```text
Failed to load ApplicationContext for [WebMergedContextConfiguration ... testClass = ...NoMockWebMvcTest ...]
...
NoSuchBeanDefinitionException: No qualifying bean of type '...lab06.ProductService' available:
expected at least 1 bean which qualifies as autowire candidate.
```

`@MockitoBean` tạo một đối tượng giả bằng Mockito và **đặt nó vào context** thay cho bean thật. Kết quả thật: `serviceIsMock=true`. Trong test, bạn quyết định mock trả về gì:

```java
given(service.find(1L)).willReturn(new ProductService.Product(1L, "Bàn phím", 450000));
given(service.find(9L)).willThrow(new ProductService.NotFound(9));
```

Method chưa được dạy thì mock trả giá trị mặc định: `null`, `0`, danh sách rỗng.

`@MockitoBean` thuộc Spring Framework 6.2, có từ Spring Boot 3.4. Code cũ dùng `@MockBean` của Spring Boot, đã bị đánh dấu ngừng hỗ trợ từ bản 3.4 và theo tài liệu sẽ bị xóa ở Spring Boot 4.

---

## 1.7 MockMvc

```java
@Test
void getReturnsProduct() throws Exception {
    given(service.find(1L)).willReturn(new ProductService.Product(1L, "Bàn phím", 450000));

    mvc.perform(get("/t/products/1"))
       .andExpect(status().isOk())
       .andExpect(content().contentType(MediaType.APPLICATION_JSON))
       .andExpect(jsonPath("$.id").value(1))
       .andExpect(jsonPath("$.name").value("Bàn phím"))
       .andExpect(jsonPath("$.price").value(450000));
}
```

Ba phần, giống mọi test:

| Phần | Code |
|---|---|
| Chuẩn bị | `given(...).willReturn(...)` |
| Thực hiện | `mvc.perform(get(...))` |
| Kiểm tra | `.andExpect(...)` |

`get`, `post`, `put`, `patch`, `delete` lấy từ `MockMvcRequestBuilders`. Gửi thân JSON:

```java
mvc.perform(post("/t/products")
        .contentType(MediaType.APPLICATION_JSON)
        .content("""
                {"name":"Chuột","price":200000}
                """))
```

Text block của Java 15 trở lên giúp viết JSON không cần thoát dấu nháy.

Theo tài liệu Spring Framework 6.2, còn có `MockMvcTester` viết kiểm tra theo phong cách AssertJ. Ghi chú này dùng cách viết `perform` và `andExpect` vì nó phổ biến nhất trong code hiện có.

---

## 1.8 Chạy test

```powershell
.\mvnw.cmd test
.\mvnw.cmd test -Dtest=TestedControllerWebMvcTest
```

Kết quả thật với năm test trong lớp:

```text
Tests run: 5, Failures: 0, Errors: 0, Skipped: 0
```

`mvn package` cũng chạy test trước khi đóng gói. Thêm `-DskipTests` để bỏ qua, như lúc chạy thử nghiệm ở các phần trước, nhưng đừng bỏ qua trong CI.

---

## 1.9 Câu hỏi ôn tập

1. Test lát cắt là gì? `@WebMvcTest` nạp gì và không nạp gì?
2. Vì sao nên ghi rõ `@WebMvcTest(TestedController.class)`?
3. Bỏ `@MockitoBean` cho service thì test báo lỗi gì? Vì sao?
4. `@MockitoBean` và `@MockBean` khác nhau thế nào?
5. Ba phần của một test MockMvc là gì?
6. Request trong `@WebMvcTest` có đi qua mạng không?
