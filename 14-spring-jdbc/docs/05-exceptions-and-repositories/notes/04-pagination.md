# 4. Phân trang

## Mục lục

1. [Phân trang bằng limit offset](#41-phân-trang-bằng-limit-offset)
2. [Offset càng lớn càng chậm](#42-offset-càng-lớn-càng-chậm)
3. [Keyset](#43-keyset)
4. [Trang bị trôi khi có dòng mới](#44-trang-bị-trôi-khi-có-dòng-mới)
5. [Keyset với nhiều cột sắp xếp](#45-keyset-với-nhiều-cột-sắp-xếp)
6. [Đếm tổng số dòng](#46-đếm-tổng-số-dòng)
7. [Chọn cách nào](#47-chọn-cách-nào)
8. [Câu hỏi ôn tập](#48-câu-hỏi-ôn-tập)

---

## 4.1 Phân trang bằng limit offset

```java
public List<ProductRow> page(int page, int size) {
    return db.sql("select id, name, price from products order by id limit :size offset :offset")
            .param("size", size)
            .param("offset", page * size)
            .query(ProductRow.class)
            .list();
}
```

Ba quy tắc:

- **Luôn có `order by`**, và thứ tự phải duy nhất. Không có `order by`, CSDL được phép trả dòng theo thứ tự bất kỳ, hai trang có thể trùng hoặc sót dòng. Sắp theo `price` mà nhiều sản phẩm cùng giá thì thêm `id` vào cuối.
- Giới hạn `size` ở phía server, ví dụ tối đa 100, để người dùng không yêu cầu một trang một triệu dòng.
- `limit` và `offset` là giá trị nên truyền qua tham số được.

---

## 4.2 Offset càng lớn càng chậm

Thí nghiệm: 200 003 sản phẩm, lấy 20 dòng sắp theo khóa chính, mỗi truy vấn chạy 20 lần, lấy trung bình. Kết quả thật trên H2, máy thử:

| Vị trí | `limit 20 offset n` | Keyset `where id > n` |
|---|---|---|
| Đầu, n = 0 | 2 888 µs | 887 µs |
| Giữa, n = 100 000 | 2 919 µs | 340 µs |
| Cuối, n = 199 900 | 3 783 µs | 273 µs |

Lần đo đầu tiên của cả hai cách gồm cả thời gian khởi động, nên con số ở dòng đầu không đáng so. Xu hướng mới quan trọng: `offset` chậm dần khi đi sâu, keyset gần như không đổi.

`EXPLAIN` cho biết vì sao, kết quả thật:

```text
offset : /* PUBLIC.PRIMARY_KEY_F */ ORDER BY 1 OFFSET 100000 ROWS FETCH NEXT 20 ROWS ONLY
keyset : /* PUBLIC.PRIMARY_KEY_F: ID > CAST(100000 AS BIGINT) */ ... FETCH FIRST 20 ROWS ONLY
```

Với `offset`, CSDL vẫn phải đi qua 100 000 dòng đầu rồi bỏ đi. Với keyset, CSDL nhảy thẳng tới `id > 100000` trên chỉ mục. Trên bảng hàng chục triệu dòng và với các cột không phải khóa chính, khoảng cách lớn hơn nhiều.

---

## 4.3 Keyset

Thay vì số trang, client gửi lại **giá trị khóa của dòng cuối** trang trước:

```java
public List<ProductRow> after(long lastId, int size) {
    return db.sql("select id, name, price from products where id > :lastId order by id limit :size")
            .param("lastId", lastId)
            .param("size", size)
            .query(ProductRow.class)
            .list();
}
```

```text
GET /products?size=20                -> 20 dòng, dòng cuối id = 20
GET /products?after=20&size=20       -> 20 dòng tiếp theo
```

Còn gọi là phân trang bằng con trỏ. Đổi lại tốc độ, keyset **không nhảy được tới trang bất kỳ**: chỉ có trang sau, và trang trước nếu đảo điều kiện. Hợp với cuộn vô hạn, API cho máy đọc, xử lý dữ liệu theo lô.

---

## 4.4 Trang bị trôi khi có dòng mới

Sắp sản phẩm theo giá tăng dần, mỗi trang 2 dòng. Người dùng xem trang 1, trong lúc đó có người thêm `Lót chuột` giá 50 000. Người dùng bấm sang trang 2. Kết quả thật:

```text
trang 1                       : [Chuột, Bàn phím]
có dòng mới rẻ hơn
trang 2 bằng offset 2         : [Bàn phím, Màn hình]
trang 2 bằng keyset sau Bàn phím : [Màn hình]
```

Với `offset`, dòng mới đẩy mọi thứ xuống một vị trí: `Bàn phím` hiện **hai lần**. Xóa một dòng thì ngược lại, một dòng bị **bỏ sót**. Keyset không bị vì nó bắt đầu từ một giá trị, không từ một vị trí.

---

## 4.5 Keyset với nhiều cột sắp xếp

Sắp theo `price` rồi `id`, khóa của dòng cuối gồm hai giá trị. Điều kiện là so sánh **bộ giá trị**:

```sql
select name from products
 where (price, id) > (:price, :id)
 order by price, id
 limit 2
```

Kết quả thật trên H2 với khóa `(450000, 1)`: `[Màn hình]`. PostgreSQL và MySQL cũng hỗ trợ cú pháp này, theo tài liệu. Viết tay tương đương:

```sql
where price > :price or (price = :price and id > :id)
```

Cần chỉ mục trên đúng các cột sắp xếp, theo đúng thứ tự, ví dụ `(price, id)`, SQL phần 09. Sắp giảm dần thì đổi `>` thành `<`.

---

## 4.6 Đếm tổng số dòng

Giao diện kiểu "Trang 3 trên 1 250" cần thêm một câu `select count(*)` với cùng điều kiện lọc. Trên bảng lớn với bộ lọc phức tạp, câu đếm có thể chậm hơn cả câu lấy dữ liệu, và chạy lại ở mỗi trang.

Lựa chọn:

- Không hiển thị tổng, chỉ có nút trang sau. Lấy `size + 1` dòng: có dòng thừa nghĩa là còn trang sau.
- Đếm một lần, lưu tạm.
- Hiển thị số ước lượng như "hơn 1 000 kết quả".

```java
List<ProductRow> rows = db.sql("... limit :n").param("n", size + 1).query(ProductRow.class).list();
boolean hasNext = rows.size() > size;
return new Slice<>(hasNext ? rows.subList(0, size) : rows, hasNext);
```

---

## 4.7 Chọn cách nào

| | `limit offset` | Keyset |
|---|---|---|
| Nhảy tới trang bất kỳ | Được | Không |
| Tốc độ ở trang sâu | Chậm dần | Gần như không đổi |
| Dòng thêm hoặc xóa trong lúc xem | Trùng hoặc sót | Không ảnh hưởng |
| Độ phức tạp | Đơn giản | Phải gửi khóa, nhiều cột thì phức tạp hơn |
| Hợp với | Trang quản trị, bảng nhỏ | Cuộn vô hạn, API, xử lý theo lô |

Module Spring Data JPA có sẵn `Pageable`, `Page`, `Slice`, và từ Spring Data 3.1 có `ScrollPosition` cho keyset.

---

## 4.8 Câu hỏi ôn tập

1. Vì sao phân trang bắt buộc có `order by` với thứ tự duy nhất?
2. Kể lại kết quả đo `offset` và keyset. Vì sao `offset` chậm dần?
3. Keyset mất khả năng gì so với `offset`?
4. Giải thích vì sao `Bàn phím` xuất hiện hai lần ở thí nghiệm trang trôi.
5. Viết điều kiện keyset khi sắp theo `price` rồi `id`. Cần chỉ mục nào?
6. Làm sao biết còn trang sau mà không cần `count(*)`?
