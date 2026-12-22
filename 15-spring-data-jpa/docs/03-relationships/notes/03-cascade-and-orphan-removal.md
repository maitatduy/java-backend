# 3. Cascade và orphanRemoval

## Mục lục

1. [Cascade là gì](#31-cascade-là-gì)
2. [Lưu đơn hàng kèm các dòng chi tiết](#32-lưu-đơn-hàng-kèm-các-dòng-chi-tiết)
3. [orphanRemoval](#33-orphanremoval)
4. [Xóa cha](#34-xóa-cha)
5. [Không có cascade](#35-không-có-cascade)
6. [Đặt cascade ở đâu](#36-đặt-cascade-ở-đâu)
7. [Câu hỏi ôn tập](#37-câu-hỏi-ôn-tập)

---

## 3.1 Cascade là gì

Cascade nghĩa là một thao tác trên cha được **lan xuống** các con:

| Kiểu | Lan thao tác |
|---|---|
| `PERSIST` | Lưu cha mới thì lưu con mới |
| `MERGE` | `merge` cha thì `merge` con |
| `REMOVE` | Xóa cha thì xóa con |
| `REFRESH`, `DETACH` | Đọc lại, tách |
| `ALL` | Tất cả ở trên |

Cascade là khái niệm của JPA, chạy trong Java, khác với `on delete cascade` của khóa ngoại trong CSDL.

---

## 3.2 Lưu đơn hàng kèm các dòng chi tiết

```java
@OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)
private List<OrderItem> items = new ArrayList<>();

Order o = new Order(customers.getReferenceById(2L));
o.addItem(products.findById(1L).orElseThrow(), 1);
o.addItem(products.findById(2L).orElseThrow(), 3);
orders.save(o);
```

Kết quả thật:

```text
insert into orders (created_at,customer_id,status,id) values (?,?,?,default)
insert into order_items (order_id,product_id,quantity,unit_price,id) values (?,?,?,?,default)
insert into order_items (order_id,product_id,quantity,unit_price,id) values (?,?,?,?,default)
```

Một lời gọi `save`, ba câu `insert`. Không cần repository cho `OrderItem`.

---

## 3.3 orphanRemoval

Một dòng chi tiết bị bỏ khỏi danh sách của đơn hàng thì không còn ý nghĩa. `orphanRemoval = true` xóa nó khỏi CSDL:

```java
Order o = orders.findById(1L).orElseThrow();
o.removeItem(o.getItems().get(0));
```

Kết quả thật:

```text
select ... from orders o1_0 where o1_0.id=?
select ... from order_items i1_0 where i1_0.order_id=?
delete from order_items where id=?
```

Không gọi `delete` nào. Chỉ bỏ khỏi danh sách trong một giao dịch, Hibernate tự xóa khi commit.

| | `CascadeType.REMOVE` | `orphanRemoval = true` |
|---|---|---|
| Xóa con khi xóa cha | Có | Có |
| Xóa con khi bỏ khỏi danh sách | Không | Có |

---

## 3.4 Xóa cha

```java
orders.deleteById(2L);
```

Kết quả thật:

```text
select ... from orders o1_0 where o1_0.id=?
select ... from order_items i1_0 where i1_0.order_id=?
delete from order_items where id=?
delete from orders where id=?
```

Hibernate đọc các con, xóa từng con, rồi mới xóa cha, đúng thứ tự để không vi phạm khóa ngoại. Với hàng nghìn con thì là hàng nghìn câu `delete`. Khi đó, theo tài liệu Hibernate, `@OnDelete(action = OnDeleteAction.CASCADE)` để CSDL tự xóa bằng `on delete cascade` sẽ nhanh hơn nhiều.

Danh mục không có cascade. Xóa danh mục 1 đang có sản phẩm, kết quả thật:

```text
delete from categories where id=?
DataIntegrityViolationException ... Referential integrity constraint violation:
  "FKOG2RP4QTHBTT2LFYHFO32LSW9: PUBLIC.PRODUCTS FOREIGN KEY(CATEGORY_ID) REFERENCES PUBLIC.CATEGORIES(ID)"
```

Đây là hành vi đúng: xóa một danh mục không được kéo theo xóa mọi sản phẩm.

---

## 3.5 Không có cascade

Tạo danh mục mới và sản phẩm mới trỏ tới nó, chỉ `save` sản phẩm:

```java
Category c = new Category("Âm thanh");
Product p = new Product("Loa", new BigDecimal("500000"), 2);
p.setCategory(c);
products.save(p);
```

Kết quả thật:

```text
insert into products (...) values (...)
InvalidDataAccessApiUsageException
  gốc TransientObjectException: persistent instance references an unsaved transient instance of
      'com.backend.springdatajpa.domain.Category' (save the transient instance before flushing)
```

`Product.category` không có cascade, nên Hibernate không tự lưu danh mục mới. Đến lúc ghi, nó thấy sản phẩm trỏ tới một đối tượng chưa có trong CSDL và dừng lại. Sửa bằng cách lưu danh mục trước, hoặc dùng danh mục đã có.

---

## 3.6 Đặt cascade ở đâu

| Quan hệ | Cascade | Lý do |
|---|---|---|
| `Order` tới `OrderItem` | `ALL` và `orphanRemoval` | Dòng chi tiết sống và chết cùng đơn hàng |
| `OrderItem` tới `Product` | Không | Xóa dòng chi tiết không được xóa sản phẩm |
| `Product` tới `Category` | Không | Danh mục tồn tại độc lập |
| `Order` tới `Customer` | Không | Khách hàng tồn tại độc lập |
| `@ManyToMany` | Không `REMOVE` | Theo tài liệu Hibernate, xóa một bài viết sẽ xóa luôn chủ đề mà bài khác đang dùng |

Câu hỏi để quyết định: con có ý nghĩa khi không có cha này không? Nếu không, cascade. Nếu có, không cascade.

Không bao giờ đặt cascade trên `@ManyToOne`: xóa một dòng chi tiết sẽ xóa sản phẩm, rồi xóa mọi dòng chi tiết khác của sản phẩm đó.

---

## 3.7 Câu hỏi ôn tập

1. Kể các kiểu cascade. Cascade của JPA khác `on delete cascade` thế nào?
2. Lưu một đơn hàng có hai dòng chi tiết sinh mấy câu SQL?
3. `orphanRemoval` khác `CascadeType.REMOVE` ở đâu?
4. Xóa đơn hàng có cascade sinh những câu SQL nào, theo thứ tự nào?
5. `TransientObjectException` xảy ra khi nào? Sửa thế nào?
6. Vì sao không đặt cascade trên `@ManyToOne`?
