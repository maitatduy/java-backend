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

Đặt code của phần này trong package `com.backend.springbootrestapi.design`, mọi đường dẫn bắt đầu bằng `/api/v1`.

```text
src/main/java/com/backend/springbootrestapi/
└── design/
    ├── theory/
    │   ├── product/
    │   │   ├── ProductController.java
    │   │   ├── ProductService.java
    │   │   ├── Product.java
    │   │   ├── CreateProductRequest.java
    │   │   ├── ReplaceProductRequest.java
    │   │   └── ProductResponse.java
    │   ├── common/
    │   │   └── PageResponse.java
    │   └── EtagConfig.java
    └── exercises/
        ├── Ex01...java
        └── Ex10BrokenDesignController.java
```

Quy tắc đặt tên và tổ chức:

- Một controller cho một tài nguyên, đặt tên theo danh từ số ít: `ProductController` phục vụ `/api/v1/products`.
- Lưu dữ liệu trong `ConcurrentHashMap` của service cho tới module 15. Service giữ số phiên bản cho mỗi sản phẩm.
- `PageResponse` dùng chung cho mọi danh sách, đặt ở package `common`.

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `ProductController.java` | Ghi chú 1, 2 | Đủ năm thao tác với mã trạng thái đúng, `Location` khi tạo, `PATCH` nhận `merge-patch+json` |
| `ProductService.java` | Ghi chú 3, 4 | Lọc, sắp xếp có tiêu chí phụ, phân trang, tăng phiên bản khi sửa, kiểm tra phiên bản |
| `PageResponse.java` | Ghi chú 4 | `content`, `page`, `size`, `totalElements`, `totalPages` |
| `EtagConfig.java` | Ghi chú 3 | `ShallowEtagHeaderFilter` cho đường dẫn danh sách |

Gợi ý khi viết:

- Kiểm tra phiên bản và ghi trong service bằng `ConcurrentHashMap.compute` để thao tác nguyên tử.
- Ném `PreconditionFailedException` từ service và đổi thành 412 trong advice của phần 04, thay vì trả `ResponseEntity` 412 ngay trong controller.

---

## 5.3 Lỗi thường gặp khi chạy

| Thông báo hoặc hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| Gửi lại `POST` tạo hai bản ghi | `POST` không idempotent | Idempotency key, ghi chú 2 |
| `PUT` làm mất trường | `PUT` thay toàn bộ, client gửi thiếu | Validate đủ trường |
| `PATCH` không xóa được trường | Dùng DTO và bỏ qua `null` | JSON Merge Patch với `JsonNode` |
| 415 khi gọi `PATCH` | Gửi `application/json` cho endpoint `consumes = "application/merge-patch+json"` | Đổi `Content-Type` |
| 412 dù không ai khác sửa | ETag thiếu dấu nháy kép, so sánh `"3"` với `3` | Thống nhất định dạng |
| Không bao giờ nhận 304 | Client không gửi `If-None-Match`, hoặc filter chưa đăng ký đúng đường dẫn | Ghi chú 3 |
| Một phần tử xuất hiện ở hai trang | Sắp xếp không xác định | Thêm `id` làm tiêu chí phụ |
| Server chậm khi `size` lớn | Không giới hạn `size` | `@Max(100)` |

---

## 5.4 Cách chạy

Chạy ứng dụng như phần 00. Xem header của response:

```powershell
curl.exe -s -D - -o NUL localhost:8080/api/v1/products/3
```

Đóng vai hai người cùng sửa, mở hai cửa sổ PowerShell và gửi cùng `If-Match`:

```powershell
curl.exe -s -X PUT localhost:8080/api/v1/products/3 -H "Content-Type: application/json" -H 'If-Match: \"6\"' -d '{\"name\":\"A\",\"price\":1}'
```

Trong Windows PowerShell 5.1, chuỗi JSON đặt trong nháy đơn và dấu nháy kép bên trong viết là `\"`.

Gửi JSON Merge Patch:

```powershell
curl.exe -s -X PATCH localhost:8080/api/v1/products/3 -H "Content-Type: application/merge-patch+json" -d '{\"note\":null}'
```

