# 1. Tài nguyên và URL

## Mục lục

1. [Tài nguyên là danh từ](#11-tài-nguyên-là-danh-từ)
2. [Tập hợp và phần tử](#12-tập-hợp-và-phần-tử)
3. [Quan hệ cha con](#13-quan-hệ-cha-con)
4. [Quy ước đặt tên](#14-quy-ước-đặt-tên)
5. [Đường dẫn hay tham số truy vấn](#15-đường-dẫn-hay-tham-số-truy-vấn)
6. [Hành động không phải CRUD](#16-hành-động-không-phải-crud)
7. [Tiền tố chung](#17-tiền-tố-chung)
8. [Câu hỏi ôn tập](#18-câu-hỏi-ôn-tập)

---

## 1.1 Tài nguyên là danh từ

Phần 01 đã giới thiệu REST: URL chỉ **cái gì**, phương thức HTTP chỉ **làm gì**. Thiết kế URL là việc chọn danh từ.

| Không nên | Nên |
|---|---|
| `GET /getAllProducts` | `GET /products` |
| `POST /createProduct` | `POST /products` |
| `POST /updateProduct?id=5` | `PUT /products/5` hoặc `PATCH /products/5` |
| `GET /deleteProduct/5` | `DELETE /products/5` |

Dòng cuối nguy hiểm thật sự, không chỉ xấu: `GET` được coi là an toàn, nên trình duyệt có thể tải trước, công cụ quét có thể gọi, bộ nhớ đệm có thể gửi lại. Một link `GET` xóa dữ liệu sẽ có ngày xóa nhầm. Ghi chú 2 nói về tính an toàn.

---

## 1.2 Tập hợp và phần tử

| URL | Là gì | Phương thức thường dùng |
|---|---|---|
| `/products` | Tập hợp | `GET` danh sách, `POST` tạo mới |
| `/products/5` | Một phần tử | `GET`, `PUT`, `PATCH`, `DELETE` |

Dùng **số nhiều** cho cả hai: `/products/5`, không phải `/product/5`. Một quy tắc duy nhất, không phải nhớ chỗ nào số ít chỗ nào số nhiều.

Tài nguyên chỉ có một bản cho mỗi người dùng thì dùng số ít: `/users/me`, `/me/cart`, `/settings`.

---

## 1.3 Quan hệ cha con

Khi phần tử con chỉ có nghĩa trong cha:

```text
GET  /orders/12/items          các dòng hàng của đơn 12
POST /orders/12/items          thêm dòng hàng vào đơn 12
GET  /orders/12/items/3        dòng hàng 3 của đơn 12
```

Giới hạn ở **một cấp** lồng. `/customers/7/orders/12/items/3` dài, và buộc client biết cả chuỗi cha. Nếu dòng hàng có id riêng toàn cục, `/order-items/3` là đủ.

Khi hai tài nguyên độc lập chỉ có liên quan, dùng tham số lọc thay vì lồng: `/orders?customerId=7` thay cho `/customers/7/orders`. Cả hai đều chấp nhận được. Chọn một cách và dùng nhất quán.

---

## 1.4 Quy ước đặt tên

| Thành phần | Quy ước phổ biến | Ví dụ |
|---|---|---|
| Đoạn đường dẫn | chữ thường, nối bằng gạch ngang | `/order-items`, `/product-categories` |
| Tham số truy vấn | camelCase, giống trường JSON | `?categoryId=3&sortBy=price` |
| Trường JSON | camelCase, mặc định của Jackson | `"createdAt"` |
| Id | trong đường dẫn | `/products/5` |

- Không đuôi file: `/products.json`. Định dạng chọn qua header `Accept`, phần 01.
- Không dấu `/` ở cuối: phần 01 đã thấy `/products/` trả 404 trên Spring Boot 3.
- Không viết hoa: URL phân biệt chữ hoa chữ thường, `/Products` là một tài nguyên khác.

---

## 1.5 Đường dẫn hay tham số truy vấn

| Dùng đường dẫn | Dùng tham số truy vấn |
|---|---|
| Định danh **một** tài nguyên: `/products/5` | Lọc, sắp xếp, phân trang một tập hợp: `?category=mouse&page=2` |
| Không có thì URL vô nghĩa | Không có thì vẫn có kết quả mặc định |

Đặt id vào tham số `/products?id=5` làm mất khả năng phân biệt "không tìm thấy sản phẩm 5", tức 404, với "danh sách lọc theo id 5 rỗng", tức 200 với `[]`.

---

## 1.6 Hành động không phải CRUD

Không phải mọi thao tác đều là tạo, đọc, sửa, xóa. Hủy đơn hàng, gửi lại email xác nhận, thanh toán. Ba cách:

| Cách | Ví dụ | Nhận xét |
|---|---|---|
| Đổi trạng thái bằng `PATCH` | `PATCH /orders/12` với `{"status":"CANCELLED"}` | Đúng tinh thần REST nhất, nhưng khó gắn quy tắc riêng như lý do hủy |
| Tài nguyên con là danh từ | `POST /orders/12/cancellation` | Hủy là một bản ghi có thời điểm, lý do, người hủy |
| Động từ làm tài nguyên con | `POST /orders/12/cancel` | Dễ hiểu, được dùng rộng rãi, theo tài liệu API của Google Cloud thì họ dùng dạng `:cancel` |

Cả ba đều gặp trong API thật. Đừng bẻ cong một hành động phức tạp vào `PATCH` chỉ để tránh động từ. Quan trọng là dùng `POST` cho hành động có tác dụng phụ, và nhất quán.

---

## 1.7 Tiền tố chung

```text
/api/v1/products
 │   │
 │   └── phiên bản, ghi chú 4
 └────── tách API với trang web, tài liệu, actuator trên cùng máy chủ
```

Đặt tiền tố một lần trên mỗi controller bằng `@RequestMapping("/api/v1/products")`, như ví dụ của phần này.

---

## 1.8 Câu hỏi ôn tập

1. Viết lại `GET /getProductById?id=5` và `POST /deleteOrder/12` theo đúng REST.
2. Vì sao một endpoint `GET` xóa dữ liệu lại nguy hiểm?
3. Khi nào dùng `/orders/12/items`, khi nào dùng `/order-items?orderId=12`?
4. Nêu quy ước đặt tên cho đoạn đường dẫn, tham số truy vấn và trường JSON.
5. Vì sao id nên nằm trong đường dẫn chứ không phải tham số truy vấn?
6. Thiết kế endpoint cho thao tác hủy đơn hàng có kèm lý do hủy. Giải thích lựa chọn.
