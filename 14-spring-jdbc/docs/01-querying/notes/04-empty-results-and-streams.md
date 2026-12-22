# 4. Không có dòng, null và stream

## Mục lục

1. [Không tìm thấy là chuyện bình thường](#41-không-tìm-thấy-là-chuyện-bình-thường)
2. [Ba cách trả Optional](#42-ba-cách-trả-optional)
3. [null và unboxing](#43-null-và-unboxing)
4. [queryForStream](#44-queryforstream)
5. [Stream không đóng làm rò kết nối](#45-stream-không-đóng-làm-rò-kết-nối)
6. [Đọc rất nhiều dòng](#46-đọc-rất-nhiều-dòng)
7. [Câu hỏi ôn tập](#47-câu-hỏi-ôn-tập)

---

## 4.1 Không tìm thấy là chuyện bình thường

Tìm khách hàng theo email người dùng gõ vào, không có là chuyện thường ngày. Nhưng `queryForObject` coi đó là ngoại lệ:

```text
EmptyResultDataAccessException: Incorrect result size: expected 1, actual 0
```

Bắt ngoại lệ để điều khiển luồng chạy làm code khó đọc:

```java
// Tránh
try {
    return jdbc.queryForObject(sql, mapper, email);
} catch (EmptyResultDataAccessException e) {
    return null;
}
```

Repository nên trả `Optional` để người gọi buộc phải xử lý trường hợp không có.

---

## 4.2 Ba cách trả Optional

**Cách 1**, đọc thành danh sách rồi lấy phần tử đầu:

```java
public Optional<Customer> findByEmail(String email) {
    return jdbc.query("select * from customers where email = ?", CUSTOMER, email)
               .stream().findFirst();
}
```

**Cách 2**, `DataAccessUtils` của Spring, kiểm tra thêm việc có nhiều hơn một dòng:

```java
List<String> names = jdbc.queryForList("select name from products where id = 99", String.class);
DataAccessUtils.singleResult(names);    // null
DataAccessUtils.optionalResult(names);  // Optional.empty
```

Kết quả thật như chú thích. Với danh sách 2 phần tử, kết quả thật của cả hai là `IncorrectResultSizeDataAccessException: Incorrect result size: expected 1, actual 2`, nên vẫn giữ được ý nghĩa "tối đa một".

**Cách 3**, `JdbcClient` có sẵn `.optional()`, phần 03.

| Cách | Có nhiều dòng thì |
|---|---|
| `stream().findFirst()` | Lặng lẽ lấy dòng đầu |
| `DataAccessUtils.optionalResult` | Ném ngoại lệ |
| `JdbcClient...optional()` | Ném ngoại lệ, theo tài liệu Spring |

Khi tìm theo cột có `UNIQUE` thì cách 1 đủ dùng. Khi tìm theo cột không có ràng buộc thì nên dùng cách báo lỗi, để dữ liệu trùng bị phát hiện thay vì bị che.

---

## 4.3 null và unboxing

`max`, `min`, `sum`, `avg` trên tập rỗng trả về **một dòng chứa `NULL`**, nên `queryForObject` không ném ngoại lệ mà trả `null`. Gán `null` vào biến `int` là lỗi:

```java
int s = jdbc.queryForObject("select max(stock) from products where id > ?", Integer.class, 99);
```

Kết quả thật:

```text
NullPointerException: Cannot invoke "java.lang.Integer.intValue()" because the return value of
"org.springframework.jdbc.core.JdbcTemplate.queryForObject(String, java.lang.Class, Object[])" is null
```

Trong khi `count(*)` trên tập rỗng trả `0`, kết quả thật. Hai cách sửa:

```java
// Sửa trong SQL
jdbc.queryForObject("select coalesce(max(stock), 0) from products where id > ?", Integer.class, 99);

// Sửa trong Java
Integer s = jdbc.queryForObject("select max(stock) from products where id > ?", Integer.class, 99);
return s == null ? 0 : s;
```

Trình biên dịch không cảnh báo gì vì `Integer` tự unboxing sang `int`. Mọi chỗ gán kết quả `queryForObject` cho kiểu nguyên thủy đều đáng nghi.

---

## 4.4 queryForStream

`queryForStream` trả `Stream` đọc dần từ `ResultSet`, thay vì nạp hết vào một `List`:

```java
try (Stream<String> s = jdbc.queryForStream("select name from products",
        (rs, n) -> rs.getString(1))) {
    return s.filter(x -> x.startsWith("M")).toList();
}
```

Kết quả thật: `[Màn hình]`.

Điểm khác biệt quan trọng: khi method trả về, `ResultSet`, `Statement` và **kết nối** vẫn đang mở, vì stream còn cần đọc tiếp. Chúng chỉ được đóng khi stream được đóng. Javadoc của `queryForStream` ghi rõ phải đóng stream sau khi dùng, thường bằng try-with-resources.

---

## 4.5 Stream không đóng làm rò kết nối

Thí nghiệm: pool 1 kết nối, chờ tối đa 300 ms. Mở stream, lấy phần tử đầu, không đóng, rồi chạy một truy vấn khác. Kết quả thật:

```text
leak first      : Bàn phím
leak next query : CannotGetJdbcConnectionException: Failed to obtain JDBC Connection
   cause SQLTransientConnectionException: HikariPool-2 - Connection is not available,
         request timed out after 313ms (total=1, active=1, idle=0, waiting=0)
after close     : 3
```

`findFirst()` là thao tác kết thúc của stream nhưng **không đóng** stream. Kết nối bị giữ cho tới khi gọi `close()`. Sau khi đóng, truy vấn tiếp theo chạy bình thường.

Với pool 10 kết nối, mười lần rò như vậy là ứng dụng treo. Quy tắc: mọi `queryForStream` đều nằm trong try-with-resources, và không trả `Stream` ra khỏi repository trừ khi người gọi hiểu họ phải đóng nó.

---

## 4.6 Đọc rất nhiều dòng

| Cách | Bộ nhớ | Khi nào dùng |
|---|---|---|
| `query` trả `List` | Toàn bộ kết quả | Kết quả nhỏ hoặc vừa, hầu hết trường hợp |
| `queryForStream` | Từng phần, tùy driver | Xử lý tuần tự kết quả lớn |
| `RowCallbackHandler` | Từng phần, tùy driver | Như trên, không cần `Stream` |
| Phân trang `LIMIT`, `OFFSET` hoặc theo khóa | Một trang | API trả cho người dùng, phần 05 |

"Tùy driver" vì driver có thể vẫn tải toàn bộ kết quả về trước. Theo tài liệu PostgreSQL JDBC, driver chỉ đọc dần khi kết nối không ở chế độ auto-commit và có đặt `fetchSize`. `JdbcTemplate` có `setFetchSize` cho việc này. Module JDBC phần 04 đã nói về `fetchSize`.

---

## 4.7 Câu hỏi ôn tập

1. Vì sao repository nên trả `Optional` thay vì bắt `EmptyResultDataAccessException` rồi trả `null`?
2. `stream().findFirst()` và `DataAccessUtils.optionalResult` khác nhau thế nào khi có hai dòng?
3. Vì sao `select max(stock) ... ` trên tập rỗng không ném `EmptyResultDataAccessException`? Điều gì xảy ra khi gán kết quả cho `int`?
4. Sau khi `queryForStream` trả về, tài nguyên nào vẫn đang mở?
5. Mô tả thí nghiệm chứng minh stream không đóng làm rò kết nối.
6. Với 5 triệu dòng cần xuất ra file CSV, chọn cách đọc nào và cần lưu ý gì về driver?
