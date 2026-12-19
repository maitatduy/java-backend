# 1. Thực thể và sơ đồ ER

## Mục lục

1. [Từ yêu cầu tới bảng](#11-từ-yêu-cầu-tới-bảng)
2. [Thực thể, thuộc tính, quan hệ](#12-thực-thể-thuộc-tính-quan-hệ)
3. [Bản số của quan hệ](#13-bản-số-của-quan-hệ)
4. [Ký hiệu chân chim](#14-ký-hiệu-chân-chim)
5. [Sơ đồ của bộ dữ liệu mẫu](#15-sơ-đồ-của-bộ-dữ-liệu-mẫu)
6. [Quy trình thiết kế](#16-quy-trình-thiết-kế)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Từ yêu cầu tới bảng

Các phần trước dùng sẵn năm bảng của cửa hàng. Phần này đi ngược lại: từ một đoạn mô tả nghiệp vụ, làm sao ra được các bảng đó?

> Cửa hàng bán **sản phẩm**, mỗi sản phẩm thuộc một **danh mục**, danh mục có thể nằm trong danh mục khác. **Khách hàng** đặt **đơn hàng**. Mỗi đơn có nhiều sản phẩm, mỗi sản phẩm có số lượng và giá lúc mua.

Thiết kế dữ liệu thường qua ba mức:

| Mức | Trả lời câu hỏi | Kết quả |
|---|---|---|
| Khái niệm | Có những "thứ" gì, liên quan thế nào | Sơ đồ ER |
| Logic | Bảng, cột, khóa, ràng buộc | Lược đồ quan hệ |
| Vật lý | Kiểu dữ liệu cụ thể, chỉ mục, cho hệ quản trị cụ thể | Lệnh `CREATE TABLE`, `CREATE INDEX` |

Sửa thiết kế ở mức khái niệm gần như không tốn gì. Sửa khi bảng đã có hàng triệu dòng và mã Java dựa vào nó tốn rất nhiều. Vì vậy đáng dành thời gian ở bước đầu.

---

## 1.2 Thực thể, thuộc tính, quan hệ

Mô hình **thực thể và quan hệ**, entity relationship hay ER, có ba khái niệm:

| Khái niệm | Nghĩa | Thường là | Trong ví dụ |
|---|---|---|---|
| Thực thể | Một "thứ" cần lưu thông tin, có danh tính riêng | Danh từ trong mô tả | Khách hàng, sản phẩm, đơn hàng, danh mục |
| Thuộc tính | Thông tin về thực thể | Tính từ, số liệu | Tên, email, giá, ngày đặt |
| Quan hệ | Liên kết giữa các thực thể | Động từ | Khách hàng **đặt** đơn, đơn **chứa** sản phẩm |

Mẹo khi đọc yêu cầu: gạch chân danh từ để tìm thực thể và thuộc tính, gạch chân động từ để tìm quan hệ. Một danh từ là thực thể nếu nó có nhiều thuộc tính riêng hoặc được nhiều thứ khác tham chiếu. Nếu chỉ là một giá trị đơn, nó là thuộc tính. Ví dụ "thành phố" ở đây là thuộc tính của khách hàng. Nếu cần lưu dân số, mã vùng của thành phố, nó trở thành thực thể.

---

## 1.3 Bản số của quan hệ

**Bản số**, cardinality, cho biết mỗi bên của quan hệ có bao nhiêu phần tử:

| Bản số | Ví dụ | Đọc là |
|---|---|---|
| Một một, 1-1 | Người dùng và hồ sơ chi tiết | Mỗi người dùng có tối đa một hồ sơ, mỗi hồ sơ thuộc đúng một người dùng |
| Một nhiều, 1-N | Khách hàng và đơn hàng | Một khách có nhiều đơn, mỗi đơn thuộc một khách |
| Nhiều nhiều, N-N | Đơn hàng và sản phẩm | Một đơn có nhiều sản phẩm, một sản phẩm nằm trong nhiều đơn |

Ngoài số lượng tối đa còn có **tính bắt buộc**, optionality: mỗi đơn **phải** có khách, nhưng khách **có thể** chưa có đơn nào như Hà trong bộ dữ liệu mẫu. Tính bắt buộc quyết định cột khóa ngoại có `NOT NULL` hay không.

Cách kiểm tra bản số: hỏi hai câu theo hai chiều. "Một khách có thể có bao nhiêu đơn?" Nhiều. "Một đơn có thể thuộc bao nhiêu khách?" Một. Vậy là 1-N. Nếu cả hai câu đều trả lời "nhiều", đó là N-N.

---

## 1.4 Ký hiệu chân chim

Ký hiệu phổ biến nhất trong công cụ vẽ ER là **chân chim**, crow's foot. Mỗi đầu đường nối có hai ký hiệu: cái gần thực thể là số tối đa, cái xa hơn là số tối thiểu.

| Ký hiệu ở đầu đường | Nghĩa |
|---|---|
| `──┼┼` | Đúng một |
| `──o┼` | Không hoặc một |
| `──┼<` | Một hoặc nhiều |
| `──o<` | Không hoặc nhiều |

Quan hệ khách hàng và đơn hàng:

```text
┌──────────┐                ┌──────────┐
│ customer │ ┼┼──────────o< │  orders  │
└──────────┘                └──────────┘
 mỗi đơn có đúng một khách   mỗi khách có không hoặc nhiều đơn
```

Ở đầu `customer` là `┼┼`: nhìn từ một đơn hàng, có đúng một khách. Ở đầu `orders` là `o<`: nhìn từ một khách, có không hoặc nhiều đơn.

---

## 1.5 Sơ đồ của bộ dữ liệu mẫu

```text
                       ┌─────────────┐
                       │  category   │┼o──┐
                       │ id          │    │ parent_id
                       │ parent_id   │>o──┘
                       └──────┬──────┘
                              ┼o
                              │
                              o<
┌─────────────┐        ┌─────────────┐
│  customer   │        │   product   │
│ id          │        │ id          │
│ email       │        │ category_id │
└──────┬──────┘        └──────┬──────┘
       ┼┼                     ┼┼
       │                      │
       o<                     o<
┌─────────────┐        ┌─────────────┐
│   orders    │┼┼────┼<│ order_item  │
│ id          │        │ order_id    │
│ customer_id │        │ product_id  │
└─────────────┘        └─────────────┘
```

Đọc sơ đồ:

- `customer` 1-N `orders`: mỗi đơn có đúng một khách, `customer_id NOT NULL`.
- `category` 1-N `product`: một sản phẩm có không hoặc một danh mục, `category_id` cho phép `NULL` như Cáp HDMI.
- `category` 1-N chính nó qua `parent_id`: quan hệ **tự tham chiếu**.
- `orders` N-N `product`, được tách thành hai quan hệ 1-N qua bảng `order_item`. Mỗi đơn có ít nhất một dòng, ký hiệu `┼<` ở phía `order_item`.

Ở đường thẳng đứng, đọc từ trên xuống: ký hiệu sát bảng trên là số tối đa, tiếp theo là số tối thiểu. Ở bảng dưới thì ngược lại.

Lưu ý: ràng buộc "mỗi đơn có **ít nhất một** sản phẩm" không viết được bằng khóa ngoại. Nó phải được đảm bảo bởi ứng dụng, tạo đơn và các dòng trong cùng một giao dịch.

---

## 1.6 Quy trình thiết kế

1. **Liệt kê thực thể** từ danh từ trong yêu cầu. Mỗi thực thể thành một bảng.
2. **Liệt kê thuộc tính** của từng thực thể. Mỗi thuộc tính thành một cột, chọn kiểu dữ liệu như phần 01.
3. **Chọn khóa chính** cho mỗi bảng, ghi chú 4.
4. **Xác định quan hệ và bản số** bằng cách hỏi hai chiều.
5. **Chuyển quan hệ thành khóa ngoại**: 1-N đặt khóa ngoại ở bên nhiều, N-N tách bảng trung gian, ghi chú 2 và 3.
6. **Thêm ràng buộc**: `NOT NULL` theo tính bắt buộc, `UNIQUE`, `CHECK` như phần 02.
7. **Kiểm tra chuẩn hóa**, phần 12.
8. **Thử bằng truy vấn**: viết các câu `SELECT` mà ứng dụng sẽ cần. Câu nào khó viết là dấu hiệu thiết kế có vấn đề.

---

## 1.7 Câu hỏi ôn tập

1. Ba mức thiết kế dữ liệu là gì? Vì sao nên sửa thiết kế sớm?
2. Phân biệt thực thể và thuộc tính. Khi nào "thành phố" nên là một thực thể?
3. Làm sao xác định bản số của một quan hệ? Cho ví dụ mỗi loại.
4. Tính bắt buộc của quan hệ ảnh hưởng thế nào tới cột khóa ngoại?
5. Đọc ký hiệu `┼┼──────o<` giữa hai bảng.
6. Ràng buộc nào trong sơ đồ mẫu không viết được bằng khóa ngoại?
