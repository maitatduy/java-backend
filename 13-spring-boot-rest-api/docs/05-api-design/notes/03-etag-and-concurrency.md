# 3. ETag và cập nhật đồng thời

## Mục lục

1. [Mất cập nhật](#31-mất-cập-nhật)
2. [ETag](#32-etag)
3. [If-Match và 412](#33-if-match-và-412)
4. [Chạy thử hai người cùng sửa](#34-chạy-thử-hai-người-cùng-sửa)
5. [Bắt buộc If-Match](#35-bắt-buộc-if-match)
6. [If-None-Match và 304](#36-if-none-match-và-304)
7. [ShallowEtagHeaderFilter](#37-shallowetagheaderfilter)
8. [Câu hỏi ôn tập](#38-câu-hỏi-ôn-tập)

---

## 3.1 Mất cập nhật

Hai nhân viên cùng mở trang sửa sản phẩm 3:

```text
09:00  An   GET /products/3   -> giá 300000, tồn kho 10
09:00  Bình GET /products/3   -> giá 300000, tồn kho 10
09:01  An   PUT /products/3   giá 350000, tồn kho 10          lưu
09:02  Bình PUT /products/3   giá 300000, tồn kho 8           lưu, giá của An mất
```

Không ai nhận được lỗi. Thay đổi của An bị ghi đè lặng lẽ. Đây là **lost update**, mất cập nhật. Module 00-sql gọi đây là một bất thường của giao dịch, và cách sửa ở tầng HTTP cũng giống tầng cơ sở dữ liệu: **khóa lạc quan**, kiểm tra phiên bản trước khi ghi.

---

## 3.2 ETag

`ETag` là header response chứa một định danh cho **phiên bản** hiện tại của tài nguyên:

```java
@GetMapping("/{id}")
public ResponseEntity<Product> get(@PathVariable long id) {
    Product p = store.get(id);
    if (p == null) return ResponseEntity.notFound().build();
    return ResponseEntity.ok().eTag("\"" + p.version() + "\"").body(p);
}
```

Kết quả thật:

```text
> curl -I /api/v1/products/3
HTTP/1.1 200
ETag: "3"
```

- Giá trị nằm trong dấu nháy kép theo chuẩn. Theo tài liệu Spring, `ResponseEntity.eTag` tự thêm nháy nếu thiếu.
- Lấy từ một số phiên bản tăng mỗi lần sửa. Ở module 15, cột `@Version` của JPA đảm nhận việc này.
- Có thể dùng thời điểm sửa cuối hoặc mã băm nội dung, miễn là đổi mỗi khi tài nguyên đổi.

---

## 3.3 If-Match và 412

Client gửi lại ETag đã đọc trong header `If-Match` khi sửa. Server so sánh với phiên bản hiện tại:

```java
@PutMapping("/{id}")
public ResponseEntity<Product> put(@PathVariable long id, @RequestBody ProductInput in,
                                   @RequestHeader(value = "If-Match", required = false) String ifMatch) {
    Product old = store.get(id);
    if (old == null) return ResponseEntity.notFound().build();
    if (ifMatch != null && !ifMatch.equals("\"" + old.version() + "\""))
        return ResponseEntity.status(HttpStatus.PRECONDITION_FAILED).build();
    ...
}
```

| Tình huống | Mã |
|---|---|
| `If-Match` khớp phiên bản hiện tại | 200, lưu, trả `ETag` mới |
| `If-Match` cũ, người khác đã sửa | **412 Precondition Failed** |
| Tài nguyên không tồn tại | 404 |

Kiểm tra và ghi phải là một thao tác nguyên tử. Ví dụ ở đây dùng một `Map` trong bộ nhớ nên chưa nguyên tử. Ở module 15, `UPDATE ... WHERE id = ? AND version = ?` của JPA làm việc đó trong cơ sở dữ liệu.

---

## 3.4 Chạy thử hai người cùng sửa

Cả hai đọc cùng ETag `"6"`, rồi lần lượt `PUT`. Kết quả thật:

```text
current etag "6"
> An   PUT /api/v1/products/3  If-Match: "6"  {"name":"A",...}
{"id":3,"name":"A","price":1,"category":"mouse","note":null,"version":7}  [200]

> Bình PUT /api/v1/products/3  If-Match: "6"  {"name":"B",...}
  [412]
```

Bình không ghi đè được. Giao diện nhận 412, báo "sản phẩm đã được người khác sửa", tải lại bản mới và cho Bình xem trước khi sửa tiếp.

Trả 412 với thân ProblemDetail ở phần 04 giúp giao diện hiển thị thông báo rõ ràng.

---

## 3.5 Bắt buộc If-Match

Ví dụ ở trên cho phép bỏ `If-Match`, khi đó ghi đè vô điều kiện. Client quên gửi header là quay lại lỗi mất cập nhật. Với tài nguyên quan trọng, có thể **bắt buộc**:

```java
if (ifMatch == null) return ResponseEntity.status(HttpStatus.PRECONDITION_REQUIRED).build();   // 428
```

Mã 428 Precondition Required được định nghĩa trong RFC 6585 cho đúng mục đích này.

Áp dụng giống hệt cho `PATCH` và `DELETE`.

---

## 3.6 If-None-Match và 304

ETag còn dùng cho chiều đọc. Client đã có bản cũ, gửi kèm `If-None-Match` với ETag của bản đó. Nếu chưa đổi, server trả **304 Not Modified** không có thân, client dùng lại bản trong bộ nhớ đệm:

```text
lần 1: GET /products              -> 200, thân 250 byte, ETag "0a2d..."
lần 2: GET /products
       If-None-Match: "0a2d..."   -> 304, không thân
```

Tiết kiệm băng thông, đặc biệt cho ứng dụng di động gọi lại cùng danh sách nhiều lần.

---

## 3.7 ShallowEtagHeaderFilter

Spring có sẵn filter tự tính ETag bằng mã băm thân response và tự trả 304:

```java
@Bean
FilterRegistrationBean<ShallowEtagHeaderFilter> etag() {
    var r = new FilterRegistrationBean<>(new ShallowEtagHeaderFilter());
    r.addUrlPatterns("/api/v1/products");
    return r;
}
```

Kết quả thật:

```text
> GET /api/v1/products?size=2
HTTP/1.1 200
ETag: "0a2de4f728b3d08caaa3f290b90fa88e1"
Content-Length: 250

> GET /api/v1/products?size=2   If-None-Match: "0a2de4f728b3d08caaa3f290b90fa88e1"
HTTP/1.1 304
ETag: "0a2de4f728b3d08caaa3f290b90fa88e1"
```

Không phải sửa controller nào. Nhưng chữ "shallow", nông, có lý do:

- Server vẫn chạy controller, vẫn truy vấn cơ sở dữ liệu, vẫn dựng đủ JSON rồi mới băm. Chỉ tiết kiệm **băng thông**, không tiết kiệm công xử lý.
- ETag là mã băm thân, không gắn với phiên bản nghiệp vụ, nên không dùng được cho `If-Match` ở mục 3.3.

Muốn tiết kiệm cả công xử lý, tự tính ETag từ phiên bản như mục 3.2 và kiểm tra trước khi tải dữ liệu. Theo tài liệu Spring, `WebRequest.checkNotModified(etag)` hỗ trợ việc này.

---

## 3.8 Câu hỏi ôn tập

1. Mô tả tình huống mất cập nhật với hai người cùng sửa một sản phẩm.
2. ETag là gì? Lấy giá trị từ đâu?
3. Server làm gì khi nhận `If-Match` cũ? Trả mã gì?
4. Vì sao kiểm tra phiên bản và ghi phải nguyên tử?
5. `If-None-Match` và 304 dùng để làm gì?
6. `ShallowEtagHeaderFilter` tiết kiệm được gì và không tiết kiệm được gì? Vì sao không dùng nó cho `If-Match`?
