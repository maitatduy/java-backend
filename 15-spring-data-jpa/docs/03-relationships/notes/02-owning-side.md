# 2. Phía sở hữu

## Mục lục

1. [Một cột, hai phía](#21-một-cột-hai-phía)
2. [Chỉ thêm vào phía nghịch](#22-chỉ-thêm-vào-phía-nghịch)
3. [Sửa phía sở hữu](#23-sửa-phía-sở-hữu)
4. [Method trợ giúp](#24-method-trợ-giúp)
5. [Vòng lặp khi in và tạo JSON](#25-vòng-lặp-khi-in-và-tạo-json)
6. [Câu hỏi ôn tập](#26-câu-hỏi-ôn-tập)

---

## 2.1 Một cột, hai phía

Cột `products.category_id` chỉ có một giá trị. Nhưng trong Java có hai nơi nói về nó: `product.category` và `category.products`. Nếu hai nơi nói khác nhau, Hibernate tin ai?

Theo đặc tả JPA: phía **không** có `mappedBy` là **phía sở hữu**, và chỉ phía sở hữu được dùng để ghi khóa ngoại. Với `@ManyToOne` và `@OneToMany`, phía sở hữu luôn là `@ManyToOne`, nơi có cột.

| Phía | Trường | Vai trò |
|---|---|---|
| Sở hữu | `Product.category` | Quyết định giá trị `category_id` |
| Nghịch | `Category.products` có `mappedBy` | Chỉ để đọc, Hibernate bỏ qua khi ghi |

---

## 2.2 Chỉ thêm vào phía nghịch

Trong một giao dịch, thêm sản phẩm 2 vào danh sách của danh mục 2:

```java
Category c = categories.findById(2L).orElseThrow();
Product p = products.findById(2L).orElseThrow();
c.getProducts().add(p);
```

Kết quả thật:

```text
sql            : select ... from categories ... ; select ... from products ...
không có update
category_id    : 1, vẫn là danh mục cũ
```

Không lỗi, không cảnh báo, không có gì được ghi. Code trông đúng, giao dịch commit, dữ liệu không đổi.

---

## 2.3 Sửa phía sở hữu

```java
Product p = products.findById(2L).orElseThrow();
p.setCategory(categories.getReferenceById(2L));
```

Kết quả thật:

```text
update products set category_id=?,name=?,price=?,stock=?,version=? where id=? and version=?
category_id : 2
```

`getReferenceById` trả một proxy mà không truy vấn, đủ để gán khóa ngoại. Kết quả thật: không có câu `select` nào cho `categories`.

---

## 2.4 Method trợ giúp

Sửa phía sở hữu là đủ cho CSDL, nhưng phía nghịch trong bộ nhớ vẫn lệch: `category.getProducts()` trong cùng giao dịch chưa có sản phẩm mới. Code đọc danh sách ngay sau đó sẽ sai.

Giữ hai phía đồng bộ bằng method trợ giúp ở phía cha:

```java
public class Order {
    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<OrderItem> items = new ArrayList<>();

    public void addItem(Product product, int quantity) {
        items.add(new OrderItem(this, product, quantity, product.getPrice()));
    }

    public void removeItem(OrderItem item) {
        items.remove(item);
    }
}
```

`OrderItem` nhận `order` trong constructor, nên một dòng chi tiết **không thể** được tạo mà thiếu phía sở hữu. Constructor của `OrderItem` để package-private, chỉ `Order` tạo được.

Quy tắc chung:

- Không để lộ setter của danh sách. Getter trả danh sách, hoặc tốt hơn là một bản chỉ đọc.
- Mọi thay đổi quan hệ đi qua method trợ giúp, method đó sửa cả hai phía.

---

## 2.5 Vòng lặp khi in và tạo JSON

Quan hệ hai chiều tạo một vòng: đơn hàng trỏ tới các dòng chi tiết, mỗi dòng trỏ lại đơn hàng.

- `toString` in cả hai phía sẽ gọi nhau mãi, theo tài liệu Java là `StackOverflowError`. Lab chỉ in `id` và các trường đơn giản.
- Jackson tạo JSON từ entity cũng đi theo vòng và lỗi, đồng thời nạp lười mọi thứ trên đường đi.

Cách tránh triệt để: không trả entity ra API. Chuyển sang DTO hoặc projection ở service, phần 02 ghi chú 3.

---

## 2.6 Câu hỏi ôn tập

1. Phía sở hữu là phía nào? Vì sao chỉ một phía được ghi?
2. Chỉ thêm sản phẩm vào `category.getProducts()` thì CSDL thay đổi gì? Kể lại thí nghiệm.
3. `getReferenceById` khác `findById` thế nào khi dùng để gán khóa ngoại?
4. Vì sao vẫn nên sửa cả hai phía dù CSDL chỉ cần phía sở hữu?
5. Viết method `addItem` giữ hai phía đồng bộ.
6. Vì sao trả entity hai chiều ra API là ý tưởng tồi?
