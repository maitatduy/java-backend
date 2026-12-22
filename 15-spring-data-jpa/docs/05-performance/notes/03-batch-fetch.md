# 3. Batch fetch

## Mục lục

1. [Nạp lười theo lô](#31-nạp-lười-theo-lô)
2. [Thí nghiệm](#32-thí-nghiệm)
3. [@BatchSize](#33-batchsize)
4. [So sánh các cách nạp](#34-so-sánh-các-cách-nạp)
5. [Projection cho màn hình danh sách](#35-projection-cho-màn-hình-danh-sách)
6. [Câu hỏi ôn tập](#36-câu-hỏi-ôn-tập)

---

## 3.1 Nạp lười theo lô

Fetch join sửa N+1 bằng cách nạp **trước**. Batch fetch giữ nạp lười, nhưng khi một proxy cần nạp, Hibernate nạp **cùng lúc** các proxy cùng loại đang chờ trong persistence context, bằng một câu `where id in (...)`.

```properties
spring.jpa.properties.hibernate.default_batch_fetch_size=16
```

Không cần sửa repository hay câu truy vấn nào.

---

## 3.2 Thí nghiệm

Cùng vòng lặp như ghi chú 1: `findAll`, đọc tên khách hàng và đếm dòng chi tiết của mỗi đơn. Kết quả thật với kích thước lô 16:

```text
12 orders, 23 items | statements=3
select ... from orders o1_0
select ... from customers c1_0 where c1_0.id in (?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?)
select ... from order_items i1_0 where i1_0.order_id in (?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?)
```

Từ 25 câu nếu không có lô, cộng từ hai thí nghiệm ở ghi chú 1, còn 3 câu. Với 1 000 đơn hàng và lô 16, mỗi quan hệ cần khoảng 63 câu thay vì 1 000. Kết quả thật: dù chỉ có 12 đơn hàng, câu SQL vẫn có đủ 16 tham số. Theo tài liệu Hibernate, giữ số tham số cố định giúp CSDL tái sử dụng kế hoạch thực thi.

---

## 3.3 @BatchSize

Đặt kích thước lô cho riêng một quan hệ hoặc một entity, theo tài liệu Hibernate:

```java
@OneToMany(mappedBy = "order")
@BatchSize(size = 32)
private List<OrderItem> items;
```

`@BatchSize` là annotation của Hibernate, không có trong chuẩn JPA. Cấu hình toàn cục `default_batch_fetch_size` trong khoảng 16 đến 100 là điểm khởi đầu hợp lý cho đa số ứng dụng.

---

## 3.4 So sánh các cách nạp

Kết quả thật cho 12 đơn hàng, cả khách hàng và dòng chi tiết:

| Cách | Số câu SQL | Ghi chú |
|---|---|---|
| Lười, không làm gì | 25 | Cộng từ hai thí nghiệm 13 câu ở ghi chú 1, câu đọc đơn hàng tính một lần |
| Batch fetch 16 | 3 | Không sửa truy vấn, phân trang an toàn |
| `@EntityGraph` hai quan hệ | 1 | Không phân trang được với collection |

Hướng dẫn chọn:

- Bật `default_batch_fetch_size` như một lưới an toàn cho toàn ứng dụng.
- Dùng `join fetch` hoặc `@EntityGraph` cho `@ManyToOne` ở những truy vấn nóng.
- Collection kèm phân trang: phân trang cha, nạp con bằng lô.

---

## 3.5 Projection cho màn hình danh sách

Màn hình danh sách đơn hàng thường chỉ cần mã đơn, tên khách và tổng tiền. Không cần entity, không cần nạp gì:

```java
@Query("""
    select new com.backend.springdatajpa.dto.OrderRow(o.id, c.fullName, sum(i.quantity * i.unitPrice))
    from Order o join o.customer c join o.items i
    group by o.id, c.fullName
    """)
Page<OrderRow> orderRows(Pageable p);
```

Một câu SQL, đúng những cột cần, phân trang bằng SQL, không có gì vào persistence context. Phần 02 ghi chú 3 giải thích projection. Entity dành cho việc **sửa**, projection dành cho việc **đọc để hiển thị**.

---

## 3.6 Câu hỏi ôn tập

1. Batch fetch khác fetch join ở điểm nào?
2. Kể lại thí nghiệm với kích thước lô 16. Câu SQL trông thế nào?
3. `@BatchSize` thuộc JPA hay Hibernate?
4. Với 12 đơn hàng, so sánh số câu SQL của ba cách nạp.
5. Khi nào dùng projection thay cho entity?
