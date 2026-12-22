# 4. Cạm bẫy khi đọc và ghi JSON

## Mục lục

1. [Jackson dễ dãi khi đọc số](#41-jackson-dễ-dãi-khi-đọc-số)
2. [null cho kiểu nguyên thủy](#42-null-cho-kiểu-nguyên-thủy)
3. [Chữ hoa chữ thường trong tên trường](#43-chữ-hoa-chữ-thường-trong-tên-trường)
4. [Trường lạ](#44-trường-lạ)
5. [Enum](#45-enum)
6. [Quan hệ hai chiều và vòng lặp vô hạn](#46-quan-hệ-hai-chiều-và-vòng-lặp-vô-hạn)
7. [Bảng tổng hợp](#47-bảng-tổng-hợp)
8. [Câu hỏi ôn tập](#48-câu-hỏi-ôn-tập)

---

## 4.1 Jackson dễ dãi khi đọc số

Record nhận đơn hàng:

```java
public record OrderIn(String product, long quantity, Long discount, Status status, LocalDate deliveryDate) {}
```

Kết quả thật với các giá trị lạ cho `quantity` kiểu `long`:

| Gửi | Kết quả | Mã |
|---|---|---|
| `"quantity":3` | `3` | 200 |
| `"quantity":"3"` | `3`, chuỗi được ép thành số | 200 |
| `"quantity":2.7` | `2`, phần lẻ bị **cắt bỏ** | 200 |
| `"quantity":true` | `Cannot deserialize value of type long from Boolean value` | 400 |

Chuỗi `"3"` thành số là tiện. Nhưng `2.7` lặng lẽ thành `2` là **mất dữ liệu**: khách đặt 2,7 kg hàng, hệ thống ghi 2 kg mà không ai biết. Nếu nghiệp vụ có số lẻ, dùng `BigDecimal`. Nếu muốn từ chối, bật:

```properties
spring.jackson.deserialization.accept-float-as-int=false
```

Kết quả thật sau khi bật, gửi lại `2.7`:

```text
HTTP/1.1 400
Resolved [HttpMessageNotReadableException: JSON parse error: Cannot coerce Floating-point value (2.7) to `long` value ...]
```

---

## 4.2 null cho kiểu nguyên thủy

Kết quả thật:

```text
> -d '{"product":"pen","quantity":null,"discount":null}'
{"product":"pen","quantity":0,"discount":null,...}
```

- `quantity` kiểu `long` nhận `null` thành `0`.
- `discount` kiểu `Long` giữ đúng `null`.

Gửi thiếu hẳn trường `quantity` cũng cho `0` như đã thấy ở phần 01. Server không phân biệt được ba trường hợp: client gửi 0, gửi `null`, hay quên gửi. Quy tắc cho DTO request: **dùng kiểu bọc** `Long`, `Integer`, `Boolean` rồi kiểm tra bằng validation ở phần 03. Muốn Jackson từ chối luôn:

```properties
spring.jackson.deserialization.fail-on-null-for-primitives=true
```

Kết quả thật sau khi bật, gửi `"quantity":null`:

```text
HTTP/1.1 400
Resolved [HttpMessageNotReadableException: JSON parse error: Cannot map `null` into type `long` ...]
```

Với record, cờ này bắt cả trường bị thiếu hẳn: kết quả thật khi gửi `{"product":"pen"}` cũng là 400, vì Jackson phải truyền một giá trị cho tham số `quantity` của constructor. Với class dùng setter, trường thiếu đơn giản là setter không được gọi, field giữ giá trị `0`. Kiểu bọc cộng validation vẫn là cách rõ ràng nhất cho mọi trường hợp.

---

## 4.3 Chữ hoa chữ thường trong tên trường

Kết quả thật:

```text
> -d '{"Product":"pen","QUANTITY":3}'
{"product":null,"quantity":0,...}
```

Jackson phân biệt chữ hoa chữ thường. `Product` không phải `product`, nên bị coi là trường lạ và bỏ qua. Kết hợp với mục 4.2, đơn hàng với số lượng 0 và sản phẩm `null` được tạo thành công, mã 200. Đây là lý do mọi DTO request cần validation.

---

## 4.4 Trường lạ

Mặc định Spring Boot bỏ qua trường lạ, đã thấy ở phần 01. Bật chế độ nghiêm ngặt:

```properties
spring.jackson.deserialization.fail-on-unknown-properties=true
```

Kết quả thật khi client gõ nhầm `prise`:

```text
HTTP/1.1 400
Resolved [HttpMessageNotReadableException: JSON parse error: Unrecognized field "prise"
(class ...JsonController$OrderIn), not marked as ignorable]
```

| | Bỏ qua trường lạ | Báo lỗi trường lạ |
|---|---|---|
| Client gõ sai tên | Lặng lẽ mất dữ liệu | Biết ngay |
| Client cũ gửi trường đã bỏ | Vẫn chạy | Bị 400 |
| Thêm trường mới vào API | Client cũ không ảnh hưởng | Không ảnh hưởng |

Spring Boot chọn bỏ qua để API dễ tiến hóa. Nhiều nhóm bật chế độ nghiêm ngặt cho API nội bộ, nơi họ kiểm soát mọi client.

---

## 4.5 Enum

```java
public enum Status { NEW, PAID, SHIPPED }
```

Kết quả thật:

| Gửi | Kết quả |
|---|---|
| `"status":"PAID"` | `PAID`, 200 |
| `"status":"paid"` | 400: `not one of the values accepted for Enum class: [NEW, SHIPPED, PAID]` |
| `"status":"CANCELLED"` | 400, cùng thông báo |

- Enum phân biệt chữ hoa chữ thường. Muốn chấp nhận cả `paid`: `spring.jackson.mapper.accept-case-insensitive-enums=true`. Kết quả thật sau khi bật: `"status":"paid"` được đọc thành `PAID`, mã 200.
- Thông báo lỗi liệt kê các giá trị hợp lệ, rất có ích cho client. Phần 04 sẽ trả thông báo này về thân response.
- Thêm giá trị enum mới vào response là thay đổi có thể làm hỏng client cũ, nếu client đó dùng `switch` không có nhánh mặc định. Phần 05 bàn về tiến hóa API.

---

## 4.6 Quan hệ hai chiều và vòng lặp vô hạn

Đơn hàng có danh sách dòng hàng, mỗi dòng hàng trỏ ngược về đơn hàng:

```java
public static class Order {
    public Long id = 1L;
    public List<Item> items = new ArrayList<>();
}
public static class Item {
    public String product;
    public Order order;          // trỏ ngược
}
```

Jackson ghi `Order`, vào `items`, vào `Item`, vào `order`, lại vào `items`, mãi mãi. Kết quả thật:

```text
> curl -s -o loop.json -w "code=%{http_code} bytes=%{size_download}" localhost:8080/json/order-loop
code=200 bytes=17334
```

```text
{"id":1,"items":[{"product":"Bàn phím","order":{"id":1,"items":[{"product":"Bàn phím","order":{"id
...
}]}}]}}]}}]}}]}}]}}]}}]}}]}}]}}]}}]}}]}}]}}]}}]}}]}}]}}]}}]}}]}}]}}]}}]}}]}}]}}]}}]}}]}}]}}]}
```

Log, kết quả thật:

```text
Ignoring exception, response committed already: HttpMessageNotWritableException: Could not write JSON:
Document nesting depth (1001) exceeds the maximum allowed (1000, from `StreamWriteConstraints.getMaxNestingDepth()`)
```

Đây là lỗi tệ nhất trong cả phần: mã **200**, nhưng thân là JSON **hỏng**. Kết quả thật khi `JSON.parse` thân đó:

```text
invalid: Unexpected token ']', ..."1,"items":]}}]}}]}}]"... is not valid JSON
```

Jackson đã ghi gần 17 KB vào response trước khi phát hiện vượt giới hạn lồng 1000 cấp. Phần đầu đã gửi đi cùng mã 200, nên server không đổi được sang 500 nữa: response đã **committed**. Client thấy thành công rồi vỡ khi đọc. Với các bản Jackson cũ không có giới hạn, lỗi này là `StackOverflowError`.

Cách sửa, theo thứ tự ưu tiên:

1. **DTO**: `OrderResponse` chứa danh sách `ItemResponse`, và `ItemResponse` không có trường trỏ về đơn hàng. Vòng lặp không thể xảy ra.
2. Annotation cặp đôi: `@JsonManagedReference` ở phía cha, `@JsonBackReference` ở phía con. Kết quả thật: `{"id":2,"items":[{"product":"Bàn phím"}]}`.
3. `@JsonIgnore` trên trường trỏ ngược.

Vấn đề này gặp thường xuyên ở module 15, khi entity JPA có quan hệ `@OneToMany` và `@ManyToOne` hai chiều. Thêm một lý do để không trả entity.

---

## 4.7 Bảng tổng hợp

| Cạm bẫy | Hiện tượng | Phòng tránh |
|---|---|---|
| Ép chuỗi và số thực thành số nguyên | `2.7` thành `2` | `BigDecimal`, hoặc `accept-float-as-int=false` |
| `null` hoặc thiếu cho kiểu nguyên thủy | Thành `0`, `false` | Kiểu bọc và validation |
| Sai chữ hoa chữ thường | Trường bị bỏ qua | Validation, hoặc chế độ nghiêm ngặt |
| Trường lạ | Bị bỏ qua | Cân nhắc `fail-on-unknown-properties` |
| Enum sai | 400 kèm danh sách hợp lệ | Trả thông báo về client, phần 04 |
| Quan hệ hai chiều | 200 với JSON hỏng | DTO |
| Getter thừa trên entity | Trường lạ trong response | DTO |

---

## 4.8 Câu hỏi ôn tập

1. Gửi `"quantity":2.7` vào trường `long` thì nhận được gì? Vì sao nguy hiểm?
2. Server không phân biệt được ba trường hợp nào khi trường là `long`? Sửa thế nào?
3. Gửi `{"Product":"pen"}` vào record có trường `product` thì sao?
4. Nêu ưu và nhược điểm của việc báo lỗi khi gặp trường lạ.
5. Vì sao quan hệ hai chiều cho ra mã 200 chứ không phải 500? Thế nào là response đã committed?
6. Ba cách sửa vòng lặp vô hạn theo thứ tự ưu tiên là gì?
