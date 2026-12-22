# 2. JPQL và truy vấn native

## Mục lục

1. [@Query với JPQL](#21-query-với-jpql)
2. [JPQL khác SQL ở đâu](#22-jpql-khác-sql-ở-đâu)
3. [JPQL sai lúc khởi động](#23-jpql-sai-lúc-khởi-động)
4. [Truy vấn native](#24-truy-vấn-native)
5. [Tham số](#25-tham-số)
6. [Chọn cách viết](#26-chọn-cách-viết)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 @Query với JPQL

```java
@Query("select p from Product p where p.price > :min order by p.price")
List<Product> expensive(@Param("min") BigDecimal min);
```

Kết quả thật với `expensive(300000)`:

```text
[Bàn phím, Màn hình]
select p1_0.id,p1_0.category_id,p1_0.name,p1_0.price,p1_0.stock,p1_0.version
  from products p1_0 where p1_0.price>? order by p1_0.price
```

Tên method giờ do bạn đặt, có thể mang nghĩa nghiệp vụ. Truy vấn nằm ngay trên method, dễ đọc hơn một tên dài.

---

## 2.2 JPQL khác SQL ở đâu

JPQL, Jakarta Persistence Query Language, trông giống SQL nhưng làm việc trên **entity và thuộc tính**, không trên bảng và cột:

| | JPQL | SQL |
|---|---|---|
| Sau `from` | Tên entity: `Product` | Tên bảng: `products` |
| Điều kiện | Thuộc tính: `p.category.name` | Cột và `join` tự viết |
| `select p` | Trả entity đầy đủ | Không có |
| Hàm riêng của CSDL | Hạn chế, theo tài liệu Hibernate có cách gọi | Dùng tự do |
| Đổi CSDL | Không phải sửa | Có thể phải sửa |

Đi theo quan hệ trong JPQL:

```java
@Query("select p from Product p where p.category.name = :name")
```

Hibernate tự sinh `join`, như với tên method ở ghi chú 1.

---

## 2.3 JPQL sai lúc khởi động

Viết tên bảng thay vì tên entity, lỗi rất hay gặp khi quen SQL:

```java
@Query("select p from products p where p.price > 0")
```

Kết quả thật: ứng dụng **không khởi động**:

```text
UnknownEntityException: Could not resolve root entity 'products'
```

Spring Data kiểm tra mọi JPQL trong `@Query` lúc khởi động. Truy vấn native thì không được kiểm tra, lỗi chỉ hiện khi chạy.

---

## 2.4 Truy vấn native

```java
@Query(value = "select * from products where lower(name) like lower(concat('%', :q, '%'))",
       nativeQuery = true)
List<Product> nativeSearch(@Param("q") String q);
```

Kết quả thật với `nativeSearch("BÀN")`: `[Bàn phím]`, câu SQL gửi đi đúng như viết:

```sql
select * from products where lower(name) like lower(concat('%', ?, '%'))
```

Khác với `Containing` ở ghi chú 1, ở đây **không** có thoát ký tự `%` tự động. Người dùng gõ `%` sẽ khớp mọi dòng, như Module 14 phần 03.

Dùng native khi cần thứ JPQL không có: hàm riêng của PostgreSQL, `with` đệ quy, hàm cửa sổ phức tạp, gợi ý chỉ mục. Đổi lại: phụ thuộc CSDL, không được kiểm tra lúc khởi động, và `select *` trả entity chỉ đúng khi mọi cột khớp.

---

## 2.5 Tham số

| Cách | Ví dụ | Ghi chú |
|---|---|---|
| Theo tên | `:min` với `@Param("min")` | Nên dùng |
| Theo tên không có `@Param` | `:min` | Theo tài liệu Spring Data, cần biên dịch với cờ `-parameters`. Spring Boot parent bật sẵn cờ này |
| Theo vị trí | `?1`, `?2` | Dễ nhầm khi thêm tham số |
| Danh sách | `where p.id in :ids` với `List<Long>` | Tự mở rộng thành `in (?,?)` |

Không bao giờ nối chuỗi vào JPQL hay SQL native. Bài học injection của Module 14 phần 03 vẫn đúng nguyên vẹn.

---

## 2.6 Chọn cách viết

| Tình huống | Chọn |
|---|---|
| Một, hai điều kiện đơn giản | Tên method |
| Điều kiện phức tạp, cần tên có nghĩa | `@Query` JPQL |
| Chỉ cần vài cột | Projection, ghi chú 3 |
| Hàm riêng của CSDL, báo cáo | `@Query` native, hoặc `JdbcClient` như Module 14 |
| Bộ lọc tùy chọn | Theo tài liệu: `Specification`, Querydsl, hoặc `JdbcClient` |

---

## 2.7 Câu hỏi ôn tập

1. Viết một `@Query` JPQL lấy sản phẩm đắt hơn một mức giá, sắp theo giá.
2. Kể bốn khác biệt giữa JPQL và SQL.
3. `select p from products p` lỗi gì? Lỗi xuất hiện lúc nào?
4. Truy vấn native có thoát ký tự `%` như `Containing` không?
5. Khi nào dùng truy vấn native? Đánh đổi là gì?
6. Vì sao `:min` không có `@Param` vẫn chạy trong dự án Spring Boot?
