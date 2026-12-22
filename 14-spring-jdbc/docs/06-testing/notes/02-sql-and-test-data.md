# 2. Dữ liệu test với @Sql

## Mục lục

1. [Dữ liệu chung và dữ liệu riêng](#21-dữ-liệu-chung-và-dữ-liệu-riêng)
2. [@Sql](#22-sql)
3. [Pha chạy của @Sql](#23-pha-chạy-của-sql)
4. [@Commit làm bẩn test sau](#24-commit-làm-bẩn-test-sau)
5. [TestTransaction](#25-testtransaction)
6. [Dựng dữ liệu trong code](#26-dựng-dữ-liệu-trong-code)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 Dữ liệu chung và dữ liệu riêng

| Loại | Ở đâu | Ví dụ |
|---|---|---|
| Cấu trúc bảng | `schema.sql` | Mọi test cần |
| Dữ liệu nền | `data.sql` | 2 khách hàng, 3 sản phẩm |
| Dữ liệu của một test | `@Sql` hoặc code trong test | Sản phẩm hết hàng cho test đặt hàng thất bại |

Dữ liệu nền nên ít và ổn định. Mỗi test cần tình huống đặc biệt thì tự tạo, để người đọc test thấy ngay dữ liệu đầu vào mà không phải mở file khác.

---

## 2.2 @Sql

```sql
-- src/test/resources/sql/extra-products.sql
insert into products (name, price, stock) values ('Tai nghe', 900000, 7);
insert into products (name, price, stock) values ('Loa', 1500000, 2);
```

```java
@Test
@Sql("/sql/extra-products.sql")
void withSql() { ... }
```

Kết quả thật, các test chạy theo thứ tự:

```text
test có @Sql          : 5 sản phẩm
test ngay sau đó      : 3 sản phẩm
```

Script chạy **trong giao dịch của test**, nên bị rollback cùng test. Không cần dọn dẹp.

Vài cách viết khác:

```java
@Sql(statements = "update products set stock = 0 where id = 1")
@Sql({"/sql/customers.sql", "/sql/orders.sql"})
@Sql(scripts = "/sql/x.sql", config = @SqlConfig(encoding = "UTF-8"))
```

Đặt `@Sql` trên lớp thì áp dụng cho mọi test của lớp. Nhớ bảng mã: dữ liệu có tiếng Việt thì khai báo `encoding`, phần 00 ghi chú 3 mục 3.6.

---

## 2.3 Pha chạy của @Sql

```java
@Test
@Sql(scripts = "/sql/extra-products.sql", executionPhase = Sql.ExecutionPhase.BEFORE_TEST_METHOD)
@Sql(statements = "delete from products where id > 3", executionPhase = Sql.ExecutionPhase.AFTER_TEST_METHOD)
void phases() { ... }
```

Kết quả thật với `@AutoConfigureTestDatabase(replace = NONE)` và giao dịch test vẫn bật: bên trong test thấy 5 sản phẩm, test tiếp theo thấy 3.

`AFTER_TEST_METHOD` cần thiết khi test **không** chạy trong giao dịch, ví dụ test với `@SpringBootTest` hoặc test đã tắt giao dịch, ghi chú 3 mục 3.5. Khi đó không có rollback tự động, phải tự dọn.

Theo tài liệu Spring Framework 6.1, còn có `BEFORE_TEST_CLASS` và `AFTER_TEST_CLASS` cho `@Sql` đặt trên lớp.

---

## 2.4 @Commit làm bẩn test sau

```java
@Test @Order(5) @Commit
void committed() {
    db.sql("insert into customers (email, full_name) values ('commit@x.com', 'C')").update();
}

@Test @Order(6)
void afterCommit() { ... đếm khách hàng ... }
```

Kết quả thật: test thứ sáu thấy **3** khách hàng thay vì 2. Dữ liệu đã commit ở lại trong CSDL nhúng, mà CSDL đó sống cùng context, và context được dùng lại cho mọi lớp test cùng cấu hình, ghi chú 1 mục 1.5.

Hệ quả: test chạy riêng thì qua, chạy cả bộ thì lỗi, hoặc ngược lại, tùy thứ tự. Đây là loại lỗi test khó tìm nhất. Tránh `@Commit`. Nếu buộc phải dùng, dọn dẹp bằng `@Sql` pha `AFTER_TEST_METHOD`.

---

## 2.5 TestTransaction

Đôi khi một test cần commit giữa chừng rồi kiểm tra từ một giao dịch mới:

```java
db.sql("insert into products (name, price, stock) values ('X', 1, 1)").update();
TestTransaction.flagForCommit();
TestTransaction.end();                  // commit
TestTransaction.start();                // giao dịch mới
... đếm sản phẩm ...
db.sql("delete from products where name = 'X'").update();
TestTransaction.flagForCommit();        // commit cả việc dọn dẹp
```

Kết quả thật:

```text
sau end, isActive      : false
giao dịch mới thấy     : 4 sản phẩm
test tiếp theo thấy    : 3 sản phẩm
```

`TestTransaction` chỉ dùng được khi test đang có giao dịch do Spring quản lý. Mặc định `isFlaggedForRollback()` là `true`, kết quả thật.

---

## 2.6 Dựng dữ liệu trong code

Với dữ liệu phức tạp, một lớp dựng dữ liệu dễ đọc hơn nhiều file SQL:

```java
class TestData {
    private final JdbcClient db;
    TestData(JdbcClient db) { this.db = db; }

    long product(String name, int stock) {
        KeyHolder kh = new GeneratedKeyHolder();
        db.sql("insert into products (name, price, stock) values (:n, 100000, :s)")
                .param("n", name).param("s", stock).update(kh, "id");
        return kh.getKeyAs(Long.class);
    }
}

@Test
void placeOrder_failsWhenOutOfStock() {
    long id = data.product("Hết hàng", 0);
    assertThatThrownBy(() -> service.placeOrder(1, Map.of(id, 1)))
            .isInstanceOf(OutOfStockException.class);
}
```

Mỗi giá trị không quan trọng với test, như giá 100 000, có mặc định. Test chỉ nêu điều nó quan tâm: tồn kho 0.

| | `@Sql` | Code dựng dữ liệu |
|---|---|---|
| Dữ liệu lớn, cố định | Tốt | Dài dòng |
| Lấy id vừa tạo | Khó | Dễ |
| Đọc test thấy ngay dữ liệu | Phải mở file | Có |
| Sửa khi đổi cột | Sửa mọi file | Sửa một chỗ |

---

## 2.7 Câu hỏi ôn tập

1. Dữ liệu nào nên ở `data.sql`, dữ liệu nào nên ở từng test?
2. Script của `@Sql` có bị rollback không? Vì sao?
3. Khi nào cần `@Sql` pha `AFTER_TEST_METHOD`?
4. Vì sao `@Commit` làm hỏng test khác? Kể lại thí nghiệm.
5. Viết đoạn code commit giữa chừng bằng `TestTransaction`.
6. So sánh `@Sql` và lớp dựng dữ liệu trong code.
