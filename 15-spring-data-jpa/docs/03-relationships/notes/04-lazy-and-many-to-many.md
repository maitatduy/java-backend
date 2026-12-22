# 4. Nạp lười và ManyToMany

## Mục lục

1. [Proxy của nạp lười](#41-proxy-của-nạp-lười)
2. [getId không cần truy vấn](#42-getid-không-cần-truy-vấn)
3. [LazyInitializationException](#43-lazyinitializationexception)
4. [Cách sửa đúng và cách sửa sai](#44-cách-sửa-đúng-và-cách-sửa-sai)
5. [@ManyToMany](#45-manytomany)
6. [List xóa hết rồi chèn lại](#46-list-xóa-hết-rồi-chèn-lại)
7. [Entity cho bảng nối](#47-entity-cho-bảng-nối)
8. [Câu hỏi ôn tập](#48-câu-hỏi-ôn-tập)

---

## 4.1 Proxy của nạp lười

Trong một giao dịch, đọc sản phẩm 1 rồi lấy danh mục. Kết quả thật:

```text
select ... from products p1_0 where p1_0.id=?
category.getClass()      : Category$HibernateProxy
Hibernate.isInitialized  : false
category.getId()         : 1, chưa có câu SQL nào
category.getName()       : Phụ kiện
select c1_0.id,c1_0.name from categories c1_0 where c1_0.id=?
Hibernate.isInitialized  : true
```

`@ManyToOne(fetch = LAZY)` không đặt `null` vào trường `category`, mà đặt một **proxy**: một lớp con của `Category` do Hibernate sinh, chỉ biết `id`. Lần đầu bạn gọi một method cần dữ liệu, proxy mới truy vấn.

Với `@OneToMany`, thay vì proxy là một collection của Hibernate như `PersistentBag`, nạp khi gọi `size`, `get`, hoặc duyệt.

Hệ quả: `category.getClass()` không phải `Category.class`. Code so sánh `getClass()` trong `equals` sẽ sai với proxy. Dùng `instanceof`, hoặc `Hibernate.getClass(entity)`.

---

## 4.2 getId không cần truy vấn

Proxy đã biết `id` từ cột khóa ngoại. Kết quả thật, ngoài giao dịch:

```text
p.getCategory().getId()    : 1
p.getCategory().getName()  : LazyInitializationException
```

`getId` chạy được cả khi giao dịch đã đóng. Muốn lấy khóa ngoại mà không nạp đối tượng, gọi `getId` trên proxy là đủ.

---

## 4.3 LazyInitializationException

Đọc đơn hàng ngoài giao dịch, rồi đếm số dòng chi tiết. Kết quả thật:

```text
LazyInitializationException: failed to lazily initialize a collection of role:
  com.backend.springdatajpa.domain.Order.items: could not initialize proxy - no Session
```

`findById` chạy trong giao dịch riêng của repository và đóng phiên làm việc khi trả về. Lúc gọi `getItems().size()`, không còn phiên nào để truy vấn.

Ở ứng dụng thật, lỗi này hay xuất hiện ở tầng controller hoặc lúc Jackson tạo JSON từ entity, sau khi service đã trả về.

---

## 4.4 Cách sửa đúng và cách sửa sai

| Cách | Đánh giá |
|---|---|
| Đặt `@Transactional` trên method service, đọc đủ dữ liệu trong đó, trả DTO | Đúng |
| `join fetch` hoặc `@EntityGraph` để nạp cùng lúc, phần 05 | Đúng |
| Projection chỉ lấy cột cần, phần 02 | Đúng |
| Đổi sang `FetchType.EAGER` | Sai: mọi truy vấn đều nạp, gây N+1 ở chỗ khác |
| Bật `open-in-view` | Che lỗi, truy vấn chạy ở tầng web, phần 00 ghi chú 3 |
| `hibernate.enable_lazy_load_no_trans=true` | Theo tài liệu Hibernate là anti-pattern: mỗi lần nạp mở một phiên và kết nối mới |

`LazyInitializationException` là triệu chứng, không phải bệnh. Bệnh là không biết method cần dữ liệu nào. Sửa bằng cách nói rõ điều đó ở service.

---

## 4.5 @ManyToMany

Bài viết có nhiều chủ đề, chủ đề thuộc nhiều bài viết:

```java
@ManyToMany
@JoinTable(name = "article_topic_set",
        joinColumns = @JoinColumn(name = "article_id"),
        inverseJoinColumns = @JoinColumn(name = "topic_id"))
Set<Topic> topicSet = new HashSet<>();
```

Kết quả thật, DDL:

```sql
create table article_topic_set (article_id bigint not null, topic_id bigint not null,
    primary key (article_id, topic_id))
```

Hibernate tự quản lý bảng nối, không có entity cho nó.

---

## 4.6 List xóa hết rồi chèn lại

Cùng quan hệ, một lần khai báo bằng `List`, một lần bằng `Set`. Bài viết có 3 chủ đề, bỏ chủ đề `sql`. Kết quả thật:

```text
List:
  delete from article_topics where article_id=?
  insert into article_topics (article_id,topic_id) values (?,?)
  insert into article_topics (article_id,topic_id) values (?,?)

Set:
  delete from article_topic_set where article_id=? and topic_id=?
```

DDL cũng khác: bảng của `List` **không có khóa chính**, bảng của `Set` có khóa chính hai cột.

Với `List` không có cột thứ tự, Hibernate coi đó là một túi có thể chứa trùng lặp, không xác định được dòng nào cần xóa, nên xóa hết rồi chèn lại. Bài viết có 100 chủ đề, bỏ một chủ đề là 1 câu `delete` và 99 câu `insert`.

Dùng `Set` cho `@ManyToMany`, kèm `equals` và `hashCode` an toàn của phần 01 ghi chú 4.

---

## 4.7 Entity cho bảng nối

Ngay khi bảng nối cần thêm một cột, như thời điểm gắn chủ đề hay người gắn, `@ManyToMany` không còn đủ. Biến bảng nối thành một entity:

```java
@Entity
@Table(name = "article_topics")
public class ArticleTopic {
    @Id @GeneratedValue Long id;
    @ManyToOne(fetch = FetchType.LAZY) Article article;
    @ManyToOne(fetch = FetchType.LAZY) Topic topic;
    Instant taggedAt;
}
```

Hai `@ManyToOne` thay cho một `@ManyToMany`. Nhiều nhóm phát triển dùng cách này ngay từ đầu, vì nghiệp vụ gần như luôn cần thêm cột sau này, và `@ManyToOne` dễ kiểm soát hơn.

`Order` và `OrderItem` của lab là ví dụ: `OrderItem` chính là bảng nối giữa đơn hàng và sản phẩm, có thêm số lượng và đơn giá.

---

## 4.8 Câu hỏi ôn tập

1. Trường `@ManyToOne(fetch = LAZY)` chứa gì khi chưa nạp? Khi nào nó truy vấn?
2. Vì sao `getId` trên proxy không cần truy vấn và chạy được ngoài giao dịch?
3. `LazyInitializationException` xảy ra khi nào? Kể ba cách sửa đúng.
4. Vì sao đổi sang `EAGER` là cách sửa sai?
5. Kể lại thí nghiệm `List` và `Set` trong `@ManyToMany`. Vì sao `List` xóa hết?
6. Khi nào biến bảng nối thành entity?
