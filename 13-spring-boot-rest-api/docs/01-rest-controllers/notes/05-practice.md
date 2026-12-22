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

Đặt code của phần này trong package `com.backend.springbootrestapi.rest`, mọi đường dẫn bắt đầu bằng `/rest`.

```text
src/main/java/com/backend/springbootrestapi/
└── rest/
    ├── theory/
    │   ├── Product.java
    │   ├── CreateProduct.java
    │   ├── ProductStore.java
    │   ├── ProductController.java
    │   ├── HeaderController.java
    │   └── PageController.java
    └── exercises/
        ├── Ex01BookController.java
        ├── ...
        └── Ex10BrokenController.java
http/
├── products.http
└── body-create.json
```

Quy tắc đặt tên và tổ chức:

- Dữ liệu lưu trong bộ nhớ bằng `ConcurrentHashMap` và `AtomicLong` cho id. Cơ sở dữ liệu thật để dành cho module 14 và 15.
- Tách `ProductStore` thành một `@Component` riêng thay vì để map trong controller, để controller chỉ lo phần HTTP.
- Thư mục `http` ở gốc dự án chứa file `.http` của IntelliJ và các file JSON dùng làm thân request.

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `Product.java`, `CreateProduct.java` | Ghi chú 3 | Record cho tài nguyên và cho thân request |
| `ProductStore.java` | Ghi chú 4 | `findAll`, `findById` trả `Optional`, `save`, `deleteById` trả `boolean` |
| `ProductController.java` | Ghi chú 2, 3, 4 | Đủ năm thao tác `GET` danh sách, `GET` một, `POST`, `PUT`, `DELETE`, lọc bằng `@RequestParam` |
| `HeaderController.java` | Ghi chú 3 | `@RequestHeader` bắt buộc và tùy chọn |
| `PageController.java` | Ghi chú 2 | `@Controller` trả chuỗi, so với có `@ResponseBody` |
| `products.http` | Mọi ghi chú | Một request cho mỗi trường hợp thành công và mỗi lỗi 400, 404, 405, 406, 415 |

File `.http` của IntelliJ, mỗi request ngăn cách bằng `###`:

```text
### Tạo sản phẩm
POST http://localhost:8080/rest/products
Content-Type: application/json

{"name": "Chuột không dây", "price": 250000, "category": "accessory"}

### Sai phương thức
PATCH http://localhost:8080/rest/products/1
```

---

## 5.3 Lỗi thường gặp khi chạy

| Thông báo hoặc hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| 404 dù method có chạy | Dùng `@Controller` thay vì `@RestController` | Ghi chú 2 |
| 404 khi gọi kèm `/` ở cuối | Spring 6 không khớp dấu `/` cuối | Bỏ dấu `/` ở client |
| `Ambiguous mapping` lúc khởi động | Hai method cùng đường dẫn và phương thức | Đổi đường dẫn hoặc thêm `params`, `headers` |
| 415 khi gửi JSON | Thiếu `Content-Type: application/json` | Thêm header |
| 400 `Invalid UTF-8 middle byte` | Gõ JSON có dấu thẳng trong lệnh trên Windows | Gửi từ file bằng `--data-binary @file.json` |
| 500 `Optional long parameter ... primitive type` | `required = false` với kiểu nguyên thủy | Dùng `Long` hoặc `defaultValue` |
| Giá bằng 0 dù không gửi giá | Trường thiếu nhận giá trị mặc định của Java | Phần 03 |

---

## 5.4 Cách chạy

Chạy ứng dụng như phần 00, rồi gọi bằng file `.http` trong IntelliJ hoặc bằng `curl`. Trên PowerShell dùng `curl.exe`:

```powershell
curl.exe -i localhost:8080/rest/products
curl.exe -i -X POST localhost:8080/rest/products -H "Content-Type: application/json" --data-binary "@http/body-create.json"
curl.exe -v localhost:8080/rest/products/1
```

