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

Đặt code của phần này trong package `com.backend.springjdbc.repo`.

```text
src/main/java/com/backend/springjdbc/
└── repo/
    ├── theory/
    │   ├── exception/
    │   │   ├── EmailAlreadyUsedException.java
    │   │   └── ProductNotFoundException.java
    │   ├── Product.java
    │   ├── Slice.java
    │   ├── CustomerRepository.java
    │   ├── ProductRepository.java
    │   ├── ProductService.java
    │   └── ExceptionTreeDemo.java
    └── exercises/
        ├── Ex01...java
        └── Ex10BrokenProductRepository.java
src/test/java/com/backend/springjdbc/repo/
├── ProductRepositoryTest.java
├── OptimisticLockingTest.java
└── PaginationTest.java
```

Quy tắc đặt tên và tổ chức:

- Mọi SQL nằm trong `...Repository`. Service không có chuỗi SQL nào.
- Ngoại lệ nghiệp vụ nằm trong package `exception`, kế thừa `RuntimeException`.
- Record dữ liệu có trường `version` khi bảng có cột đó.

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `ExceptionTreeDemo.java` | Ghi chú 1 | Gây từng loại lỗi, in chuỗi lớp cha và SQLState |
| `CustomerRepository.java` | Ghi chú 2 | `insert` đổi `DuplicateKeyException` thành `EmailAlreadyUsedException` |
| `ProductRepository.java` | Ghi chú 2, 3, 4 | `findById`, `updatePrice` có phiên bản, `page`, `after` |
| `ProductService.java` | Ghi chú 3 | `addStock` thử lại tối đa 3 lần, mỗi lần một giao dịch |
| `Slice.java` | Ghi chú 4 | Record chứa danh sách và `hasNext` |
| `OptimisticLockingTest.java` | Ghi chú 3 | Hai lần đọc, hai lần sửa, lần thứ hai ném lỗi |
| `PaginationTest.java` | Ghi chú 4 | Đi hết các trang bằng keyset, không trùng, không sót |

Gợi ý khi viết:

- Nạp nhiều dòng bằng một câu `insert ... select ... from system_range(1, 200000)` của H2 thay vì vòng lặp Java.
- Kiểm tra trang trôi bằng cách thêm dòng giữa hai lần lấy trang.

---

## 5.3 Lỗi thường gặp khi chạy

| Thông báo hoặc hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `DataIntegrityViolationException` nhưng không biết ràng buộc nào | Khóa ngoại, `NOT NULL`, `CHECK` chung một lớp | Đọc SQLState hoặc tên ràng buộc, ghi chú 1 |
| `DuplicateKeyException` lọt ra tới controller | Repository không đổi lỗi | Ghi chú 2 mục 2.3 |
| Lưu thành công nhưng dữ liệu không đổi | Không kiểm tra số dòng của `update()` | Ghi chú 2 mục 2.4 |
| Hai người sửa, một thay đổi biến mất | Không có cột `version` | Ghi chú 3 |
| `OptimisticLockingFailureException` dù không ai khác sửa | Quên tăng `version`, hoặc gửi sai phiên bản từ client | Kiểm tra câu `UPDATE` và dữ liệu gửi lên |
| Trang sau trùng dòng với trang trước | Thiếu `order by` duy nhất, hoặc có dòng mới khi dùng `offset` | Ghi chú 4 mục 4.1 và 4.4 |
| Trang sâu rất chậm | `offset` lớn | Keyset, ghi chú 4 mục 4.3 |

---

## 5.4 Cách chạy

```powershell
mvn test -Dtest="ProductRepositoryTest,OptimisticLockingTest,PaginationTest"
```

Test đo thời gian nên in kết quả, không khẳng định một con số cố định, vì tốc độ phụ thuộc máy. Có thể khẳng định keyset ở trang cuối nhanh hơn `offset` ở trang cuối.

---

## 5.5 Bài tập

1. **Cây ngoại lệ:** gây ít nhất sáu loại lỗi khác nhau, in tên ngoại lệ Spring, chuỗi lớp cha và SQLState gốc.
2. **Phân biệt vi phạm:** viết method nhận `DataIntegrityViolationException` và trả `"khóa ngoại"`, `"not null"`, `"check"` hoặc `"khác"` dựa vào SQLState.
3. **Đổi lỗi:** `CustomerRepository.insert` ném `EmailAlreadyUsedException`. Test rằng `cause` là `DuplicateKeyException`.
4. **Số dòng:** `ProductRepository.delete(id)` ném `ProductNotFoundException` khi không có dòng nào bị xóa.
5. **Mất cập nhật:** tái hiện thí nghiệm A và B ở ghi chú 3 mục 3.3, trước và sau khi có kiểm tra phiên bản.
6. **Thử lại:** viết `addStock` với tối đa 3 lần thử. Dùng hai luồng cùng cộng 100 lần, kiểm tra tồn kho cuối cùng đúng.
7. **Offset và keyset:** nạp 200 000 dòng, đo cả hai cách ở đầu, giữa, cuối.
8. **Trang trôi:** tái hiện thí nghiệm ở ghi chú 4 mục 4.4 với cả `offset` và keyset.
9. **Keyset hai cột:** viết `afterByPrice(price, id, size)` và test đi hết các trang khi nhiều sản phẩm cùng giá.
10. **Tìm lỗi:** repository dưới đây có đúng năm lỗi. Tìm và sửa cả năm.

```java
@Repository
public class Ex10BrokenProductRepository {
    private final JdbcClient db;

    public Ex10BrokenProductRepository(JdbcClient db) {
        this.db = db;
    }

    public Product findById(long id) {
        try {
            return db.sql("select id, name, price, stock, version from products where id = :id")
                    .param("id", id).query(Product.class).single();
        } catch (DataAccessException e) {
            return null;
        }
    }

    public void updatePrice(Product p, BigDecimal price) {
        db.sql("update products set price = :price where id = :id and version = :version")
                .param("price", price).param("id", p.id()).param("version", p.version())
                .update();
    }

    public List<Product> page(int page, int size) {
        return db.sql("select id, name, price, stock, version from products limit :size offset :offset")
                .param("size", size).param("offset", page * size)
                .query(Product.class).list();
    }

    public List<Product> afterByPrice(BigDecimal price, long id, int size) {
        return db.sql("select id, name, price, stock, version from products where price > :price and id > :id order by price, id limit :size")
                .param("price", price).param("id", id).param("size", size)
                .query(Product.class).list();
    }
}
```

Gợi ý: bắt quá rộng rồi trả `null`, không tăng phiên bản, không kiểm tra số dòng, thiếu `order by`, điều kiện keyset hai cột sai.

---

## 5.6 Tự kiểm tra

Sau khi hoàn thành, bạn nên tự trả lời được mà không cần xem tài liệu:

- Mỗi loại lỗi CSDL thành ngoại lệ Spring nào, và nhánh transient khác non-transient thế nào.
- Ranh giới giữa repository và service, cách đổi lỗi kỹ thuật thành lỗi nghiệp vụ.
- Vì sao phải kiểm tra số dòng của `update()`.
- Mất cập nhật là gì và cột `version` ngăn nó thế nào.
- Cách thử lại an toàn, và khi nào dùng khóa bi quan.
- Vì sao `offset` chậm dần và bị trôi trang, keyset khắc phục ra sao và mất gì.
