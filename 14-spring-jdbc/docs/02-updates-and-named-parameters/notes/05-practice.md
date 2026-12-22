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

Đặt code của phần này trong package `com.backend.springjdbc.writing`.

```text
src/main/java/com/backend/springjdbc/
└── writing/
    ├── theory/
    │   ├── model/
    │   │   ├── NewCustomer.java
    │   │   └── NewProduct.java
    │   ├── CustomerWriter.java
    │   ├── ProductWriter.java
    │   └── CustomerImporter.java
    └── exercises/
        ├── Ex01...java
        └── Ex10BrokenWriter.java
src/test/java/com/backend/springjdbc/writing/
├── CustomerWriterTest.java
└── CustomerImporterTest.java
```

Quy tắc đặt tên và tổ chức:

- Dữ liệu đầu vào cho việc thêm mới là record riêng, tên bắt đầu bằng `New`, không có `id`.
- Tên tham số đặt tên trùng tên cột hoặc tên thuộc tính của record, để dùng thẳng được `SimplePropertySqlParameterSource`.
- Test ghi dữ liệu luôn chạy trên CSDL sạch hoặc được rollback, phần 06.

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `CustomerWriter.java` | Ghi chú 1, 2 | `create` trả id bằng `KeyHolder`, `rename` kiểm tra số dòng, bắt `DuplicateKeyException` để báo email trùng |
| `ProductWriter.java` | Ghi chú 2, 4 | `create` bằng `SimpleJdbcInsert` có `usingColumns`, `update` bằng tham số đặt tên lấy từ record, `findByIds` với danh sách |
| `CustomerImporter.java` | Ghi chú 3 | Nhập danh sách lớn bằng batch có kích thước, chạy trong giao dịch |
| `*Test.java` | Mọi ghi chú | Email trùng, id không tồn tại, danh sách rỗng, batch có một dòng lỗi |

Gợi ý khi viết:

- Bật log `JdbcTemplate` mức `DEBUG` để đếm số câu lệnh, nhất là khi so vòng lặp với batch.
- Mỗi lần dùng `SimpleJdbcInsert`, in `getInsertString()` một lần để thấy nó thật sự chèn những cột nào.

---

## 5.3 Lỗi thường gặp khi chạy

| Thông báo hoặc hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `The getKey method should only be used when a single key is returned` | `RETURN_GENERATED_KEYS` làm driver trả nhiều cột | Chỉ định `new String[]{"id"}`, ghi chú 1 |
| `No value supplied for the SQL parameter 'x'` | Gõ sai tên tham số, hoặc record không có thuộc tính `x` | Sửa tên, ghi chú 2 |
| `Data conversion error converting "JAVA_OBJECT to BIGINT"` | Truyền `List` cho `in (?)` | Dùng `in (:ids)` với tham số đặt tên |
| Lỗi cú pháp `in ()` trên PostgreSQL | Danh sách rỗng | Kiểm tra rỗng trước khi gọi |
| `NullPointerException` khi tạo `Map.of` | Một giá trị là `null` | `MapSqlParameterSource` |
| `NULL not allowed for column "VERSION"` dù cột có `DEFAULT` | `SimpleJdbcInsert` không có `usingColumns` | Ghi chú 4 mục 4.4 |
| Một trường không được lưu, không có lỗi | `SimpleJdbcInsert` bỏ qua khóa không khớp cột | Sửa tên khóa, dùng `usingColumns` |
| Batch lỗi nhưng một phần dữ liệu đã lưu | Không có giao dịch | Bọc batch trong giao dịch, ghi chú 3 |
| `DuplicateKeyException` khi chạy lại import | Dữ liệu đã có | Câu lệnh idempotent hoặc kiểm tra trước |

---

## 5.4 Cách chạy

Chạy test của phần này:

```powershell
mvn test -Dtest="Customer*Test"
```

So sánh thời gian, đặt trong test, in ra số mili giây:

```java
long t0 = System.nanoTime();
importer.importAll(rows);
System.out.println((System.nanoTime() - t0) / 1_000_000 + " ms");
```

Xem câu lệnh `SimpleJdbcInsert` sinh ra:

```powershell
mvn test "-Dlogging.level.org.springframework.jdbc.core.simple=DEBUG"
```

