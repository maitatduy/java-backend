# 2. Ánh xạ dòng thành object

## Mục lục

1. [RowMapper](#21-rowmapper)
2. [Hàm truy vấn tổng quát](#22-hàm-truy-vấn-tổng-quát)
3. [Method của DAO trở nên ngắn](#23-method-của-dao-trở-nên-ngắn)
4. [Thêm dữ liệu và lấy id](#24-thêm-dữ-liệu-và-lấy-id)
5. [Câu hỏi ôn tập](#25-câu-hỏi-ôn-tập)

---

## 2.1 RowMapper

Việc đọc một dòng `ResultSet` thành `Product` lặp lại ở mọi method tìm kiếm. Gom vào một chỗ:

```java
@FunctionalInterface
interface RowMapper<T> { T map(ResultSet rs) throws SQLException; }

private static final RowMapper<Product> MAPPER = rs -> new Product(
        rs.getLong("id"),
        rs.getString("sku"),
        rs.getString("name"),
        rs.getBigDecimal("price"),
        Status.valueOf(rs.getString("status")),
        rs.getObject("launch_date", LocalDate.class));
```

| Cột | Cách đọc | Lý do |
|---|---|---|
| `price DECIMAL` | `getBigDecimal` | Giữ đúng tiền, ghi chú 4 |
| `status VARCHAR` | `Status.valueOf` | Lưu tên enum, không lưu số thứ tự |
| `launch_date DATE`, có thể `NULL` | `getObject(..., LocalDate.class)` | Trả `null` đúng như cột |

Đổi tên cột chỉ cần sửa ở `MAPPER` và câu SQL, không phải ở từng method.

---

## 2.2 Hàm truy vấn tổng quát

Phần mượn kết nối, đặt tham số, duyệt kết quả, đóng tài nguyên, xử lý lỗi cũng lặp lại. Gom vào một method riêng:

```java
private <T> List<T> query(String sql, RowMapper<T> mapper, Object... params) {
    try (Connection c = ds.getConnection(); PreparedStatement ps = c.prepareStatement(sql)) {
        for (int i = 0; i < params.length; i++) ps.setObject(i + 1, params[i]);
        List<T> out = new ArrayList<>();
        try (ResultSet rs = ps.executeQuery()) {
            while (rs.next()) out.add(mapper.map(rs));
        }
        return out;
    } catch (SQLException e) {
        throw translate("query", e);
    }
}
```

`setObject` để driver tự chọn kiểu SQL theo kiểu Java của tham số: `Long`, `BigDecimal`, `LocalDate` đều dùng được.

---

## 2.3 Method của DAO trở nên ngắn

```java
public Optional<Product> findById(long id) {
    return query("SELECT * FROM product WHERE id = ?", MAPPER, id).stream().findFirst();
}

public List<Product> findByMaxPrice(BigDecimal max) {
    return query("SELECT * FROM product WHERE price <= ? ORDER BY price", MAPPER, max);
}
```

Mỗi method chỉ còn câu SQL và tham số. Đây đúng là ý tưởng của `JdbcTemplate` trong Spring: framework lo phần lặp lại, bạn viết SQL và `RowMapper`.

---

## 2.4 Thêm dữ liệu và lấy id

```java
public Product insert(Product p) {
    String sql = "INSERT INTO product (sku, name, price, status, launch_date) VALUES (?, ?, ?, ?, ?)";
    try (Connection c = ds.getConnection();
         PreparedStatement ps = c.prepareStatement(sql, Statement.RETURN_GENERATED_KEYS)) {
        ps.setString(1, p.sku()); ps.setString(2, p.name()); ps.setBigDecimal(3, p.price());
        ps.setString(4, p.status().name()); ps.setObject(5, p.launchDate());
        ps.executeUpdate();
        try (ResultSet k = ps.getGeneratedKeys()) {
            k.next();
            return new Product(k.getLong(1), p.sku(), p.name(), p.price(), p.status(), p.launchDate());
        }
    } catch (SQLException e) {
        throw translate("insert " + p.sku(), e);
    }
}
```

`record` không đổi được, nên trả về một `Product` mới mang id. `setObject(5, null)` cho cột ngày không có giá trị hoạt động bình thường, kết quả ở ghi chú 1 cho thấy `launchDate=null` của Mouse.

---

## 2.5 Câu hỏi ôn tập

1. `RowMapper` giải quyết vấn đề gì?
2. Vì sao lưu enum bằng tên thay vì số thứ tự?
3. Hàm `query` tổng quát gom những phần lặp lại nào?
4. Vì sao dùng `setObject` trong hàm tổng quát?
5. `JdbcTemplate` của Spring liên quan gì tới cách làm này?
6. Vì sao `insert` trả về một object `Product` mới?
