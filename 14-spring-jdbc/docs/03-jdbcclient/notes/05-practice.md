# 5. Thực hành

## Mục lục

1. [Cấu trúc code gợi ý](#51-cấu-trúc-code-gợi-ý)
2. [Nội dung từng file](#52-nội-dung-từng-file)
3. [Lỗi thường gặp khi chạy](#53-lỗi-thường-gặp-khi-chạy)
4. [Cách chạy](#54-cách-chạy)
5. [Bài tập](#55-bài-tập)
6. [Tự kiểm tra](#56-tự-kiểm-tra)

---

## 5.1 Cấu trúc code gợi ý

Đặt code của phần này trong package `com.backend.springjdbc.client`.

```text
src/main/java/com/backend/springjdbc/
└── client/
    ├── theory/
    │   ├── model/
    │   │   ├── ProductRow.java
    │   │   ├── NewProduct.java
    │   │   └── ProductFilter.java
    │   ├── ProductRepository.java
    │   └── ProductSearch.java
    └── exercises/
        ├── Ex01...java
        └── Ex10BrokenSearch.java
src/test/java/com/backend/springjdbc/client/
├── ProductRepositoryTest.java
└── ProductSearchTest.java
```

Quy tắc đặt tên và tổ chức:

- Bộ lọc là một record riêng, mọi trường cho phép `null` nghĩa là "không lọc theo trường này".
- Danh sách cột sắp xếp cho phép là hằng số `Map` trong lớp tìm kiếm, khóa là thứ client gửi, giá trị là mảnh SQL.
- Câu SQL nhiều dòng dùng text block, liệt kê cột thay vì `select *`.

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `ProductRepository.java` | Ghi chú 1, 2, 4 | `findById` trả `Optional`, `findAll`, `findByIds`, `create` trả id, `decreaseStock` |
| `ProductSearch.java` | Ghi chú 3 | `search(ProductFilter, String sort)` xây SQL từng phần, thoát `LIKE`, danh sách cho phép |
| `ProductRepositoryTest.java` | Ghi chú 1, 2 | Có, không có, nhiều dòng, khóa vừa sinh |
| `ProductSearchTest.java` | Ghi chú 3 | Từng bộ lọc riêng, tổ hợp, `%` và `_` trong tên, khóa sắp xếp lạ, khóa sắp xếp `null` |

Gợi ý khi viết:

- Cho `ProductSearch` in câu SQL được sinh ra ở mức `DEBUG`. Đọc câu đó là cách nhanh nhất để thấy lỗi ghép.
- Test chống injection bằng cách gửi một khóa sắp xếp độc hại rồi đếm số dòng của một bảng khác.

---

## 5.3 Lỗi thường gặp khi chạy

| Thông báo hoặc hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `Configure either named or indexed parameters, not both` | Trộn `param(value)` và `param(name, value)` | Chọn một kiểu |
| `Incorrect result size: expected 1, actual 2` từ `optional()` | Truy vấn tìm theo cột không duy nhất | Sửa điều kiện, hoặc dùng `list()` |
| `Column "price" not found` | `query(Record.class)` khi câu SQL thiếu cột | Chọn đủ cột |
| Thuộc tính `null` dù có dữ liệu | `query(Lop.class)` với lớp có setter, cột bị thiếu hoặc sai tên | Dùng record |
| `Result value is null but no null value expected` | `singleValue()` với `max`, `sum` trên tập rỗng | `coalesce` |
| `Data conversion error converting "price"` | Truyền tên cột sắp xếp bằng tham số | Danh sách cho phép |
| `NullPointerException` trong `Map.of(...).getOrDefault` | Khóa sắp xếp là `null` | Kiểm tra `null` trước |
| Tìm `%` ra mọi sản phẩm | Không thoát ký tự đại diện của `LIKE` | Ghi chú 3 mục 3.3 |
| Tìm chữ có dấu không ra | Dữ liệu lưu sai bảng mã | Phần 00 ghi chú 3 mục 3.6 |

---

## 5.4 Cách chạy

Chạy test của phần này:

```powershell
mvn test -Dtest="Product*Test"
```

Xem câu SQL sinh ra khi tìm kiếm:

```powershell
mvn test -Dtest=ProductSearchTest "-Dlogging.level.org.springframework.jdbc.core.JdbcTemplate=DEBUG"
```

Thí nghiệm injection chỉ chạy trên CSDL thử trong bộ nhớ, không bao giờ trên CSDL có dữ liệu thật.

---

## 5.5 Bài tập

1. **Viết lại:** chuyển `ProductQueryRepository` của phần 01 sang `JdbcClient`. Đếm số dòng trước và sau.
2. **Ba method kết thúc:** viết test cho `single`, `optional`, `list` với 0, 1, 2 dòng. Lập bảng kết quả.
3. **Record và lớp:** đọc khách hàng vào record và vào lớp có setter bằng `query(Kieu.class)`, cố ý bỏ một cột. Giải thích khác biệt.
4. **singleValue:** viết `averagePrice()` trả `BigDecimal.ZERO` khi bảng rỗng. Thử cả hai cách sửa trong SQL và trong Java.
5. **Khóa vừa sinh:** viết `create(NewProduct)` bằng `paramSource` và `KeyHolder`. Bỏ tên cột khóa và ghi lại lỗi.
6. **Bộ lọc:** viết `ProductSearch.search` với bốn ô lọc. Test từng ô riêng và một tổ hợp ba ô.
7. **LIKE:** thêm sản phẩm `Pin 100%` và `Cáp_USB`. Viết test chứng minh tìm `%` chỉ ra `Pin 100%`, tìm `_` chỉ ra `Cáp_USB`.
8. **Sắp xếp an toàn:** cho phép `name`, `price`, `-price`, `-id`. Test với khóa hợp lệ, khóa lạ, `null`, và một chuỗi có `;`.
9. **Chọn API:** viết `importProducts(List<NewProduct>)` bằng batch. Giải thích vì sao phải dùng `NamedParameterJdbcTemplate` hay `JdbcTemplate` ở đây.
10. **Tìm lỗi:** lớp tìm kiếm dưới đây có đúng năm lỗi. Tìm và sửa cả năm.

```java
@Repository
public class Ex10BrokenSearch {
    private final JdbcClient db;

    public Ex10BrokenSearch(JdbcClient db) {
        this.db = db;
    }

    public List<ProductRow> search(String name, BigDecimal maxPrice, String sort) {
        String sql = "select * from products where 1 = 1";
        Map<String, Object> p = new HashMap<>();
        if (name != null) {
            sql += " and name like :name";
            p.put("name", "%" + name + "%");
        }
        if (maxPrice != null) {
            sql += " and price <= " + maxPrice;
        }
        sql += " order by " + sort;
        return db.sql(sql).params(p).query(ProductRow.class).list();
    }

    public BigDecimal maxPrice() {
        return (BigDecimal) db.sql("select max(price) from products where stock > 0").query().singleValue();
    }

    public Optional<ProductRow> byName(String name) {
        return db.sql("select * from products where name = ?").param("n", name).query(ProductRow.class).optional();
    }
}
```

Gợi ý: ký tự đại diện trong tên, cách đưa giá trị giá vào câu SQL, cách đưa khóa sắp xếp vào câu SQL, kết quả khi không còn sản phẩm nào có hàng, kiểu tham số của `byName`.

---

## 5.6 Tự kiểm tra

Sau khi hoàn thành, bạn nên tự trả lời được mà không cần xem tài liệu:

- Ba bước của một truy vấn `JdbcClient` và các method kết thúc.
- Khác biệt giữa ánh xạ sang record và sang lớp có setter.
- Cách `singleValue` và `optional` cư xử với `NULL` và với nhiều dòng.
- Cách xây truy vấn động: mảnh SQL cố định, giá trị qua tham số, thoát `LIKE`.
- Vì sao tên cột không đi qua tham số được, và cách dùng danh sách cho phép.
- Khi nào dùng `JdbcClient`, khi nào vẫn cần `JdbcTemplate`.