---

## 5.5 Bài tập

1. **Số dòng bị ảnh hưởng:** viết `rename`, `delete`, `decreaseStock`. Mỗi method phân biệt được thành công, không tìm thấy, và với `decreaseStock` là không đủ hàng.
2. **Lập bảng vi phạm:** gây ra sáu vi phạm ở mục 1.2 của ghi chú 1. Viết test khẳng định đúng lớp ngoại lệ Spring cho từng trường hợp.
3. **Hai cách lấy khóa:** lấy id vừa sinh bằng tên cột và bằng `RETURN_GENERATED_KEYS`. Giải thích kết quả khác nhau.
4. **Email đã dùng:** `CustomerWriter.create` bắt `DuplicateKeyException` và ném `EmailAlreadyUsedException` của bạn. Những vi phạm khác không được bị bắt nhầm.
5. **Tham số đặt tên:** viết lại một câu `UPDATE` 5 tham số bằng dấu `?` và bằng tên. Cố ý đổi chỗ hai tham số cùng kiểu ở mỗi bản và so sánh.
6. **Danh sách:** viết `findByIds(List<Long> ids)` trả rỗng ngay khi danh sách rỗng, không gọi CSDL. Test bằng cách đếm dòng log.
7. **Batch và vòng lặp:** chèn 5000 dòng bằng vòng lặp và bằng batch kích thước 500. Ghi lại thời gian và số lần gửi.
8. **Batch có lỗi:** batch 10 dòng, dòng 6 trùng email. Chạy không có và có giao dịch, ghi lại số dòng còn lại mỗi lần.
9. **SimpleJdbcInsert:** tái hiện lỗi `NULL not allowed for column "VERSION"`, sửa bằng `usingColumns`, in câu lệnh trước và sau khi sửa.
10. **Tìm lỗi:** lớp dưới đây có đúng năm lỗi. Tìm và sửa cả năm.

```java
@Repository
public class Ex10BrokenWriter {
    private final JdbcTemplate jdbc;
    private final NamedParameterJdbcTemplate named;
    private final SimpleJdbcInsert productInsert;

    public Ex10BrokenWriter(JdbcTemplate jdbc, NamedParameterJdbcTemplate named) {
        this.jdbc = jdbc;
        this.named = named;
        this.productInsert = new SimpleJdbcInsert(jdbc).withTableName("products").usingGeneratedKeyColumns("id");
    }

    public long create(String email, String fullName, String note) {
        KeyHolder kh = new GeneratedKeyHolder();
        named.update("insert into customers (email, full_name) values (:email, :name)",
                new MapSqlParameterSource(Map.of("email", email, "name", fullName, "note", note)),
                kh);
        return kh.getKey().longValue();
    }

    public List<String> names(List<Long> ids) {
        return jdbc.queryForList("select name from products where id in (?)", String.class, ids);
    }

    public void importAll(List<Object[]> rows) {
        for (Object[] r : rows) {
            jdbc.update("insert into customers (email, full_name) values (?, ?)", r);
        }
    }

    public long createProduct(NewProduct p) {
        return productInsert.executeAndReturnKey(new SimplePropertySqlParameterSource(p)).longValue();
    }
}
```

Gợi ý: giá trị `null` trong `Map.of`, cột khóa khi lấy id, danh sách cho `IN`, số lần đi tới CSDL và tính toàn vẹn khi nhập, các cột có `DEFAULT`.

---

## 5.6 Tự kiểm tra

Sau khi hoàn thành, bạn nên tự trả lời được mà không cần xem tài liệu:

- Ý nghĩa giá trị trả về của `update` và cách dùng nó để kiểm tra nghiệp vụ.
- Ngoại lệ nào ứng với từng loại vi phạm ràng buộc, và cách bắt riêng trường hợp trùng khóa.
- Cách lấy khóa sinh tự động và vì sao phải chỉ định tên cột.
- Cách dùng tham số đặt tên, danh sách cho `IN`, tham số lấy từ record.
- Ba dạng `batchUpdate`, cách đo lợi ích, và vì sao batch nên nằm trong giao dịch.
- Hai bẫy của `SimpleJdbcInsert` và cách tránh.