---

## 5.5 Bài tập

1. **Đặt lại URL:** cho danh sách endpoint `GET /getUsers`, `POST /user/create`, `GET /user/delete?id=5`, `POST /updateUserEmail`, `GET /orders/byCustomer?customerId=7`, `POST /cancelOrder?id=12`. Viết lại theo quy tắc của ghi chú 1 và giải thích từng thay đổi.
2. **Idempotency:** gửi mỗi phương thức `POST`, `PUT`, `PATCH`, `DELETE` hai lần với cùng thân. Lập bảng trạng thái sau lần một và lần hai, đánh dấu phương thức nào idempotent.
3. **Idempotency key:** thêm header `Idempotency-Key` cho `POST /api/v1/orders`. Request trùng khóa trả lại đúng response cũ, mã 201 và cùng `Location`. Chứng minh gửi ba lần chỉ tạo một đơn.
4. **PUT và validation:** cho `PUT` dùng `ReplaceProductRequest` có `@NotBlank`, `@NotNull` cho mọi trường. Gửi thiếu trường và xác nhận nhận 400 thay vì làm mất dữ liệu.
5. **Merge Patch:** viết `PATCH` theo RFC 7396 cho sản phẩm có trường `note` không bắt buộc. Kiểm tra ba trường hợp: không gửi `note`, gửi giá trị, gửi `null`. So sánh với cách bỏ qua `null`.
6. **Khóa lạc quan:** thêm `ETag` cho `GET` và kiểm tra `If-Match` cho `PUT`, `PATCH`, `DELETE`. Tái hiện tình huống hai người sửa ở ghi chú 3 và ghi lại mã trạng thái.
7. **Bắt buộc If-Match:** trả 428 khi thiếu `If-Match`. Viết ProblemDetail cho cả 412 và 428 qua advice của phần 04.
8. **304:** đăng ký `ShallowEtagHeaderFilter` cho danh sách. Ghi lại kích thước response lần đầu và lần gửi `If-None-Match`. Sửa một sản phẩm rồi gửi lại cùng ETag, giải thích kết quả.
9. **Phân trang và lọc:** viết `GET /api/v1/products` với `page`, `size` giới hạn 1 tới 100, `sort` chỉ nhận `id`, `name`, `price`, lọc theo `category` và khoảng giá. Chứng minh không phần tử nào xuất hiện ở hai trang khi sắp theo giá có nhiều sản phẩm cùng giá.
10. **Tìm lỗi:** đoạn code dưới đây có đúng năm lỗi về thiết kế API. Tìm và sửa cả năm.

```java
@RestController
@RequestMapping("/api/v1")
public class Ex10BrokenDesignController {

    @GetMapping("/getProducts")
    public List<Product> all() {
        return service.findAll();
    }

    @PostMapping("/products")
    public Product create(@RequestBody CreateProductRequest req) {
        return service.create(req);
    }

    @GetMapping("/products/{id}/delete")
    public void delete(@PathVariable long id) {
        service.delete(id);
    }

    @GetMapping("/products/{id}")
    public ResponseEntity<Product> get(@PathVariable long id) {
        return service.find(id).map(ResponseEntity::ok)
                .orElse(ResponseEntity.ok().build());
    }
}
```

Gợi ý: tên đường dẫn, phân trang, mã trạng thái và header khi tạo, phương thức của thao tác xóa, mã trạng thái khi không tìm thấy.

---

## 5.6 Tự kiểm tra

Sau khi hoàn thành, bạn nên tự trả lời được mà không cần xem tài liệu:

- Cách đặt URL cho tập hợp, phần tử, quan hệ cha con và hành động không phải CRUD.
- Phương thức nào an toàn, phương thức nào idempotent, và làm sao để `POST` an toàn khi thử lại.
- Khác biệt giữa `PUT`, `PATCH` kiểu bỏ qua `null` và JSON Merge Patch.
- Cách dùng `ETag`, `If-Match`, `If-None-Match` để chống mất cập nhật và tiết kiệm băng thông.
- Cách thiết kế phân trang, sắp xếp, lọc an toàn, và khi nào cần tăng phiên bản API.
