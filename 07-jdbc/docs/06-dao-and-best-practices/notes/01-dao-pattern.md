# 1. Mẫu DAO

## Mục lục

1. [Vấn đề: SQL rải khắp nơi](#11-vấn-đề-sql-rải-khắp-nơi)
2. [DAO là gì](#12-dao-là-gì)
3. [Interface và cài đặt](#13-interface-và-cài-đặt)
4. [Nhận DataSource từ bên ngoài](#14-nhận-datasource-từ-bên-ngoài)
5. [Dùng thử](#15-dùng-thử)
6. [Câu hỏi ôn tập](#16-câu-hỏi-ôn-tập)

---

## 1.1 Vấn đề: SQL rải khắp nơi

Khi code JDBC nằm thẳng trong logic nghiệp vụ, cùng một câu `SELECT` sản phẩm xuất hiện ở nhiều chỗ, mỗi chỗ đọc `ResultSet` hơi khác nhau. Đổi tên một cột là phải tìm và sửa khắp nơi. Logic nghiệp vụ không thể kiểm thử mà không có cơ sở dữ liệu.

---

## 1.2 DAO là gì

DAO, Data Access Object, gom mọi thao tác dữ liệu của một loại đối tượng vào một chỗ:

```text
logic nghiệp vụ ──► ProductDao, interface ──► JdbcProductDao ──► JDBC ──► cơ sở dữ liệu
                    insert, findById, ...      SQL ở đây
```

| Tầng | Biết gì | Không biết gì |
|---|---|---|
| Logic nghiệp vụ | `Product`, `ProductDao` | SQL, `ResultSet`, `SQLException` |
| `JdbcProductDao` | SQL, JDBC, cách ánh xạ | Quy tắc nghiệp vụ |

---

## 1.3 Interface và cài đặt

```java
record Product(Long id, String sku, String name, BigDecimal price, Status status, LocalDate launchDate) {}

interface ProductDao {
    Product insert(Product p);
    Optional<Product> findById(long id);
    List<Product> findByMaxPrice(BigDecimal max);
    boolean updatePrice(long id, BigDecimal price);
}
```

| Lựa chọn | Lý do |
|---|---|
| Trả `Optional<Product>` cho tìm theo id | Không có dòng nào là chuyện bình thường, buộc nơi gọi xử lý |
| `insert` trả về `Product` có id | Id do cơ sở dữ liệu sinh, lấy bằng `RETURN_GENERATED_KEYS` |
| `updatePrice` trả `boolean` | Phân biệt cập nhật được và không tìm thấy, dựa vào số dòng |
| Method không khai báo `throws SQLException` | Ghi chú 3 chuyển thành exception không kiểm tra |

---

## 1.4 Nhận DataSource từ bên ngoài

```java
class JdbcProductDao implements ProductDao {
    private final DataSource ds;
    JdbcProductDao(DataSource ds) { this.ds = ds; }
    ...
}
```

DAO không tự tạo pool hay đọc cấu hình. Nơi khởi động ứng dụng tạo `DataSource` rồi truyền vào. Khi kiểm thử truyền `JdbcDataSource` của H2, khi chạy thật truyền `HikariDataSource`. Đây chính là cách Spring tiêm `DataSource` vào repository.

Mỗi method mượn kết nối, làm việc, trả kết nối ngay trong try-with-resources. DAO không giữ `Connection` trong field.

---

## 1.5 Dùng thử

```java
ProductDao dao = new JdbcProductDao(ds);
Product kb = dao.insert(new Product(null, "KB-01", "Keyboard", new BigDecimal("450000.00"), Status.ACTIVE, LocalDate.of(2026, 3, 1)));
dao.insert(new Product(null, "MS-01", "Mouse", new BigDecimal("180000.00"), Status.ACTIVE, null));
```

Kết quả thật:

```text
inserted: Product[id=1, sku=KB-01, name=Keyboard, price=450000.00, status=ACTIVE, launchDate=2026-03-01]
findById(1): Optional[Product[id=1, sku=KB-01, name=Keyboard, price=450000.00, status=ACTIVE, launchDate=2026-03-01]]
findById(99): Optional.empty
findByMaxPrice(200000): [Product[id=2, sku=MS-01, name=Mouse, price=180000.00, status=ACTIVE, launchDate=null]]
updatePrice(1) -> true, updatePrice(99) -> false
```

Nơi gọi chỉ thấy `Product`, `Optional`, `List`, `boolean`. Không có dòng JDBC nào lọt ra ngoài DAO.

---

## 1.6 Câu hỏi ôn tập

1. Viết code JDBC thẳng trong logic nghiệp vụ gây ra vấn đề gì?
2. DAO là gì? Tầng nghiệp vụ biết và không biết những gì?
3. Vì sao `findById` trả `Optional`?
4. Vì sao `updatePrice` trả `boolean`? Giá trị đó lấy từ đâu?
5. Vì sao DAO nhận `DataSource` qua constructor?
6. Vì sao DAO không giữ `Connection` trong field?
