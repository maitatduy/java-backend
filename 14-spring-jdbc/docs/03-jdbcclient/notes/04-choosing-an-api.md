# 4. Chọn API nào

## Mục lục

1. [Một truy vấn, ba cách viết](#41-một-truy-vấn-ba-cách-viết)
2. [Bảng so sánh](#42-bảng-so-sánh)
3. [Gợi ý chọn](#43-gợi-ý-chọn)
4. [Tổ chức một repository](#44-tổ-chức-một-repository)
5. [Câu SQL dài đặt ở đâu](#45-câu-sql-dài-đặt-ở-đâu)
6. [Câu hỏi ôn tập](#46-câu-hỏi-ôn-tập)

---

## 4.1 Một truy vấn, ba cách viết

Tìm một sản phẩm theo id, trả `Optional<ProductRow>`:

```java
// JdbcTemplate
return jdbc.query("select * from products where id = ?",
                new DataClassRowMapper<>(ProductRow.class), id)
        .stream().findFirst();

// NamedParameterJdbcTemplate
return DataAccessUtils.optionalResult(
        named.query("select * from products where id = :id",
                Map.of("id", id), new DataClassRowMapper<>(ProductRow.class)));

// JdbcClient
return db.sql("select * from products where id = :id")
        .param("id", id)
        .query(ProductRow.class)
        .optional();
```

Cả ba trả cùng kết quả: `ProductRow[id=1, name=Bàn phím, price=450000.00, stock=10]` với id 1, rỗng với id 99. Bản thứ ba ngắn nhất và đọc gần như một câu tiếng Anh.

---

## 4.2 Bảng so sánh

| | `JdbcTemplate` | `NamedParameterJdbcTemplate` | `JdbcClient` |
|---|---|---|---|
| Có từ | Spring 1 | Spring 2 | Spring 6.1 |
| Tham số | `?` | `:ten` | Cả hai, không trộn |
| Ánh xạ record không cần mapper | Không | Không | Có |
| `Optional` sẵn | Không | Không | `optional()` |
| `ResultSetExtractor`, `RowCallbackHandler` | Có | Có | Không trực tiếp |
| `batchUpdate` | Có | Có | Không |
| Gọi tùy biến mức `Connection` | `execute(ConnectionCallback)` | Qua `getJdbcOperations()` | Không |
| Hướng dẫn và ví dụ trên mạng | Rất nhiều | Nhiều | Ít hơn, mới |

`JdbcClient` không thay thế hoàn toàn hai lớp kia. Batch, extractor và các thao tác mức thấp vẫn cần `JdbcTemplate`. Theo tài liệu Spring, `JdbcClient` được thiết kế cho các thao tác thường gặp, còn `JdbcTemplate` vẫn là nền tảng bên dưới.

---

## 4.3 Gợi ý chọn

| Tình huống | Chọn |
|---|---|
| Dự án mới trên Spring Boot 3.2 trở lên | `JdbcClient` cho hầu hết truy vấn |
| Nhập dữ liệu lớn | `JdbcTemplate.batchUpdate` hoặc bản có tên |
| Gom kết quả `JOIN` thành cây | `JdbcTemplate.query(sql, extractor)` |
| Dự án cũ đã dùng `JdbcTemplate` khắp nơi | Giữ nguyên, không cần viết lại |
| Câu SQL có từ 2 tham số | Tham số đặt tên, qua `JdbcClient` hoặc `NamedParameterJdbcTemplate` |

Một repository tiêm cả `JdbcClient` và `JdbcTemplate` là chuyện bình thường. Cả hai dùng chung `DataSource` và cùng tham gia một giao dịch.

---

## 4.4 Tổ chức một repository

```java
@Repository
public class ProductRepository {
    private final JdbcClient db;

    public ProductRepository(JdbcClient db) {
        this.db = db;
    }

    public Optional<ProductRow> findById(long id) {
        return db.sql("select id, name, price, stock from products where id = :id")
                .param("id", id)
                .query(ProductRow.class)
                .optional();
    }

    public List<ProductRow> findAll() {
        return db.sql("select id, name, price, stock from products order by id")
                .query(ProductRow.class)
                .list();
    }

    public boolean decreaseStock(long id, int qty) {
        return db.sql("""
                update products
                   set stock = stock - :qty
                 where id = :id and stock >= :qty
                """)
                .param("id", id)
                .param("qty", qty)
                .update() == 1;
    }
}
```

Kết quả thật với sản phẩm 3 còn 3 cái: trừ 2 trả `true`, sau đó trừ 9 trả `false`. Tham số `:qty` dùng hai lần trong câu vẫn chỉ cần gán một lần.

Một vài nguyên tắc:

- Liệt kê cột thay vì `select *`. Thêm một cột vào bảng không làm hỏng ánh xạ, và người đọc biết record cần những cột nào.
- Repository chỉ làm việc với CSDL. Kiểm tra nghiệp vụ và ném ngoại lệ nghiệp vụ đặt ở service.
- Method trả `Optional`, `List`, `boolean` hoặc số, không trả `null`.
- Mỗi repository phụ trách một bảng chính và những bảng con gắn chặt với nó.

---

## 4.5 Câu SQL dài đặt ở đâu

Text block của Java 15 trở lên, như `decreaseStock` ở trên, giữ được xuống dòng và thụt lề, đọc dễ hơn nhiều so với nối chuỗi bằng `+`.

Với câu báo cáo hàng chục dòng, có thể đặt trong file `.sql` riêng trong `resources` rồi đọc một lần khi khởi động. Đổi lại, câu SQL nằm xa code dùng nó. Phần lớn dự án giữ SQL ngay trong repository bằng text block, chỉ tách file khi câu lệnh thật sự dài.

---

## 4.6 Câu hỏi ôn tập

1. Viết `findById` trả `Optional` bằng ba API và so sánh.
2. Kể ba việc `JdbcTemplate` làm được mà `JdbcClient` không làm trực tiếp.
3. Dự án mới trên Spring Boot 3.5 nên dùng API nào cho truy vấn thông thường? Cho batch?
4. Vì sao nên liệt kê cột thay vì `select *` khi ánh xạ sang record?
5. Kiểm tra "không đủ hàng thì ném `OutOfStockException`" nên đặt ở repository hay service?
6. Text block giúp gì cho câu SQL dài?
