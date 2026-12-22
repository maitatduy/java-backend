# 2. Ánh xạ và ghi dữ liệu

## Mục lục

1. [query với một lớp](#21-query-với-một-lớp)
2. [Record và lớp có setter cư xử khác nhau](#22-record-và-lớp-có-setter-cư-xử-khác-nhau)
3. [RowMapper khi cần kiểm soát](#23-rowmapper-khi-cần-kiểm-soát)
4. [Dạng Map và singleValue](#24-dạng-map-và-singlevalue)
5. [update và KeyHolder](#25-update-và-keyholder)
6. [paramSource từ record](#26-paramsource-từ-record)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 query với một lớp

Truyền một kiểu đơn như `String.class` thì mỗi dòng phải có một cột. Truyền một record hoặc một lớp thì `JdbcClient` tự ánh xạ theo tên cột:

```java
public record ProductRow(Long id, String name, BigDecimal price, int stock) {}
public record CustomerRow(Long id, String email, String fullName, LocalDateTime createdAt) {}

db.sql("select * from products where id = :id").param("id", 1).query(ProductRow.class).single();
db.sql("select * from customers where id = 1").query(CustomerRow.class).single();
```

Kết quả thật:

```text
ProductRow[id=1, name=Bàn phím, price=450000.00, stock=10]
CustomerRow[id=1, email=an@example.com, fullName=Nguyễn Văn An, createdAt=2026-12-22T23:39:10.435026]
```

Cột `full_name` khớp thành phần `fullName`, cột `created_at` kiểu `TIMESTAMP` thành `LocalDateTime`. Không phải viết `RowMapper`.

---

## 2.2 Record và lớp có setter cư xử khác nhau

Thiếu cột trong câu SQL. Kết quả thật:

| Kiểu kết quả | Chỉ chọn | Kết quả |
|---|---|---|
| Record 4 thành phần | `id, name` | `BadSqlGrammarException ... Column "price" not found` |
| Lớp `Customer` có setter | `id, email` | `Customer{id=1, email=an@example.com, fullName=null, createdAt=null}` |

Với record, mọi thành phần là tham số constructor nên mọi cột phải có mặt. Với lớp có setter, cột nào có thì gán, cột nào thiếu thì bỏ qua, đúng **bẫy im lặng** của `BeanPropertyRowMapper` ở phần 01 ghi chú 2.

Thêm một lý do để dùng record cho kết quả truy vấn.

---

## 2.3 RowMapper khi cần kiểm soát

`query` cũng nhận một `RowMapper`, như `JdbcTemplate`:

```java
db.sql("select id, name from products order by id")
        .query((rs, n) -> rs.getLong(1) + "=" + rs.getString(2))
        .list();
```

Kết quả thật: `[1=Bàn phím, 2=Chuột, 3=Màn hình]`.

Viết mapper tay khi cần xử lý `NULL` với kiểu nguyên thủy, tính toán giá trị, hoặc gom nhiều dòng. Với gom nhiều dòng như đơn hàng kèm chi tiết, `JdbcClient` không có chỗ cho `ResultSetExtractor` trong chuỗi gọi `query`. Dùng `.query()` không tham số rồi tự gom, hoặc quay về `JdbcTemplate.query(sql, extractor)`.

---

## 2.4 Dạng Map và singleValue

Gọi `query()` không tham số. Kết quả thật:

| Method | Kết quả |
|---|---|
| `.query().listOfRows()` | `[{ID=1, NAME=Bàn phím}]` |
| `.query().singleRow()` | `{ID=1, PRICE=450000.00}` |
| `.query().singleValue()` với `max(price)` | `3200000.00` |
| `.query().singleValue()` với `max(price)` trên tập rỗng | `TypeMismatchDataAccessException: Result value is null but no null value expected` |

Dòng cuối đáng nhớ: `singleValue()` **không trả `null`**. Bẫy unboxing ở phần 01 ghi chú 4 vì vậy biến thành một ngoại lệ rõ ràng thay vì `NullPointerException`. Vẫn nên dùng `coalesce` trong SQL khi tập rỗng là chuyện bình thường.

---

## 2.5 update và KeyHolder

```java
int n = db.sql("update products set stock = stock + :q where id = :id")
        .param("q", 5)
        .param("id", 1)
        .update();
```

Kết quả thật: `1`.

Lấy khóa vừa sinh:

```java
KeyHolder kh = new GeneratedKeyHolder();
db.sql("insert into customers (email, full_name) values (:e, :n)")
        .param("e", "z@example.com")
        .param("n", "Z")
        .update(kh, "id");
long id = kh.getKeyAs(Long.class);
```

Kết quả thật: `3`.

Bỏ tham số `"id"` thì gặp lại lỗi nhiều khóa của phần 02, kết quả thật:

```text
InvalidDataAccessApiUsageException: The getKey method should only be used when a single key is returned.
The current key entry contains multiple keys: [{ID=4, CREATED_AT=...}]
```

---

## 2.6 paramSource từ record

```java
public record NewProduct(String name, BigDecimal price, int stock) {}

db.sql("insert into products (name, price, stock) values (:name, :price, :stock)")
        .paramSource(new NewProduct("Loa", new BigDecimal("990000"), 4))
        .update();
```

Kết quả thật: `1`.

`paramSource` đọc giá trị từ thành phần của record hoặc getter của lớp, và cũng nhận một `SqlParameterSource` có sẵn. Map thì dùng `params` như ghi chú 1. Tên tham số phải khớp tên thuộc tính, như `SimplePropertySqlParameterSource` ở phần 02.

---

## 2.7 Câu hỏi ôn tập

1. `query(ProductRow.class)` ánh xạ cột `full_name` vào đâu? Cần viết `RowMapper` không?
2. Thiếu một cột trong câu SQL: record cư xử thế nào, lớp có setter thế nào? Vì sao?
3. Khi nào vẫn cần viết `RowMapper` tay với `JdbcClient`?
4. `singleValue()` cư xử thế nào khi giá trị là `NULL`? So với `queryForObject` của `JdbcTemplate`.
5. Viết đoạn code thêm khách hàng và trả id bằng `JdbcClient`.
6. `paramSource` và `params` khác nhau ở loại đối tượng nhận vào thế nào?
