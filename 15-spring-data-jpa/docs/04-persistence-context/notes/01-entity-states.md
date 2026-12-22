# 1. Trạng thái của entity

## Mục lục

1. [Persistence context là gì](#11-persistence-context-là-gì)
2. [Bốn trạng thái](#12-bốn-trạng-thái)
3. [Thí nghiệm chuyển trạng thái](#13-thí-nghiệm-chuyển-trạng-thái)
4. [Sửa đối tượng tách rời](#14-sửa-đối-tượng-tách-rời)
5. [merge trả bản sao](#15-merge-trả-bản-sao)
6. [Persistence context sống bao lâu](#16-persistence-context-sống-bao-lâu)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Persistence context là gì

Persistence context là **tập các entity mà Hibernate đang theo dõi**, mỗi entity ứng với một dòng trong CSDL. Trong Spring, mỗi giao dịch có một persistence context. `EntityManager` là cổng để làm việc với nó, `Session` là tên của Hibernate cho cùng thứ đó.

Mọi hành vi lạ ở các phần trước đều xuất phát từ đây:

- Sửa trong giao dịch thì tự `update`, phần 00 ghi chú 4.
- `findById` sau cập nhật hàng loạt trả giá cũ, phần 02 ghi chú 4.
- Proxy nạp được khi giao dịch còn mở, không nạp được khi đã đóng, phần 03 ghi chú 4.

---

## 1.2 Bốn trạng thái

| Trạng thái | Nghĩa | Ví dụ |
|---|---|---|
| Mới, transient | Đối tượng Java chưa liên quan tới CSDL | `new Product(...)` |
| Được quản lý, managed | Nằm trong persistence context, mọi thay đổi được theo dõi | Sau `save` đối tượng mới, sau `findById` trong giao dịch |
| Tách rời, detached | Từng được quản lý, giờ không còn | Sau khi giao dịch kết thúc, sau `detach` |
| Đã xóa, removed | Được quản lý, đã đánh dấu xóa, sẽ `delete` khi flush | Sau `delete` trong giao dịch |

```text
new ──persist──▶ managed ──commit, detach, clear──▶ detached
                   │  ▲                                  │
                remove└──────────── merge ────────────────┘
                   ▼
                removed ──flush──▶ delete
```

---

## 1.3 Thí nghiệm chuyển trạng thái

Trong một giao dịch:

```java
Product p = new Product("Tai nghe", bd("900000"), 7);
em.contains(p);          // false
products.save(p);
em.contains(p);          // true, id = 4
em.detach(p);
em.contains(p);          // false
p.setPrice(bd("1"));
```

Kết quả thật:

```text
new contains=false, after save contains=true id=4, after detach contains=false
insert into products (...) values (?,?,?,?,?,default)
```

`em.contains(entity)` cho biết một đối tượng có đang được quản lý không. Đây là công cụ tốt nhất để kiểm tra khi không chắc.

---

## 1.4 Sửa đối tượng tách rời

Tiếp thí nghiệm trên: sau `detach`, đặt giá về `1`, rồi giao dịch commit. Kết quả thật, đọc bằng `JdbcClient`:

```text
price = 900000.00
```

Không có câu `update`. Đối tượng tách rời là một đối tượng Java bình thường, Hibernate không còn nhìn thấy nó. Đây cũng là lý do sửa ngoài giao dịch không được lưu ở phần 00.

---

## 1.5 merge trả bản sao

```java
Product detached = products.findById(2L).orElseThrow();
em.detach(detached);
detached.setStock(99);
Product merged = products.save(detached);
```

Kết quả thật:

```text
same=false mergedManaged=true detachedManaged=false
```

`save` với đối tượng đã có `id` gọi `merge`. `merge` **không** đưa đối tượng của bạn vào persistence context. Nó chép trạng thái của đối tượng tách rời sang một đối tượng được quản lý, và **trả về đối tượng được quản lý đó**.

Hệ quả: sửa tiếp `detached` sau `save` sẽ không được lưu. Luôn dùng giá trị trả về:

```java
product = products.save(product);   // đúng
products.save(product);             // giá trị trả về bị bỏ, dễ nhầm
```

---

## 1.6 Persistence context sống bao lâu

Trong Spring, mặc định: **bằng giao dịch**.

| Tình huống | Persistence context |
|---|---|
| Method `@Transactional` của service | Một context cho cả method, mọi repository dùng chung |
| Gọi repository ngoài giao dịch | Mỗi lời gọi một context riêng, đóng ngay khi trả về |
| `open-in-view` bật trong web | Theo tài liệu Spring Boot, kéo dài suốt yêu cầu HTTP |

Gọi `findById` ba lần ngoài giao dịch là ba persistence context, ba đối tượng khác nhau, ba câu `select`. Đặt cùng đoạn code vào một method `@Transactional`, ghi chú 2 cho thấy kết quả khác hẳn.

---

## 1.7 Câu hỏi ôn tập

1. Persistence context là gì? Trong Spring nó sống bao lâu?
2. Kể bốn trạng thái của entity và cách chuyển giữa chúng.
3. Làm sao kiểm tra một đối tượng có đang được quản lý không?
4. Sửa một đối tượng sau `detach` rồi commit thì sao?
5. `merge` trả về gì? Vì sao phải dùng giá trị trả về của `save`?
