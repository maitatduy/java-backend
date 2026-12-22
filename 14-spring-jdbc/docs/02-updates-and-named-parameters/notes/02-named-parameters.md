# 2. NamedParameterJdbcTemplate

## Mục lục

1. [Vì sao cần tên](#21-vì-sao-cần-tên)
2. [Map và MapSqlParameterSource](#22-map-và-mapsqlparametersource)
3. [Thiếu tham số](#23-thiếu-tham-số)
4. [Danh sách cho IN](#24-danh-sách-cho-in)
5. [Lấy tham số từ đối tượng](#25-lấy-tham-số-từ-đối-tượng)
6. [Spring biến tên thành dấu hỏi](#26-spring-biến-tên-thành-dấu-hỏi)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 Vì sao cần tên

Với 8 dấu `?`, đọc câu SQL không biết giá trị thứ 5 là gì, và đổi chỗ hai giá trị cùng kiểu không báo lỗi. Tham số đặt tên giải quyết cả hai:

```sql
update products set name = :name, price = :price, stock = :stock where id = :id
```

`NamedParameterJdbcTemplate` được Spring Boot tạo sẵn, chỉ cần tiêm vào. Nó bọc một `JdbcTemplate` bên trong, có cùng nhóm method `query`, `queryForObject`, `queryForList`, `update`, `batchUpdate`, chỉ khác ở cách truyền tham số.

---

## 2.2 Map và MapSqlParameterSource

```java
named.queryForList(
        "select name from products where price between :min and :max order by id",
        Map.of("min", 100000, "max", 500000),
        String.class);
```

Kết quả thật: `[Bàn phím, Chuột]`.

`MapSqlParameterSource` cho phép thêm dần và chỉ định kiểu SQL khi cần:

```java
var p = new MapSqlParameterSource()
        .addValue("email", email)
        .addValue("note", null, Types.VARCHAR);
```

`Map.of` không nhận giá trị `null`, nên khi một tham số có thể `null` thì dùng `MapSqlParameterSource` hoặc `HashMap`.

Cùng một tên dùng được nhiều lần trong câu SQL:

```java
named.queryForList("select name from products where :q is null or name like :q",
        Map.of("q", "%n%"), String.class);
```

Kết quả thật: `[Bàn phím, Màn hình]`.

---

## 2.3 Thiếu tham số

Gõ nhầm tên `mn` thay vì `min`:

```java
named.queryForList("select name from products where price > :min", Map.of("mn", 1), String.class);
```

Kết quả thật:

```text
InvalidDataAccessApiUsageException: No value supplied for the SQL parameter 'min':
No value registered for key 'min'
```

Lỗi xảy ra trước khi câu SQL được gửi đi, và thông báo nêu đúng tên thiếu. So với dấu `?`, nơi thiếu một giá trị chỉ báo lỗi chung chung từ driver, đây là một cải thiện lớn.

Tham số **thừa** trong Map thì bị bỏ qua, không báo gì. Kết quả thật với `Map.of("id", 1, "unused", 5)`: `[Bàn phím]`.

---

## 2.4 Danh sách cho IN

Phần 01 đã thấy `in (?)` không nhận được `List`. Với tham số đặt tên thì được:

```java
named.queryForList("select name from products where id in (:ids) order by id",
        Map.of("ids", List.of(1, 3)), String.class);
```

Kết quả thật: `[Bàn phím, Màn hình]`.

Spring mở rộng `:ids` thành đúng số dấu `?` cần thiết. Ba điều cần biết:

- **Danh sách rỗng**: kết quả thật là Spring sinh ra `where id in ()`. H2 chấp nhận cú pháp này và trả `[]`. Theo tài liệu PostgreSQL, `in ()` là lỗi cú pháp. Kiểm tra danh sách rỗng trong Java và trả kết quả rỗng ngay, không gọi CSDL.
- **Danh sách rất dài**: mỗi phần tử là một tham số. Theo tài liệu, Oracle giới hạn 1000 phần tử trong `IN`, còn số tham số tối đa của một câu lệnh tùy CSDL. Với hàng nghìn id, cân nhắc bảng tạm hoặc chia nhỏ.
- **Mỗi độ dài là một câu SQL khác**: 3 phần tử và 4 phần tử cho hai chuỗi SQL khác nhau, CSDL phải phân tích lại.

---

## 2.5 Lấy tham số từ đối tượng

Khi đã có sẵn một đối tượng chứa dữ liệu, không cần chép từng trường vào Map:

```java
public record NewProduct(String name, BigDecimal price, int stock) {}

named.update("insert into products (name, price, stock) values (:name, :price, :stock)",
        new SimplePropertySqlParameterSource(new NewProduct("Loa", new BigDecimal("990000"), 4)));
```

Kết quả thật: `1`.

| Lớp | Đọc giá trị từ | Kết quả thật |
|---|---|---|
| `BeanPropertySqlParameterSource` | Getter `getName()` | 1 với lớp có getter, 1 với record |
| `SimplePropertySqlParameterSource` | Getter, accessor của record, hoặc trường | 1 với record |

Cả hai đều dùng được với record trên Spring 6.2. `SimplePropertySqlParameterSource` có từ Spring 6.1 và là lựa chọn được tài liệu Spring gợi ý cho record.

Tên tham số phải khớp tên thuộc tính. Kết quả thật khi câu SQL dùng `:qty` mà record chỉ có `stock`:

```text
InvalidDataAccessApiUsageException: No value supplied for the SQL parameter 'qty':
Cannot retrieve value for parameter 'qty' - neither a getter method nor a raw field found
```

---

## 2.6 Spring biến tên thành dấu hỏi

JDBC không hiểu `:name`. Spring phân tích câu SQL, thay tên bằng `?` và sắp giá trị theo đúng thứ tự. Gọi trực tiếp bộ phân tích:

```java
NamedParameterUtils.substituteNamedParameters(
        NamedParameterUtils.parseSqlStatement(
                "select * from products where id in (:ids) and price > :min"),
        new MapSqlParameterSource(Map.of("ids", List.of(1, 2, 3), "min", 1)));
```

Kết quả thật:

```text
select * from products where id in (?, ?, ?) and price > ?
```

Bộ phân tích bỏ qua dấu `:` trong chuỗi ký tự và trong `::` của phép ép kiểu kiểu PostgreSQL. Kết quả thật với `select cast(price as int)::varchar from products where id = :id`: `[450000]`, chỉ `:id` được coi là tham số.

Vì vẫn là `PreparedStatement` với `?`, tham số đặt tên an toàn trước SQL injection y như dấu `?`.

---

## 2.7 Câu hỏi ôn tập

1. Nêu hai lợi ích của tham số đặt tên so với dấu `?`.
2. Vì sao không dùng `Map.of` khi một tham số có thể `null`?
3. Thông báo lỗi khi thiếu tham số đặt tên trông thế nào? Tham số thừa thì sao?
4. Spring xử lý `:ids` với một `List` 3 phần tử ra sao? Viết lại câu SQL sau khi thay.
5. Vì sao nên tự xử lý danh sách rỗng trước khi gọi `in (:ids)`?
6. `BeanPropertySqlParameterSource` và `SimplePropertySqlParameterSource` khác nhau ở đâu?
