# 1. Các method đọc dữ liệu

## Mục lục

1. [Chọn theo hình dạng kết quả](#11-chọn-theo-hình-dạng-kết-quả)
2. [queryForObject](#12-queryforobject)
3. [queryForList với một kiểu](#13-queryforlist-với-một-kiểu)
4. [queryForList và queryForMap không kiểu](#14-queryforlist-và-queryformap-không-kiểu)
5. [query với RowMapper](#15-query-với-rowmapper)
6. [Tham số](#16-tham-số)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Chọn theo hình dạng kết quả

Trước khi viết, trả lời hai câu: kết quả có **bao nhiêu dòng**, mỗi dòng có **bao nhiêu cột**.

| Dòng | Cột | Method | Trả về |
|---|---|---|---|
| Đúng 1 | 1 | `queryForObject(sql, Type.class, args)` | `Type` |
| Đúng 1 | Nhiều | `queryForObject(sql, rowMapper, args)` | Đối tượng của bạn |
| Nhiều | 1 | `queryForList(sql, Type.class, args)` | `List<Type>` |
| Nhiều | Nhiều | `query(sql, rowMapper, args)` | `List` đối tượng của bạn |
| Nhiều, cần gom | Nhiều | `query(sql, resultSetExtractor, args)` | Bất kỳ, ghi chú 3 |

`queryForList` không kiểu và `queryForMap` trả `Map`, chỉ nên dùng để thử nhanh.

---

## 1.2 queryForObject

Dạng một cột, chỉ định kiểu:

```java
String name = jdbc.queryForObject("select name from products where id = ?", String.class, 1);
```

Kết quả thật: `Bàn phím`.

Những gì `queryForObject` kiểm tra hộ bạn, kết quả thật:

| Câu SQL | Kết quả |
|---|---|
| id 1 | `Bàn phím` |
| id 99, không có dòng | `EmptyResultDataAccessException: Incorrect result size: expected 1, actual 0` |
| `price < 1000000`, có 2 dòng | `IncorrectResultSizeDataAccessException: Incorrect result size: expected 1, actual 2` |
| Chọn 2 cột với `String.class` | `IncorrectResultSetColumnCountException: Incorrect column count: expected 1, actual 2` |
| Đọc cột `name` thành `Integer.class` | `DataIntegrityViolationException`, gốc là `NumberFormatException: For input string: "Bàn phím"` |
| Cột `note` là `NULL` | trả `null` |

Dòng cuối quan trọng: có dòng nhưng giá trị là `NULL` thì nhận `null`, không phải ngoại lệ. Ghi chú 4 nói về bẫy này.

Dạng nhiều cột thì truyền `RowMapper` thay cho kiểu:

```java
ProductRow p = jdbc.queryForObject("select * from products where id = ?", productMapper, 1);
```

---

## 1.3 queryForList với một kiểu

```java
List<String> names = jdbc.queryForList("select name from products order by id", String.class);
```

Kết quả thật: `[Bàn phím, Chuột, Màn hình]`.

Tham số `String.class` là kiểu của **mỗi phần tử**, và câu SQL phải trả đúng một cột. Không có dòng nào thì nhận danh sách rỗng.

Có `order by` vì không có nó, CSDL được quyền trả các dòng theo bất kỳ thứ tự nào. H2 thường trả theo khóa chính, PostgreSQL thì không chắc. Một test so sánh danh sách mà quên `order by` có thể xanh trên H2 và đỏ trên CSDL thật.

---

## 1.4 queryForList và queryForMap không kiểu

```java
List<Map<String, Object>> rows = jdbc.queryForList("select id, name from products where id = 1");
Map<String, Object> row = jdbc.queryForMap("select id, price from products where id = 1");
```

Kết quả thật:

```text
rows                      = [{ID=1, NAME=Bàn phím}]
row                       = {ID=1, PRICE=450000.00}
row.get("PRICE") có kiểu  = java.math.BigDecimal
lớp của mỗi Map           = org.springframework.util.LinkedCaseInsensitiveMap
rows.get(0).get("name")   = Bàn phím
```

- H2 trả tên cột chữ hoa, nhưng Map không phân biệt hoa thường nên `get("name")` vẫn được.
- Giá trị giữ kiểu Java mà driver chọn: `DECIMAL` thành `BigDecimal`, `BIGINT` thành `Long`.
- `queryForMap` cũng đòi đúng một dòng như `queryForObject`.

Dùng Map trong code thật thì mọi chỗ đọc phải ép kiểu và gõ tên cột dạng chuỗi. Đổi tên cột trong SQL là lỗi chỉ lộ ra khi chạy. Hãy ánh xạ sang record.

---

## 1.5 query với RowMapper

```java
public record ProductRow(Long id, String name, BigDecimal price, int stock) {}

RowMapper<ProductRow> mapper = (rs, rowNum) -> new ProductRow(
        rs.getLong("id"), rs.getString("name"), rs.getBigDecimal("price"), rs.getInt("stock"));

List<ProductRow> list = jdbc.query("select * from products where id <= ? order by id", mapper, 2);
```

Kết quả thật:

```text
[ProductRow[id=1, name=Bàn phím, price=450000.00, stock=10],
 ProductRow[id=2, name=Chuột, price=200000.00, stock=25]]
```

Tham số `rowNum` là số thứ tự dòng, bắt đầu từ 0. Kết quả thật với `(rs, n) -> n + ":" + rs.getString(1)`: `[0:Bàn phím, 1:Chuột, 2:Màn hình]`.

Nên khai báo mapper một lần làm hằng số trong repository, dùng lại cho mọi truy vấn trả cùng kiểu.

---

## 1.6 Tham số

Các giá trị sau câu SQL là varargs, gán lần lượt cho từng dấu `?`:

```java
jdbc.queryForList("select name from products where price between ? and ? order by id",
        String.class, 100000, 500000);
```

Hai bẫy hay gặp:

- **Thứ tự sai** không báo lỗi nếu kiểu tương thích. `where id = ? and stock >= ?` nhận `qty, id` thay cho `id, qty` vẫn chạy, chỉ trả sai.
- **Danh sách cho `IN`** không dùng được với `?`. Kết quả thật khi truyền `List.of(1, 3)` cho `where id in (?)`:

```text
DataIntegrityViolationException: ... Data conversion error converting "JAVA_OBJECT to BIGINT"
```

Phần 02 dùng `NamedParameterJdbcTemplate` để truyền danh sách đúng cách.

Với tìm kiếm `LIKE`, ký tự đại diện nằm trong **giá trị**, không nằm trong câu SQL:

```java
jdbc.queryForList("select name from products where name like ?", String.class, "%n%");
```

Kết quả thật: `[Bàn phím, Màn hình]`.

---

## 1.7 Câu hỏi ôn tập

1. Có bốn truy vấn: đếm sản phẩm, tên mọi sản phẩm, một sản phẩm đầy đủ theo id, mọi sản phẩm đầy đủ. Chọn method cho từng truy vấn.
2. `queryForObject` ném gì khi câu SQL trả 2 cột mà bạn truyền `String.class`?
3. Vì sao test so sánh danh sách nên có `order by`?
4. Map trả về từ `queryForList` có phân biệt hoa thường tên cột không? Vì sao vẫn nên tránh dùng Map?
5. Đổi chỗ hai tham số cùng kiểu số thì chuyện gì xảy ra?
6. Vì sao không truyền được `List` cho `where id in (?)`?
