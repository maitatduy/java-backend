# 4. Phân trang, lọc và phiên bản

## Mục lục

1. [Vì sao phải phân trang](#41-vì-sao-phải-phân-trang)
2. [Phân trang theo số trang](#42-phân-trang-theo-số-trang)
3. [Sắp xếp và lọc](#43-sắp-xếp-và-lọc)
4. [Giới hạn và giá trị mặc định](#44-giới-hạn-và-giá-trị-mặc-định)
5. [Phân trang theo con trỏ](#45-phân-trang-theo-con-trỏ)
6. [Thay đổi phá vỡ](#46-thay-đổi-phá-vỡ)
7. [Các cách đánh phiên bản](#47-các-cách-đánh-phiên-bản)
8. [Câu hỏi ôn tập](#48-câu-hỏi-ôn-tập)

---

## 4.1 Vì sao phải phân trang

`GET /products` trả về toàn bộ bảng chạy tốt với 23 sản phẩm lúc phát triển. Một năm sau bảng có 2 triệu dòng: mỗi lần gọi là một truy vấn quét cả bảng, hàng trăm MB JSON, bộ nhớ server cạn. Mọi endpoint trả tập hợp **phải** phân trang ngay từ đầu. Thêm sau là một thay đổi phá vỡ: client cũ đang mong nhận một mảng.

---

## 4.2 Phân trang theo số trang

```text
GET /api/v1/products?page=0&size=5
```

Response bọc danh sách cùng thông tin trang:

```java
public record PageResponse<T>(List<T> content, int page, int size, long totalElements, int totalPages) {}
```

Kết quả thật với 23 sản phẩm, rút gọn `content`:

| Request | `content` | `page` | `totalElements` | `totalPages` |
|---|---|---|---|---|
| `?page=0&size=5` | id 1 đến 5 | 0 | 23 | 5 |
| `?page=4&size=5` | id 21, 22, 23 | 4 | 23 | 5 |
| `?page=9&size=5` | `[]` | 9 | 23 | 5 |

- Trang đánh số từ 0, theo quy ước của Spring Data. Có API đánh từ 1, chọn một và ghi rõ trong tài liệu.
- Trang vượt quá trả 200 với `content` rỗng, không phải 404.
- `totalElements` cần thêm một truy vấn `COUNT(*)`, có thể chậm với bảng lớn.

Trong SQL, đây là `LIMIT size OFFSET page * size` của module 00-sql. Ở module 15, Spring Data cung cấp sẵn `Pageable` và `Page<T>`: controller nhận tham số `Pageable pageable`, Spring tự đọc `page`, `size`, `sort` từ URL. Theo tài liệu Spring Data, không nên trả thẳng đối tượng `Page` ra JSON vì hình dạng của nó không ổn định, mà nên bọc lại trong DTO như `PageResponse` ở trên.

---

## 4.3 Sắp xếp và lọc

```text
GET /api/v1/products?category=mouse&sort=price,desc&size=3
```

Kết quả thật, rút gọn:

```json
{"content":[{"id":22,"price":2200000,"category":"mouse"},
            {"id":19,"price":1900000,"category":"mouse"},
            {"id":16,"price":1600000,"category":"mouse"}],
 "page":0,"size":3,"totalElements":8,"totalPages":3}
```

| Việc | Quy ước phổ biến |
|---|---|
| Sắp xếp | `sort=price,desc`, nhiều tiêu chí lặp lại tham số `sort=category&sort=price,desc`, giống Spring Data |
| Lọc bằng giá trị | `category=mouse` |
| Lọc theo khoảng | `minPrice=100000&maxPrice=500000` hoặc `createdAfter=2026-12-01` |
| Tìm kiếm văn bản | `q=bàn phím` |

Hai lưu ý bảo mật:

- Chỉ cho phép sắp xếp theo **danh sách trường cố định**, như `switch` trong ví dụ. Đưa thẳng tên trường từ URL vào câu SQL là mở cửa cho SQL injection ở module 00-sql.
- Phải có thứ tự sắp xếp **xác định**. Sắp theo `price` mà nhiều sản phẩm cùng giá thì thứ tự giữa chúng không cố định, một sản phẩm có thể xuất hiện ở cả trang 1 và trang 2. Luôn thêm `id` làm tiêu chí phụ.

---

## 4.4 Giới hạn và giá trị mặc định

| Tham số | Mặc định | Giới hạn |
|---|---|---|
| `page` | 0 | `@Min(0)` |
| `size` | 20 | `@Min(1) @Max(100)` |
| `sort` | `id,asc` | Danh sách trường cho phép |

Phần 03 đã cho thấy validate `@RequestParam @Max(100) int size` trả 400 khi vượt. Không có giới hạn, `size=1000000` là cách đơn giản nhất để làm sập server.

---

## 4.5 Phân trang theo con trỏ

Phân trang theo số trang có hai vấn đề với dữ liệu lớn và thay đổi liên tục:

- `OFFSET 100000` buộc cơ sở dữ liệu đọc rồi bỏ 100000 dòng.
- Có bản ghi mới chen vào trong lúc client đang lật trang: một phần tử bị lặp lại ở trang sau, hoặc bị bỏ sót.

Phân trang theo con trỏ, còn gọi là keyset pagination, nhớ **vị trí cuối** thay vì số trang:

```text
GET /products?size=20                          -> 20 phần tử, "nextCursor":"id:20"
GET /products?size=20&after=20                 -> WHERE id > 20 ORDER BY id LIMIT 20
```

| | Theo số trang | Theo con trỏ |
|---|---|---|
| Nhảy tới trang bất kỳ | Được | Không |
| Tổng số trang | Có | Thường không |
| Hiệu năng với dữ liệu lớn | Chậm dần theo `OFFSET` | Đều, dùng chỉ mục |
| Dữ liệu thay đổi khi đang lật | Lặp hoặc sót | Ổn định |
| Hợp với | Bảng quản trị có số trang | Dòng thời gian, cuộn vô hạn, đồng bộ dữ liệu |

Con trỏ nên là một chuỗi mờ, ví dụ mã hóa Base64 của giá trị sắp xếp và id, để client không tự dựng và để server đổi cách làm mà không phá client.

---

## 4.6 Thay đổi phá vỡ

| Thay đổi | Phá vỡ client cũ? |
|---|---|
| Thêm endpoint mới | Không |
| Thêm trường mới vào response | Không, nếu client bỏ qua trường lạ như Jackson mặc định |
| Thêm trường **không bắt buộc** vào request | Không |
| Đổi tên hoặc xóa trường | **Có** |
| Đổi kiểu trường: số thành chuỗi | **Có** |
| Thêm trường **bắt buộc** vào request | **Có** |
| Thêm giá trị enum mới vào response | Có thể, phần 02 |
| Đổi ý nghĩa mã trạng thái, mã lỗi | **Có** |
| Đổi danh sách thành đối tượng có phân trang | **Có** |

Nguyên tắc: chỉ **thêm**, không sửa hay xóa. Khi buộc phải thay đổi phá vỡ, cần một phiên bản mới, và giữ phiên bản cũ chạy song song một thời gian.

---

## 4.7 Các cách đánh phiên bản

| Cách | Ví dụ | Ưu | Nhược |
|---|---|---|---|
| Trong đường dẫn | `/api/v1/products`, `/api/v2/products` | Rõ ràng, thử bằng trình duyệt được, dễ định tuyến | Cùng tài nguyên có hai URL |
| Header riêng | `API-Version: 2` | URL giữ nguyên | Khó thử, dễ quên |
| Tham số truy vấn | `?version=2` | Dễ thử | Lẫn với tham số lọc |
| Kiểu nội dung | `Accept: application/vnd.shop.v2+json` | Đúng tinh thần HTTP nhất | Phức tạp nhất |

Phiên bản trong đường dẫn là cách phổ biến nhất và là lựa chọn mặc định hợp lý. Với Spring Boot 3, mỗi phiên bản là một controller với `@RequestMapping` khác nhau, dùng chung service.

Theo tài liệu Spring Framework 7, tức Spring Boot 4, có hỗ trợ versioning sẵn qua thuộc tính `version` trên `@RequestMapping` và cấu hình chọn cách đọc phiên bản từ đường dẫn, header, tham số hoặc kiểu nội dung. Môi trường thử của khóa học là Spring Boot 3.5 nên chưa chạy thử tính năng này.

Chỉ tăng phiên bản chính khi có thay đổi phá vỡ. Thêm trường hay endpoint không cần `v2`.

---

## 4.8 Câu hỏi ôn tập

1. Vì sao phải phân trang ngay từ đầu, kể cả khi dữ liệu còn ít?
2. Response phân trang nên có những trường nào? Trang vượt quá trả mã gì?
3. Vì sao phải giới hạn trường sắp xếp và luôn có tiêu chí phụ?
4. So sánh phân trang theo số trang và theo con trỏ.
5. Kể ba thay đổi phá vỡ và ba thay đổi không phá vỡ.
6. So sánh các cách đánh phiên bản. Khi nào cần tăng phiên bản?
