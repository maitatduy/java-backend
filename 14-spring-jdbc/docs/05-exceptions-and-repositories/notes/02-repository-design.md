# 2. Thiết kế repository

## Mục lục

1. [Repository làm gì, không làm gì](#21-repository-làm-gì-không-làm-gì)
2. [Một repository hoàn chỉnh](#22-một-repository-hoàn-chỉnh)
3. [Đổi lỗi kỹ thuật thành lỗi nghiệp vụ](#23-đổi-lỗi-kỹ-thuật-thành-lỗi-nghiệp-vụ)
4. [Kiểm tra số dòng bị ảnh hưởng](#24-kiểm-tra-số-dòng-bị-ảnh-hưởng)
5. [Interface hay lớp cụ thể](#25-interface-hay-lớp-cụ-thể)
6. [Kiểm tra trước hay để CSDL báo](#26-kiểm-tra-trước-hay-để-csdl-báo)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 Repository làm gì, không làm gì

| Repository | Service |
|---|---|
| Biết SQL, tên bảng, tên cột | Không biết SQL |
| Mỗi method là một thao tác dữ liệu | Mỗi method là một nghiệp vụ |
| Trả record hoặc kiểu đơn giản | Gọi nhiều repository |
| Không có `@Transactional` | Có `@Transactional` |
| Không gọi repository khác | Kiểm tra quy tắc nghiệp vụ |

Repository là nơi duy nhất trong ứng dụng có SQL. Đổi CSDL, đổi tên cột, tối ưu một truy vấn thì chỉ sửa một lớp.

---

## 2.2 Một repository hoàn chỉnh

```java
@Repository
public class ProductRepository {
    private static final String COLUMNS = "id, name, price, stock, version";
    private final JdbcClient db;

    public ProductRepository(JdbcClient db) {
        this.db = db;
    }

    public Optional<Product> findById(long id) {
        return db.sql("select " + COLUMNS + " from products where id = :id")
                .param("id", id)
                .query(Product.class)
                .optional();
    }

    public long insert(NewProduct p) {
        KeyHolder kh = new GeneratedKeyHolder();
        db.sql("insert into products (name, price, stock) values (:name, :price, :stock)")
                .paramSource(p)
                .update(kh, "id");
        return kh.getKeyAs(Long.class);
    }

    public boolean decreaseStock(long id, int qty) {
        return db.sql("update products set stock = stock - :qty where id = :id and stock >= :qty")
                .param("id", id)
                .param("qty", qty)
                .update() == 1;
    }
}
```

Các quy ước đã gặp ở các phần trước, gom lại một chỗ:

- Liệt kê cột trong một hằng số, không `select *`.
- Không tìm thấy thì trả `Optional`, danh sách rỗng thì trả `List` rỗng, không trả `null`.
- Thao tác có điều kiện trả `boolean` từ số dòng bị ảnh hưởng.
- Không nối giá trị vào SQL, phần 03 ghi chú 3.

---

## 2.3 Đổi lỗi kỹ thuật thành lỗi nghiệp vụ

Người gọi `register(email)` không nên phải biết `DuplicateKeyException`. Đó là chi tiết của CSDL. Repository đổi nó thành một ngoại lệ có nghĩa với nghiệp vụ:

```java
public class EmailAlreadyUsedException extends RuntimeException {
    public EmailAlreadyUsedException(String email, Throwable cause) {
        super("Email đã được dùng: " + email, cause);
    }
}

public long insert(String email, String fullName) {
    try {
        ...
    } catch (DuplicateKeyException e) {
        throw new EmailAlreadyUsedException(email, e);
    }
}
```

Vài điều cần nhớ:

- Bắt **hẹp nhất** có thể, đúng quanh câu lệnh, đúng lớp ngoại lệ.
- Nếu bảng có nhiều khóa duy nhất, `DuplicateKeyException` không cho biết khóa nào. Đọc tên ràng buộc trong thông báo, hoặc đặt tên ràng buộc rõ ràng như `uq_customers_email` khi tạo bảng.
- Giữ ngoại lệ gốc làm `cause` để log còn đủ thông tin.
- Ngoại lệ nghiệp vụ kế thừa `RuntimeException` để giao dịch vẫn rollback, phần 04 ghi chú 2.
- Bắt rồi ném lại trong cùng method không đi qua proxy nên không gây `UnexpectedRollbackException`. Nhưng trên PostgreSQL, giao dịch đã bị hủy sau câu lệnh lỗi, phần 04 ghi chú 2 mục 2.6.

---

## 2.4 Kiểm tra số dòng bị ảnh hưởng

`update()` trả số dòng bị ảnh hưởng. Bỏ qua con số này là bỏ qua thông tin quan trọng:

| Kết quả | Nghĩa có thể có |
|---|---|
| `1` | Thành công |
| `0` | Không tìm thấy id, hoặc điều kiện không thỏa, hoặc phiên bản đã đổi |
| Lớn hơn 1 | Câu `where` sai, sửa nhầm nhiều dòng |

Kết quả thật ở ghi chú 3: câu `update ... where id = :id and version = :version` trả `0` khi phiên bản đã đổi. Nếu code không kiểm tra, người dùng nhận thông báo thành công trong khi không có gì thay đổi.

```java
public void updatePrice(Product p, BigDecimal price) {
    int rows = db.sql("update products set price = :price, version = version + 1 where id = :id and version = :version")
            ...
            .update();
    if (rows == 0) {
        throw new OptimisticLockingFailureException("Sản phẩm " + p.id() + " đã bị người khác sửa");
    }
}
```

---

## 2.5 Interface hay lớp cụ thể

| Cách | Khi nào |
|---|---|
| Lớp cụ thể `ProductRepository` | Mặc định. Chỉ có một cài đặt, test bằng CSDL thật |
| Interface `ProductRepository` và lớp `JdbcProductRepository` | Có nhiều cài đặt thật, ví dụ JDBC và gọi API, hoặc tách module |

Spring tạo proxy bằng lớp con, không cần interface. Test repository nên chạy với CSDL thật, phần 06, nên interface chỉ để giả lập trong test service là không đủ lý do. Module Spring Data JPA dùng interface theo một cách khác hẳn: Spring tự sinh cài đặt.

---

## 2.6 Kiểm tra trước hay để CSDL báo

```java
// cách 1: kiểm tra trước
if (repo.existsByEmail(email)) throw new EmailAlreadyUsedException(email, null);
repo.insert(email, name);

// cách 2: để CSDL báo
repo.insert(email, name);   // bên trong đổi DuplicateKeyException
```

Cách 1 dễ đọc nhưng có khe hở: hai yêu cầu cùng kiểm tra, cùng thấy chưa có, cùng thêm. Một trong hai vẫn gặp `DuplicateKeyException`. Ràng buộc trong CSDL là thứ duy nhất đảm bảo đúng khi có đồng thời.

Cách làm hay gặp: kiểm tra trước để thông báo thân thiện cho trường hợp phổ biến, **và** vẫn xử lý `DuplicateKeyException` cho trường hợp hiếm. Không bao giờ bỏ ràng buộc trong CSDL chỉ vì đã kiểm tra ở Java.

---

## 2.7 Câu hỏi ôn tập

1. Kể năm khác biệt giữa repository và service.
2. Bốn quy ước của một method repository là gì?
3. Viết đoạn code đổi `DuplicateKeyException` thành `EmailAlreadyUsedException`. Vì sao phải giữ `cause`?
4. `update()` trả `0` có thể nghĩa là gì? Trả `5` khi chỉ sửa theo id thì sao?
5. Khi nào nên tách interface cho repository?
6. Vì sao kiểm tra `existsByEmail` trước khi thêm vẫn chưa đủ?