Muốn xem Spring chọn method nào cho mỗi request, bật log:

```properties
logging.level.org.springframework.web=DEBUG
```

---

## 5.5 Bài tập

1. **Sách:** viết `Ex01BookController` quản lý sách với `id`, `title`, `author`, `year`, đủ năm thao tác. Kiểm tra mã trạng thái của từng thao tác theo bảng ở mục 4.8 của ghi chú 4.
2. **Lọc nhiều điều kiện:** thêm vào `GET /rest/books` các tham số tùy chọn `author`, `fromYear`, `toYear`. Thử kết hợp nhiều tham số và trường hợp không có tham số nào. Danh sách rỗng phải là 200 với `[]`.
3. **Danh sách id:** viết `GET /rest/books/by-ids` nhận danh sách id theo cả hai cách gửi. Id không tồn tại thì bỏ qua.
4. **Header:** viết endpoint đọc header bắt buộc `X-Tenant` và header tùy chọn `Accept-Language`. Gọi thiếu `X-Tenant`, ghi lại mã và dòng log.
5. **Đường dẫn cố định và biến:** viết `GET /rest/books/{id}` và `GET /rest/books/latest`. Chứng minh thứ tự khai báo method không ảnh hưởng. Thêm ràng buộc `{id:\\d+}` và gọi `/rest/books/abc`, so sánh mã nhận được với khi không có ràng buộc.
6. **201 và Location:** tạo sách mới, lấy giá trị `Location` trong response rồi gọi `GET` theo đúng địa chỉ đó.
7. **Bộ sưu tập lỗi:** với một endpoint `POST`, tạo đủ các request gây ra 400 thiếu thân, 400 JSON hỏng, 400 sai kiểu, 405, 406, 415. Ghi lại dòng `Resolved` tương ứng trong log.
8. **Trường thừa và thiếu:** gửi sách thiếu `year` với `year` khai báo là `int`, rồi đổi sang `Integer`. Gửi kèm trường `isbn` không có trong record. Ghi lại kết quả và giải thích.
9. **Việc chạy nền:** viết `POST /rest/books/export` trả 202 kèm thân có mã công việc, và `GET /rest/books/export/{jobId}` trả trạng thái. Công việc hoàn thành sau năm giây.
10. **Tìm lỗi:** controller dưới đây có đúng năm lỗi về mapping, đọc tham số và mã trạng thái. Tìm và sửa cả năm.

```java
@Controller
@RequestMapping("/rest/notes/")
public class Ex10BrokenController {
    private final Map<Long, String> notes = new ConcurrentHashMap<>();
    private final AtomicLong seq = new AtomicLong();

    @GetMapping("{id}")
    public String get(@PathVariable long id) {
        return notes.get(id);
    }

    @GetMapping
    public List<String> list(@RequestParam(required = false) int limit) {
        return notes.values().stream().limit(limit == 0 ? 100 : limit).toList();
    }

    @PostMapping
    public String create(@RequestParam String text) {
        notes.put(seq.incrementAndGet(), text);
        return "created";
    }
}
```

Gợi ý: loại controller, dấu `/` trong tiền tố, trả `null` khi không tìm thấy, kiểu nguyên thủy với `required = false`, dữ liệu tạo mới nên đi qua đâu và trả mã gì.

---

## 5.6 Tự kiểm tra

Sau khi hoàn thành, bạn nên tự trả lời được mà không cần xem tài liệu:

- Cấu trúc của request và response HTTP, ý nghĩa của các nhóm mã trạng thái.
- Phương thức nào an toàn, phương thức nào idempotent, và hệ quả khi gửi lại.
- Cách Spring chọn method cho một request, và vì sao có 404, 405, 406.
- Cách lấy dữ liệu từ đường dẫn, chuỗi truy vấn, header, thân, và lỗi tương ứng khi thiếu hoặc sai.
- Chọn mã trạng thái đúng cho từng thao tác, dùng `ResponseEntity`, `Location`, 204.
