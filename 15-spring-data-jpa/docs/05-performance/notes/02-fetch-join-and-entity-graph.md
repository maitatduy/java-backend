# 2. Fetch join và EntityGraph

## Mục lục

1. [join fetch](#21-join-fetch)
2. [Fetch collection không còn trùng lặp](#22-fetch-collection-không-còn-trùng-lặp)
3. [@EntityGraph](#23-entitygraph)
4. [Phân trang kèm fetch collection](#24-phân-trang-kèm-fetch-collection)
5. [Hai collection cùng lúc](#25-hai-collection-cùng-lúc)
6. [join và join fetch](#26-join-và-join-fetch)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 join fetch

```java
@Query("select o from Order o join fetch o.customer")
List<Order> withCustomer();
```

Kết quả thật:

```text
12 orders | statements=1
select o1_0.id,o1_0.created_at,o1_0.customer_id,c1_0.id,c1_0.created_at,c1_0.email,c1_0.full_name,o1_0.status
from orders o1_0 join customers c1_0 on c1_0.id=o1_0.customer_id
```

Từ 13 câu còn 1. `join fetch` bảo Hibernate lấy cột của khách hàng trong cùng câu và điền vào đối tượng thật, không phải proxy.

---

## 2.2 Fetch collection không còn trùng lặp

```java
@Query("select o from Order o join fetch o.items")
List<Order> withItems();
```

Kết quả thật:

```text
12 orders, 23 items | statements=1
select ... from orders o1_0 join order_items i1_0 on o1_0.id=i1_0.order_id
```

Câu SQL trả 23 dòng, mỗi dòng chi tiết một dòng, nhưng danh sách có **12** đơn hàng. Theo tài liệu Hibernate 6, kết quả có fetch collection được tự loại trùng. Ở Hibernate 5 phải viết `select distinct o` mới tránh được việc mỗi đơn hàng lặp lại nhiều lần.

Lưu ý `join` là inner join: đơn hàng không có dòng chi tiết nào bị loại. Dùng `left join fetch` nếu cần giữ.

---

## 2.3 @EntityGraph

Không muốn viết JPQL, khai báo các quan hệ cần nạp:

```java
@EntityGraph(attributePaths = {"customer", "items"})
List<Order> findByStatus(OrderStatus status);
```

Kết quả thật:

```text
11 orders, 22 items | statements=1
select ... from orders o1_0
  join customers c1_0 on c1_0.id=o1_0.customer_id
  left join order_items i1_0 on o1_0.id=i1_0.order_id
  where o1_0.status=?
```

`@EntityGraph` dùng được với method theo tên, với `@Query`, và với method có sẵn như `findAll` khi khai báo lại. Collection được nối bằng `left join`, nên đơn hàng không có dòng chi tiết vẫn được giữ.

| | `join fetch` | `@EntityGraph` |
|---|---|---|
| Viết ở | JPQL | Annotation |
| Dùng với method theo tên | Không | Có |
| Một method nhiều biến thể | Viết nhiều câu | Cùng truy vấn, khác đồ thị |

---

## 2.4 Phân trang kèm fetch collection

```java
@Query(value = "select o from Order o join fetch o.items",
       countQuery = "select count(o) from Order o")
Page<Order> pageWithItems(Pageable p);
```

Gọi với trang 0, kích thước 5. Kết quả thật:

```text
5 of 12 | statements=2
select ... from orders o1_0 join order_items i1_0 on o1_0.id=i1_0.order_id      không có offset, fetch
select count(o1_0.id) from orders o1_0
WARN HHH90003004: firstResult/maxResults specified with collection fetch; applying in memory
```

Câu SQL **không có** `offset ... fetch first`. Hibernate không thể cắt 5 đơn hàng bằng SQL vì mỗi đơn chiếm nhiều dòng, nên nó đọc **toàn bộ** rồi cắt trong bộ nhớ. Với một triệu đơn hàng, ứng dụng đọc một triệu đơn chỉ để hiện 5.

Cảnh báo `HHH90003004` trong log là dấu hiệu cần sửa. Cách sửa:

1. Phân trang chỉ trên đơn hàng, không fetch collection.
2. Nạp các dòng chi tiết bằng batch fetch ở ghi chú 3, hoặc một truy vấn thứ hai `where order_id in (...)`.

---

## 2.5 Hai collection cùng lúc

Fetch hai `List` của cùng một entity trong một câu, theo tài liệu Hibernate, ném `MultipleBagFetchException: cannot simultaneously fetch multiple bags`. Dù đổi sang `Set` để tránh lỗi, câu SQL vẫn trả **tích Descartes**: 10 dòng chi tiết nhân 10 bình luận là 100 dòng cho một đơn hàng.

Cách đúng: fetch một collection trong câu chính, collection còn lại nạp bằng batch fetch hoặc một truy vấn riêng.

---

## 2.6 join và join fetch

| | `join` | `join fetch` |
|---|---|---|
| Mục đích | Lọc, sắp xếp theo quan hệ | Nạp quan hệ vào đối tượng |
| Cột của bảng nối được chọn | Không | Có |
| Quan hệ sau đó | Vẫn là proxy, vẫn lười | Đã nạp |

`select o from Order o join o.customer c where c.email = ?` chỉ lọc. Gọi `o.getCustomer().getFullName()` sau đó vẫn sinh thêm câu SQL.

---

## 2.7 Câu hỏi ôn tập

1. `join fetch` khác `join` thế nào?
2. Fetch `o.items` trả 23 dòng SQL. Danh sách có bao nhiêu phần tử ở Hibernate 6?
3. `@EntityGraph` có lợi gì so với `join fetch`?
4. Phân trang kèm fetch collection có vấn đề gì? Cảnh báo nào báo hiệu?
5. Vì sao không fetch hai collection trong một câu?
