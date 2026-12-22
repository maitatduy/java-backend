# 1. ManyToOne và OneToMany

## Mục lục

1. [Khóa ngoại thành tham chiếu](#11-khóa-ngoại-thành-tham-chiếu)
2. [@ManyToOne](#12-manytoone)
3. [@OneToMany với mappedBy](#13-onetomany-với-mappedby)
4. [EAGER là mặc định của @ManyToOne](#14-eager-là-mặc-định-của-manytoone)
5. [Có cần quan hệ hai chiều không](#15-có-cần-quan-hệ-hai-chiều-không)
6. [Câu hỏi ôn tập](#16-câu-hỏi-ôn-tập)

---

## 1.1 Khóa ngoại thành tham chiếu

Trong CSDL, bảng `products` có cột `category_id` trỏ tới `categories.id`. Trong Java, `Product` có trường `Category category`, một tham chiếu tới đối tượng.

| CSDL | Java |
|---|---|
| `products.category_id` | `Product.category` |
| Một danh mục có nhiều sản phẩm: truy vấn `where category_id = ?` | `Category.products`, một `List<Product>` |
| Chỉ có **một** cột | Có thể có **hai** trường, ở hai entity |

Dòng cuối là gốc của nhiều nhầm lẫn: một khóa ngoại, nhưng hai phía trong Java. Ghi chú 2 giải thích phía nào được ghi xuống.

---

## 1.2 @ManyToOne

```java
@Entity
@Table(name = "products")
public class Product {
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "category_id")
    private Category category;
}
```

Kết quả thật, DDL:

```sql
create table products (..., category_id bigint, ...)
alter table if exists products add constraint FKog2rp4qthbtt2lfyhfo32lsw9
    foreign key (category_id) references categories
```

- `@JoinColumn(name = "category_id")` đặt tên cột khóa ngoại. Không có thì Hibernate tự đặt `category_id` từ tên trường.
- `optional = false` như ở `Order.customer` cho `not null` trong DDL.
- `fetch = FetchType.LAZY` quan trọng, mục 1.4.

---

## 1.3 @OneToMany với mappedBy

```java
@Entity
@Table(name = "categories")
public class Category {
    @OneToMany(mappedBy = "category")
    private List<Product> products = new ArrayList<>();
}
```

`mappedBy = "category"` nói: danh sách này **phản chiếu** trường `category` của `Product`, không có cột hay bảng nào riêng. Kết quả thật: DDL của `categories` chỉ có `id` và `name`.

Đọc danh sách, kết quả thật:

```text
customer.getOrders()  -> PersistentBag, size=1
select ... from orders o1_0 where o1_0.customer_id=?
```

Hibernate thay `ArrayList` của bạn bằng `PersistentBag`, một danh sách của Hibernate biết tự nạp từ CSDL.

Quên `mappedBy`, theo tài liệu Hibernate, `@OneToMany` được hiểu là một quan hệ riêng và Hibernate tạo thêm một **bảng nối** `categories_products`. Đọc DDL để phát hiện.

---

## 1.4 EAGER là mặc định của @ManyToOne

Theo đặc tả JPA:

| Annotation | Mặc định |
|---|---|
| `@ManyToOne`, `@OneToOne` | `EAGER`, nạp ngay |
| `@OneToMany`, `@ManyToMany` | `LAZY`, nạp khi cần |

Thí nghiệm: entity `Review` có `@ManyToOne Shop shop` không khai báo `fetch`. Kết quả thật:

```text
findById(id)
  select r1_0.id,r1_0.content,s1_0.id,s1_0.city,... from reviews r1_0 left join shops s1_0 on ...

findAll()
  select r1_0.id,r1_0.content,r1_0.shop_id from reviews r1_0
  select s1_0.id,s1_0.city,... from shops s1_0 where s1_0.id=?
```

`findById` nối thêm bảng `shops` dù bạn không cần shop. `findAll` còn tệ hơn: một câu lấy mọi review, rồi **một câu cho mỗi shop**. Đó là lỗi N+1, phần 05.

Quy tắc phổ biến: **luôn** khai báo `fetch = FetchType.LAZY` cho `@ManyToOne` và `@OneToOne`, rồi chủ động nạp khi cần bằng `join fetch` hoặc `@EntityGraph`, phần 05.

---

## 1.5 Có cần quan hệ hai chiều không

| | Một chiều `@ManyToOne` | Hai chiều thêm `@OneToMany` |
|---|---|---|
| Đi từ sản phẩm tới danh mục | Có | Có |
| Đi từ danh mục tới sản phẩm | Truy vấn repository | `category.getProducts()` |
| Phải giữ hai phía đồng bộ | Không | Có, ghi chú 2 |
| Rủi ro | Ít | Danh sách lớn, vòng lặp khi tạo JSON |

Bắt đầu với một chiều `@ManyToOne`. Chỉ thêm `@OneToMany` khi phía cha thực sự **sở hữu** các con và thao tác trên chúng như một khối, như `Order` và `OrderItem`. Danh mục có hàng nghìn sản phẩm thì không nên có `List<Product>`: lấy sản phẩm bằng repository có phân trang.

---

## 1.6 Câu hỏi ôn tập

1. Một khóa ngoại trong CSDL có thể thành mấy trường trong Java?
2. `@JoinColumn` làm gì? `optional = false` ảnh hưởng DDL thế nào?
3. `mappedBy` nghĩa là gì? Quên nó thì sao?
4. Kiểu fetch mặc định của bốn loại quan hệ là gì?
5. Kể lại thí nghiệm `Review` với `@ManyToOne` mặc định. Vấn đề ở `findAll` là gì?
6. Khi nào nên có quan hệ hai chiều?
