# 1. JdbcClient cơ bản

## Mục lục

1. [Một API thống nhất](#11-một-api-thống-nhất)
2. [Ba bước của một truy vấn](#12-ba-bước-của-một-truy-vấn)
3. [single, optional, list, set](#13-single-optional-list-set)
4. [Tham số vị trí và tham số đặt tên](#14-tham-số-vị-trí-và-tham-số-đặt-tên)
5. [Danh sách và Map tham số](#15-danh-sách-và-map-tham-số)
6. [stream](#16-stream)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Một API thống nhất

Trước Spring 6.1, bạn chọn giữa `JdbcTemplate` cho dấu `?` và `NamedParameterJdbcTemplate` cho `:ten`, mỗi lớp có hàng chục overload `query`. `JdbcClient` gộp cả hai vào một API dạng chuỗi gọi:

```java
String name = db.sql("select name from products where id = :id")
        .param("id", 2)
        .query(String.class)
        .single();
```

Kết quả thật: `Chuột`.

Spring Boot tạo sẵn bean `JdbcClient`, phần 00 ghi chú 2. Bên trong nó dùng chính `JdbcTemplate` và `NamedParameterJdbcTemplate`, nên mọi điều đã học về chuyển ngoại lệ, log SQL, giao dịch vẫn đúng. Log `JdbcTemplate` mức `DEBUG` vẫn in câu SQL như trước.

---

## 1.2 Ba bước của một truy vấn

| Bước | Method | Ví dụ |
|---|---|---|
| Câu SQL | `sql(...)` | `db.sql("select ... where id = :id")` |
| Tham số | `param`, `params`, `paramSource` | `.param("id", 2)` |
| Kết quả | `query(...)` rồi một method kết thúc, hoặc `update()` | `.query(String.class).single()` |

`query` nhận một kiểu, một `RowMapper`, hoặc không nhận gì để trả dạng Map. Sau `query` là method quyết định hình dạng kết quả.

---

## 1.3 single, optional, list, set

Kết quả thật:

| Method | Câu SQL | Kết quả |
|---|---|---|
| `single()` | `count(*)` | `3` |
| `single()` | id 99 | `EmptyResultDataAccessException: Incorrect result size: expected 1, actual 0` |
| `optional()` | id 99 | `Optional.empty` |
| `optional()` | 2 dòng khớp | `IncorrectResultSizeDataAccessException: Incorrect result size: expected 1, actual 2` |
| `list()` | tên mọi sản phẩm | `[Bàn phím, Chuột, Màn hình]` |
| `set()` | `status` của đơn hàng | `[NEW, PAID]` |

`optional()` giải quyết gọn vấn đề ở phần 01 ghi chú 4: không có dòng thì trả rỗng, có nhiều dòng thì báo lỗi chứ không lặng lẽ lấy dòng đầu.

```java
public Optional<ProductRow> findById(long id) {
    return db.sql("select * from products where id = :id")
            .param("id", id)
            .query(ProductRow.class)
            .optional();
}
```

---

## 1.4 Tham số vị trí và tham số đặt tên

Cả hai kiểu đều dùng được:

```java
db.sql("select name from products where id = ?").param(1).query(String.class).single();
db.sql("select name from products where id = :id").param("id", 2).query(String.class).single();
```

Kết quả thật: `Bàn phím` và `Chuột`.

`param(value)` gán cho dấu `?` tiếp theo theo thứ tự gọi. `param(name, value)` gán theo tên.

Trộn hai kiểu trong một câu thì bị từ chối, kết quả thật:

```text
IllegalStateException: Configure either named or indexed parameters, not both
```

Nên chọn tham số đặt tên cho mọi câu có từ hai tham số trở lên.

---

## 1.5 Danh sách và Map tham số

Danh sách cho `IN` hoạt động như `NamedParameterJdbcTemplate`:

```java
db.sql("select name from products where id in (:ids) order by id")
        .param("ids", List.of(1, 3))
        .query(String.class)
        .list();
```

Kết quả thật: `[Bàn phím, Màn hình]`.

Truyền nhiều tham số một lúc bằng Map, tiện khi xây truy vấn động ở ghi chú 3:

```java
db.sql("select name from products where price between :a and :b order by id")
        .params(Map.of("a", 100000, "b", 500000))
        .query(String.class)
        .list();
```

Kết quả thật: `[Bàn phím, Chuột]`.

---

## 1.6 stream

```java
try (Stream<String> s = db.sql("select name from products").query(String.class).stream()) {
    return s.count();
}
```

Kết quả thật: `3`.

Quy tắc ở phần 01 ghi chú 4 vẫn giữ nguyên: stream giữ kết nối cho tới khi được đóng, nên luôn dùng try-with-resources.

---

## 1.7 Câu hỏi ôn tập

1. `JdbcClient` thay thế được những lớp nào? Bên trong nó dùng gì?
2. Ba bước của một truy vấn `JdbcClient` là gì?
3. `single()` và `optional()` khác nhau thế nào khi không có dòng nào? Khi có hai dòng?
4. Điều gì xảy ra khi gọi `.param(1).param("p", 0)` trên cùng một câu?
5. Viết `findByIds(List<Long>)` bằng `JdbcClient`.
6. Vì sao `.stream()` vẫn cần try-with-resources?
