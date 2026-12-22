# 3. ResultSetExtractor và RowCallbackHandler

## Mục lục

1. [Khi một đối tượng trải trên nhiều dòng](#31-khi-một-đối-tượng-trải-trên-nhiều-dòng)
2. [ResultSetExtractor gom đơn hàng](#32-resultsetextractor-gom-đơn-hàng)
3. [Đơn hàng không có dòng chi tiết](#33-đơn-hàng-không-có-dòng-chi-tiết)
4. [RowCallbackHandler](#34-rowcallbackhandler)
5. [So sánh ba kiểu callback](#35-so-sánh-ba-kiểu-callback)
6. [Một JOIN hay hai truy vấn](#36-một-join-hay-hai-truy-vấn)
7. [Câu hỏi ôn tập](#37-câu-hỏi-ôn-tập)

---

## 3.1 Khi một đối tượng trải trên nhiều dòng

Muốn đọc đơn hàng kèm các dòng chi tiết:

```java
public record Item(long productId, int quantity, BigDecimal unitPrice) {}
public record OrderView(long id, String status, List<Item> items) {}
```

Câu SQL nối hai bảng:

```sql
select o.id, o.status, i.product_id, i.quantity, i.unit_price
from orders o
left join order_items i on i.order_id = o.id
order by o.id, i.product_id
```

Kết quả thật: **3 dòng** cho **2 đơn hàng**. Đơn 1 có hai sản phẩm nên xuất hiện hai lần.

`RowMapper` biến mỗi dòng thành một đối tượng, nên sẽ cho 3 đối tượng thay vì 2. Cần một callback nhìn thấy **toàn bộ** `ResultSet`.

---

## 3.2 ResultSetExtractor gom đơn hàng

```java
ResultSetExtractor<List<OrderView>> extractor = rs -> {
    Map<Long, OrderView> byId = new LinkedHashMap<>();
    while (rs.next()) {
        long id = rs.getLong("id");
        OrderView order = byId.get(id);
        if (order == null) {
            order = new OrderView(id, rs.getString("status"), new ArrayList<>());
            byId.put(id, order);
        }
        long productId = rs.getLong("product_id");
        if (!rs.wasNull()) {
            order.items().add(new Item(productId, rs.getInt("quantity"), rs.getBigDecimal("unit_price")));
        }
    }
    return new ArrayList<>(byId.values());
};

List<OrderView> orders = jdbc.query(sql, extractor);
```

Kết quả thật:

```text
[OrderView[id=1, status=NEW, items=[Item[productId=1, quantity=1, unitPrice=450000.00],
                                    Item[productId=2, quantity=2, unitPrice=200000.00]]],
 OrderView[id=2, status=PAID, items=[Item[productId=3, quantity=1, unitPrice=3200000.00]]]]
```

Khác với `RowMapper`:

- **Bạn** gọi `rs.next()`, vì bạn quyết định duyệt thế nào.
- Callback được gọi **một lần** cho cả kết quả, trả về một giá trị bất kỳ.
- Vẫn không đóng `rs`. Template lo việc đó.

`LinkedHashMap` giữ thứ tự theo `order by`, `HashMap` thì không.

---

## 3.3 Đơn hàng không có dòng chi tiết

Với `LEFT JOIN`, một đơn hàng chưa có sản phẩm vẫn xuất hiện một dòng, các cột của `order_items` đều `NULL`. Nếu không kiểm tra, `rs.getLong("product_id")` trả `0` và bạn thêm một `Item` giả có `productId = 0`.

Kết quả thật với một đơn hàng mới chưa có dòng chi tiết nào:

```text
chỉ đọc rs.getLong("product_id")          -> [productId=0]
đọc rồi kiểm tra rs.wasNull()             -> [no item]
```

Vì vậy đoạn code ở mục 3.2 gọi `rs.wasNull()` ngay sau khi đọc `product_id`, và đơn hàng rỗng có `items=[]`.

Đây là lý do nên test extractor với ba trường hợp: đơn không có dòng chi tiết, đơn có một dòng, đơn có nhiều dòng.

---

## 3.4 RowCallbackHandler

Khi chỉ cần **làm gì đó** với mỗi dòng mà không cần giữ danh sách, ví dụ cộng dồn, ghi ra file, đẩy sang hệ thống khác:

```java
long[] total = {0};
jdbc.query("select stock from products", (RowCallbackHandler) rs -> total[0] += rs.getInt(1));
```

Kết quả thật: `total = 38`, tức 10 + 25 + 3.

Như `RowMapper`, template gọi `next()` hộ bạn và gọi callback cho từng dòng. Khác ở chỗ callback không trả về gì, nên bộ nhớ không phình theo số dòng. Phép ép kiểu `(RowCallbackHandler)` cần thiết vì lambda này khớp với nhiều overload của `query`.

Cộng dồn đơn giản như trên thì `select sum(stock)` để CSDL làm còn tốt hơn. `RowCallbackHandler` hợp với việc xử lý từng dòng mà SQL không làm được.

---

## 3.5 So sánh ba kiểu callback

| | `RowMapper` | `ResultSetExtractor` | `RowCallbackHandler` |
|---|---|---|---|
| Gọi mấy lần | Mỗi dòng một lần | Một lần | Mỗi dòng một lần |
| Ai gọi `next()` | Template | Bạn | Template |
| Trả về | Một đối tượng mỗi dòng | Một giá trị bất kỳ | Không có |
| `query` trả về | `List<T>` | Giá trị của extractor | `void` |
| Hợp với | Mỗi dòng là một đối tượng | Gom nhiều dòng, dựng cây | Xử lý tuần tự, không giữ |

---

## 3.6 Một JOIN hay hai truy vấn

Có hai cách đọc đơn hàng kèm chi tiết:

| Cách | Số truy vấn | Nhược điểm |
|---|---|---|
| Một `JOIN` và extractor | 1 | Dữ liệu đơn hàng lặp lại trên mỗi dòng chi tiết, code gom phức tạp hơn |
| Đọc đơn hàng, rồi một truy vấn `where order_id in (...)` cho chi tiết | 2 | Hai lần đi tới CSDL |

Cách **không** được dùng: đọc danh sách đơn hàng rồi chạy một truy vấn chi tiết **cho mỗi đơn**. Với 100 đơn là 101 truy vấn. Đây là lỗi N+1 mà module JDBC phần 04 đã đo, và sẽ gặp lại trong JPA.

Khi một đơn có rất nhiều dòng chi tiết, hoặc khi phải phân trang theo đơn hàng, cách hai truy vấn thường dễ làm đúng hơn. `LIMIT 10` trên một câu `JOIN` giới hạn 10 **dòng**, không phải 10 đơn hàng.

---

## 3.7 Câu hỏi ôn tập

1. Vì sao `RowMapper` không phù hợp để đọc đơn hàng kèm chi tiết bằng một câu `JOIN`?
2. Trong `ResultSetExtractor`, ai gọi `rs.next()`, ai đóng `rs`?
3. Điều gì xảy ra nếu quên `rs.wasNull()` sau khi đọc `product_id` trong `LEFT JOIN`?
4. Vì sao dùng `LinkedHashMap` thay cho `HashMap` khi gom?
5. Khi nào chọn `RowCallbackHandler` thay vì `RowMapper`?
6. Vì sao `LIMIT 10` trên câu `JOIN` không cho 10 đơn hàng? Nêu cách đọc 10 đơn hàng kèm chi tiết.
