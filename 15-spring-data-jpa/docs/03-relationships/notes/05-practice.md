# 5. Thực hành

## Mục lục

1. [Cấu trúc code gợi ý](#51-cấu-trúc-code-gợi-ý)
2. [Nội dung từng file](#52-nội-dung-từng-file)
3. [Lỗi thường gặp khi chạy](#53-lỗi-thường-gặp-khi-chạy)
4. [Cách chạy](#54-cách-chạy)
5. [Bài tập](#55-bài-tập)
6. [Tự kiểm tra](#56-tự-kiểm-tra)

---

## 5.1 Cấu trúc code gợi ý

Đặt code của phần này trong package `com.backend.springdatajpa.relations`.

```text
src/main/java/com/backend/springdatajpa/
├── domain/
│   ├── Category.java
│   ├── Product.java
│   ├── Customer.java
│   ├── Order.java
│   └── OrderItem.java
└── relations/
    ├── theory/
    │   ├── OwningSideDemo.java
    │   ├── CascadeDemo.java
    │   └── LazyDemo.java
    ├── service/
    │   └── OrderService.java
    └── exercises/
        ├── Ex01...java
        └── Ex10BrokenOrder.java
```

Quy tắc đặt tên và tổ chức:

- Mọi `@ManyToOne` có `fetch = FetchType.LAZY`.
- Phía cha có method trợ giúp `addX`, `removeX`. Không có setter cho danh sách.
- Service có `@Transactional`, đọc đủ dữ liệu bên trong và trả DTO.

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `Order.java`, `OrderItem.java` | Ghi chú 1 đến 3 | Hai chiều, `cascade = ALL`, `orphanRemoval`, `addItem`, `removeItem` |
| `Product.java`, `Category.java` | Ghi chú 1, 2 | `@ManyToOne` lười, không cascade |
| `OwningSideDemo.java` | Ghi chú 2 | Chỉ sửa phía nghịch rồi kiểm tra CSDL bằng `JdbcClient` |
| `CascadeDemo.java` | Ghi chú 3 | Lưu đơn có hai dòng, bỏ một dòng, xóa đơn, đọc câu SQL |
| `LazyDemo.java` | Ghi chú 4 | Proxy, `getId`, `LazyInitializationException` |
| `OrderService.java` | Ghi chú 4 | `placeOrder` và `findOrderDetail` trả DTO trong giao dịch |

Gợi ý khi viết:

- Kiểm tra kết quả bằng `JdbcClient` đọc thẳng bảng, không qua entity.
- In `Hibernate.isInitialized(...)` trước và sau mỗi lần truy cập quan hệ.

---

## 5.3 Lỗi thường gặp khi chạy

| Thông báo hoặc hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| Thêm vào danh sách nhưng khóa ngoại không đổi | Chỉ sửa phía nghịch | Sửa phía sở hữu, dùng method trợ giúp |
| Xuất hiện bảng `categories_products` lạ | Quên `mappedBy` | Thêm `mappedBy` |
| `TransientObjectException: ... references an unsaved transient instance` | Tham chiếu tới entity mới chưa lưu, không có cascade | Lưu cha trước hoặc thêm cascade đúng chỗ |
| `LazyInitializationException: ... could not initialize proxy - no Session` | Truy cập quan hệ lười sau khi giao dịch đóng | `@Transactional` ở service, `join fetch`, DTO |
| `Referential integrity constraint violation` khi xóa | Xóa cha còn con, không cascade | Xử lý con trước, hoặc chặn xóa |
| Câu `select` thừa nối bảng không cần | `@ManyToOne` để `EAGER` mặc định | `fetch = FetchType.LAZY` |
| `StackOverflowError` khi in hoặc tạo JSON | `toString` hoặc Jackson đi vòng hai chiều | Không in quan hệ, trả DTO |
| Bỏ một phần tử, xóa hết bảng nối rồi chèn lại | `@ManyToMany` dùng `List` | Dùng `Set` |

---

## 5.4 Cách chạy

```powershell
mvn test -Dtest="OwningSideDemoTest,CascadeDemoTest,LazyDemoTest"
```

Đọc thẳng bảng để kiểm tra trong test:

```java
db.sql("select category_id from products where id = 2").query(Long.class).single();
```

---

## 5.5 Bài tập

1. **Sơ đồ:** vẽ sơ đồ năm bảng của dữ liệu mẫu và sơ đồ năm entity, đánh dấu phía sở hữu của mỗi quan hệ.
2. **EAGER mặc định:** bỏ `fetch = LAZY` khỏi `Product.category`, gọi `findById` và `findAll`, đếm câu SQL.
3. **Phía nghịch:** tái hiện thí nghiệm ở ghi chú 2 mục 2.2, rồi sửa bằng method trợ giúp.
4. **Cascade:** lưu một đơn hàng ba dòng chi tiết bằng một lời gọi `save`. Đếm câu `insert`.
5. **orphanRemoval:** bỏ một dòng chi tiết khỏi đơn hàng. Làm lại sau khi tắt `orphanRemoval`. So sánh.
6. **TransientObjectException:** tái hiện ghi chú 3 mục 3.5, sửa bằng hai cách.
7. **Nạp lười:** in lớp của proxy, gọi `getId` và `getName` trong và ngoài giao dịch.
8. **Chi tiết đơn hàng:** viết `OrderService.findOrderDetail(id)` trả DTO gồm tên khách và các dòng chi tiết, gọi từ ngoài giao dịch không lỗi.
9. **ManyToMany:** tái hiện ghi chú 4 mục 4.6 với `List` và `Set`, rồi chuyển sang entity bảng nối có thêm `taggedAt`.
10. **Tìm lỗi:** đoạn code dưới đây có đúng năm lỗi. Tìm và sửa cả năm.

```java
@Entity
@Table(name = "orders")
public class Ex10BrokenOrder {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(cascade = CascadeType.ALL)
    @JoinColumn(name = "customer_id")
    private Customer customer;

    @OneToMany(cascade = CascadeType.ALL)
    private List<OrderItem> items = new ArrayList<>();

    public void addItem(OrderItem item) {
        items.add(item);
    }

    public List<OrderItem> getItems() { return items; }

    @Override
    public String toString() {
        return "Order[id=" + id + ", items=" + items + "]";
    }
}
```

Gợi ý: `@ManyToOne` không lười, cascade trên `@ManyToOne`, thiếu `mappedBy`, method trợ giúp không gán phía sở hữu, `toString` in danh sách lười.

---

## 5.6 Tự kiểm tra

Sau khi hoàn thành, bạn nên tự trả lời được mà không cần xem tài liệu:

- Một khóa ngoại ánh xạ thành `@ManyToOne` và `@OneToMany` thế nào, `mappedBy` nghĩa là gì.
- Kiểu fetch mặc định và vì sao luôn đặt `LAZY` cho `@ManyToOne`.
- Phía sở hữu là gì, vì sao chỉ sửa phía nghịch không ghi được gì.
- Cascade nào đặt ở đâu, `orphanRemoval` khác `REMOVE` thế nào.
- Proxy hoạt động ra sao, khi nào ném `LazyInitializationException`, cách sửa đúng.
- Vì sao `@ManyToMany` nên dùng `Set`, và khi nào biến bảng nối thành entity.
