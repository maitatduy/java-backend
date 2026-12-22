# 3. Truy vấn động an toàn

## Mục lục

1. [Bộ lọc tùy chọn](#31-bộ-lọc-tùy-chọn)
2. [Xây câu SQL từng phần](#32-xây-câu-sql-từng-phần)
3. [LIKE và ký tự đại diện của người dùng](#33-like-và-ký-tự-đại-diện-của-người-dùng)
4. [Không truyền tên cột bằng tham số](#34-không-truyền-tên-cột-bằng-tham-số)
5. [Nối chuỗi vào order by](#35-nối-chuỗi-vào-order-by)
6. [Danh sách cho phép](#36-danh-sách-cho-phép)
7. [Câu hỏi ôn tập](#37-câu-hỏi-ôn-tập)

---

## 3.1 Bộ lọc tùy chọn

Trang tìm sản phẩm có bốn ô lọc, người dùng điền ô nào thì lọc theo ô đó, cộng một lựa chọn sắp xếp:

```java
public record Filter(String name, BigDecimal minPrice, BigDecimal maxPrice, Boolean inStock) {}
```

Có hai cách sai thường gặp:

- Viết 16 câu SQL cho 16 tổ hợp ô lọc.
- Nối giá trị người dùng gõ thẳng vào câu SQL.

Cách đúng: **câu SQL** được xây động từ các mảnh cố định do bạn viết, còn **giá trị** luôn đi qua tham số.

---

## 3.2 Xây câu SQL từng phần

```java
public List<String> search(Filter f, String sort) {
    StringBuilder sql = new StringBuilder("select name from products where 1 = 1");
    Map<String, Object> p = new HashMap<>();

    if (f.name() != null && !f.name().isBlank()) {
        sql.append(" and lower(name) like lower(:name) escape '\\'");
        p.put("name", "%" + escapeLike(f.name()) + "%");
    }
    if (f.minPrice() != null) {
        sql.append(" and price >= :minPrice");
        p.put("minPrice", f.minPrice());
    }
    if (f.maxPrice() != null) {
        sql.append(" and price <= :maxPrice");
        p.put("maxPrice", f.maxPrice());
    }
    if (Boolean.TRUE.equals(f.inStock())) {
        sql.append(" and stock > 0");
    }
    sql.append(" order by ").append(sortColumn(sort));

    return db.sql(sql.toString()).params(p).query(String.class).list();
}
```

`where 1 = 1` giúp mọi điều kiện sau đều bắt đầu bằng `and`, khỏi phải nhớ điều kiện nào là điều kiện đầu tiên.

Kết quả thật, câu SQL được sinh và kết quả:

| Bộ lọc | Câu SQL sau `where 1 = 1` | Kết quả |
|---|---|---|
| Không có gì | `order by id` | `[Bàn phím, Chuột, Màn hình]` |
| Tên `MÀN`, sắp theo giá | `and lower(name) like lower(:name) escape '\' order by price` | `[Màn hình]` |
| Giá 150000 tới 500000, còn hàng, giá giảm dần | `and price >= :minPrice and price <= :maxPrice and stock > 0 order by price desc` | `[Bàn phím, Chuột]` |

Mọi mảnh SQL là hằng chuỗi trong code. Người dùng chỉ quyết định mảnh nào được ghép vào, không bao giờ quyết định nội dung của mảnh.

Tìm `MÀN` ra `Màn hình` nhờ `lower` ở cả hai vế. Điều này chỉ đúng khi dữ liệu được lưu đúng bảng mã, phần 00 ghi chú 3 mục 3.6.

---

## 3.3 LIKE và ký tự đại diện của người dùng

Trong `LIKE`, `%` khớp mọi chuỗi và `_` khớp một ký tự. Nếu người dùng gõ chính các ký tự đó vào ô tìm kiếm:

| Giá trị gửi đi | Kết quả thật |
|---|---|
| `%%%`, không thoát | `[Bàn phím, Chuột, Màn hình]`, khớp mọi sản phẩm |
| `%` đã thoát thành `%\%%` với `escape '\'` | `[]`, không sản phẩm nào chứa ký tự `%` |

Đây không phải SQL injection, vì giá trị vẫn đi qua tham số. Nhưng nó cho phép người dùng làm điều bạn không định cho phép, và một mẫu như `%a%b%c%d%` trên bảng lớn có thể rất chậm.

Hàm thoát:

```java
static String escapeLike(String s) {
    return s.replace("\\", "\\\\").replace("%", "\\%").replace("_", "\\_");
}
```

Thoát ký tự thoát `\` **trước tiên**, nếu không các `\` vừa thêm sẽ bị thoát lần nữa.

---

## 3.4 Không truyền tên cột bằng tham số

Thử cho người dùng chọn cột sắp xếp bằng tham số:

```java
db.sql("select name from products order by :col").param("col", "price").query(String.class).list();
```

Kết quả thật:

```text
DataIntegrityViolationException: PreparedStatementCallback; SQL [select name from products order by ?];
Data conversion error converting "price"
   cause NumberFormatException: For input string: "price"
```

Tham số chỉ thay được **giá trị**, không thay được tên cột, tên bảng hay từ khóa như `desc`. Câu lệnh được CSDL phân tích trước khi có giá trị tham số, nên `order by ?` có nghĩa là sắp theo một giá trị. H2 hiểu giá trị số ở đây là thứ tự cột và cố đổi `"price"` thành số. Theo tài liệu PostgreSQL, `order by $1` với một chuỗi là sắp theo một hằng số, câu lệnh chạy được nhưng thứ tự không đổi.

Tên cột vì vậy phải nằm trong chuỗi SQL. Câu hỏi là đưa vào thế nào cho an toàn.

---

## 3.5 Nối chuỗi vào order by

Cách sai: nối thẳng giá trị người dùng gửi lên. Thí nghiệm với `sort = "id; delete from order_items"`:

```java
db.sql("select name from products order by " + sort).query(String.class).list();
```

Kết quả thật:

```text
kết quả truy vấn                 : [Bàn phím, Chuột, Màn hình]
select count(*) from order_items : 0      trước đó là 3
```

Truy vấn trả kết quả bình thường, không có lỗi nào, nhưng **toàn bộ chi tiết đơn hàng đã bị xóa**. H2 chạy cả hai câu lệnh trong chuỗi. Theo tài liệu từng driver, nhiều driver mặc định từ chối nhiều câu lệnh trong một lần gọi, nhưng một mảnh như `id, (select ...)` vẫn đủ để đọc dữ liệu không được phép. Không được dựa vào driver để chặn.

Mọi thứ nối vào chuỗi SQL đều phải là giá trị do **bạn** kiểm soát hoàn toàn.

---

## 3.6 Danh sách cho phép

```java
private static final Map<String, String> SORTS = Map.of(
        "name", "name",
        "price", "price",
        "-price", "price desc");

private static String sortColumn(String sort) {
    return sort == null ? "id" : SORTS.getOrDefault(sort, "id");
}
```

Người dùng gửi một **khóa**, code tra ra một mảnh SQL viết sẵn. Khóa lạ thì dùng mặc định. Kết quả thật với `sort = "price; drop table products"`: câu SQL là `... order by id`, kết quả `[Bàn phím, Chuột, Màn hình]`, bảng vẫn nguyên.

Dòng kiểm tra `null` không thừa: `Map.of(...).getOrDefault(null, ...)` ném `NullPointerException`, kết quả thật trong lần chạy đầu tiên của thí nghiệm khi quên dòng này.

Cùng cách này áp dụng cho tên bảng, chiều sắp xếp, tên cột trong `select`. Không dùng danh sách **cấm** như "loại bỏ dấu `;`", vì luôn có cách viết mà danh sách cấm không lường trước.

---

## 3.7 Câu hỏi ôn tập

1. Trong truy vấn động, phần nào được xây từ dữ liệu người dùng và phần nào không bao giờ?
2. `where 1 = 1` dùng để làm gì?
3. Vì sao phải thoát `%` và `_` dù giá trị đã đi qua tham số? Vì sao thoát `\` trước tiên?
4. Vì sao không truyền tên cột sắp xếp bằng tham số được?
5. Mô tả thí nghiệm nối chuỗi vào `order by` và hậu quả.
6. Viết hàm chọn cột sắp xếp an toàn với danh sách cho phép. Vì sao danh sách cho phép tốt hơn danh sách cấm?
