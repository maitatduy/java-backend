# 1. Lỗi N+1

## Mục lục

1. [N+1 là gì](#11-n1-là-gì)
2. [Thí nghiệm với ManyToOne](#12-thí-nghiệm-với-manytoone)
3. [Thí nghiệm với OneToMany](#13-thí-nghiệm-với-onetomany)
4. [Vì sao khó thấy](#14-vì-sao-khó-thấy)
5. [Đếm câu SQL](#15-đếm-câu-sql)
6. [Câu hỏi ôn tập](#16-câu-hỏi-ôn-tập)

---

## 1.1 N+1 là gì

Đọc N đối tượng bằng **1** câu SQL, rồi với mỗi đối tượng nạp lười một quan hệ bằng **một** câu nữa. Tổng cộng N+1 câu, trong khi một câu `join` là đủ.

Đây là vấn đề hiệu năng phổ biến nhất của JPA, và là câu hỏi phỏng vấn kinh điển.

---

## 1.2 Thí nghiệm với ManyToOne

In tên khách hàng của mọi đơn hàng:

```java
List<Order> list = orders.findAll();
list.forEach(o -> o.getCustomer().getFullName());
```

Kết quả thật:

```text
12 orders | statements=13
select o1_0.id,o1_0.created_at,o1_0.customer_id,o1_0.status from orders o1_0
select c1_0.id,c1_0.created_at,c1_0.email,c1_0.full_name from customers c1_0 where c1_0.id=?
... lặp lại 12 lần, mỗi khách một câu
```

Mỗi đơn hàng thuộc một khách khác nhau, nên mỗi proxy khách hàng phải nạp riêng. Nếu nhiều đơn chung một khách, bộ đệm cấp một của phần 04 sẽ tránh nạp lại, số câu ít hơn.

---

## 1.3 Thí nghiệm với OneToMany

Đếm tổng số dòng chi tiết:

```java
int n = 0;
for (Order o : orders.findAll()) n += o.getItems().size();
```

Kết quả thật:

```text
23 items | statements=13
select ... from orders o1_0
select ... from order_items i1_0 where i1_0.order_id=?
... lặp lại 12 lần
```

Cùng một mẫu. Với 1 000 đơn hàng là 1 001 câu, mỗi câu tốn một lượt đi về CSDL qua mạng.

---

## 1.4 Vì sao khó thấy

- Code trông vô hại: một vòng lặp gọi getter.
- Với dữ liệu thử nhỏ, 13 câu vẫn chạy rất nhanh. Lỗi chỉ lộ ra khi dữ liệu thật lớn.
- Các câu SQL nằm rải rác, có thể ở trong một `toString`, một mapper DTO, hay lúc Jackson tạo JSON.
- `EAGER` không sửa được: phần 03 ghi chú 1 cho thấy `findAll` với `@ManyToOne` mặc định vẫn là N+1, chỉ là xảy ra sớm hơn.

---

## 1.5 Đếm câu SQL

Không đo thì không biết. Ba cách, từ đơn giản tới chặt chẽ:

| Cách | Cấu hình |
|---|---|
| Đọc log | `logging.level.org.hibernate.SQL=DEBUG` |
| Thống kê của Hibernate | `spring.jpa.properties.hibernate.generate_statistics=true` |
| `StatementInspector` tự viết | `hibernate.session_factory.statement_inspector=...` |

Kết quả thật, thống kê in sau mỗi phiên làm việc:

```text
211700 nanoseconds spent preparing 1 JDBC statements;
1224500 nanoseconds spent executing 1 JDBC statements;
0 nanoseconds spent executing 0 JDBC batches;
```

Lab dùng cách thứ ba: `SqlCapture` lưu mọi câu vào một danh sách, test đọc `size()`. Một test có thể khẳng định số câu không vượt quá một ngưỡng, bắt N+1 ngay khi có người thêm một getter vào vòng lặp. Phần 06 dùng lại ý này.

---

## 1.6 Câu hỏi ôn tập

1. N+1 là gì? Vì sao tên như vậy?
2. Kể lại hai thí nghiệm. Mỗi cái sinh bao nhiêu câu SQL?
3. Vì sao N+1 khó phát hiện khi phát triển?
4. Vì sao đổi sang `EAGER` không sửa được N+1?
5. Kể ba cách đếm câu SQL.
