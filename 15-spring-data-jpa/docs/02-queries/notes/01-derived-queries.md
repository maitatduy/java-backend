# 1. Truy vấn từ tên method

## Mục lục

1. [Tên method thành câu SQL](#11-tên-method-thành-câu-sql)
2. [Các từ khóa thường dùng](#12-các-từ-khóa-thường-dùng)
3. [Đi theo quan hệ](#13-đi-theo-quan-hệ)
4. [Kiểu trả về](#14-kiểu-trả-về)
5. [Đếm, kiểm tra tồn tại, xóa](#15-đếm-kiểm-tra-tồn-tại-xóa)
6. [Sai tên lúc khởi động](#16-sai-tên-lúc-khởi-động)
7. [Khi nào tên quá dài](#17-khi-nào-tên-quá-dài)
8. [Câu hỏi ôn tập](#18-câu-hỏi-ôn-tập)

---

## 1.1 Tên method thành câu SQL

```java
public interface ProductQueries extends JpaRepository<Product, Long> {
    Optional<Product> findByName(String name);
    List<Product> findByPriceBetweenOrderByPriceAsc(BigDecimal min, BigDecimal max);
}
```

Spring Data đọc tên method lúc khởi động và sinh truy vấn. Kết quả thật:

```text
findByName("Chuột")
  -> Optional[Chuột]
  -> select ... from products p1_0 where p1_0.name=?

findByPriceBetweenOrderByPriceAsc(100000, 500000)
  -> [Chuột, Bàn phím]
  -> select ... from products p1_0 where p1_0.price between ? and ? order by p1_0.price
```

Cấu trúc tên: **tiền tố** `find...By`, rồi **điều kiện** trên tên thuộc tính của entity, không phải tên cột, nối bằng `And`, `Or`, rồi tùy chọn `OrderBy...`. Giữa `find` và `By` có thể có chữ tùy ý, ví dụ `findSliceByStock...`, Spring Data bỏ qua.

---

## 1.2 Các từ khóa thường dùng

Kết quả thật cho từng method:

| Method | Câu SQL, phần điều kiện |
|---|---|
| `findByNameContainingIgnoreCase("màn")` | `where upper(p1_0.name) like upper(?) escape '\'` |
| `findTop2ByOrderByPriceDesc()` | `order by p1_0.price desc fetch first ? rows only` |
| `findFirstByNameStartingWith("Zzz")` | `where p1_0.name like ? escape '\' fetch first ? rows only` |
| `countByStockLessThan(20)` | `select count(p1_0.id) ... where p1_0.stock<?` |

Bảng từ khóa đầy đủ có trong tài liệu Spring Data JPA. Những từ hay gặp:

| Từ khóa | Ý nghĩa |
|---|---|
| `Is`, `Equals`, không ghi gì | `=` |
| `Not`, `In`, `NotIn` | `<>`, `in (...)`, `not in (...)` |
| `LessThan`, `GreaterThanEqual`, `Between` | So sánh |
| `IsNull`, `IsNotNull` | `is null` |
| `Like`, `StartingWith`, `EndingWith`, `Containing` | `like`, ba từ sau tự thêm `%` |
| `IgnoreCase` | Bọc cả hai vế bằng `upper` |
| `True`, `False` | So với hằng `true`, `false` |
| `First`, `Top`, `Top5` | Giới hạn số dòng |
| `OrderBy...Asc`, `Desc` | Sắp xếp |

`Containing` với chuỗi người dùng nhập `%`: kết quả thật là danh sách rỗng. Spring Data tự **thoát** ký tự đặc biệt của `LIKE` và thêm `escape '\'`, khác với Module 14 nơi bạn phải tự viết hàm thoát. Muốn tự kiểm soát mẫu thì dùng `Like` và tự thêm `%`.

---

## 1.3 Đi theo quan hệ

```java
List<Product> findByCategoryName(String categoryName);
```

Kết quả thật: `[Bàn phím, Chuột]` với câu SQL:

```sql
select ... from products p1_0
  left join categories c1_0 on c1_0.id=p1_0.category_id
 where c1_0.name=?
```

`CategoryName` được hiểu là thuộc tính `category`, rồi thuộc tính `name` của nó. Spring Data tự thêm `join`. Khi có thể mơ hồ, ví dụ entity có cả `categoryName` lẫn `category.name`, viết `findByCategory_Name` để chỉ rõ chỗ tách, theo tài liệu Spring Data.

Kết quả thật với `findByCategoryId(1L)` cũng có `left join categories`, dù khóa ngoại `category_id` nằm ngay trong bảng `products`. Câu SQL sinh ra không phải lúc nào cũng tối ưu, cần đọc log.

---

## 1.4 Kiểu trả về

| Kiểu | Không có dòng | Một dòng | Hai dòng trở lên |
|---|---|---|---|
| `Optional<Product>` | `Optional.empty` | Có giá trị | **Lỗi** |
| `Product` | `null` | Có giá trị | **Lỗi** |
| `List<Product>` | `[]` | 1 phần tử | Đủ phần tử |
| `Stream<Product>` | Rỗng | 1 phần tử | Theo tài liệu: phải đóng, cần giao dịch |

Kết quả thật khi thêm một sản phẩm thứ hai tên `Chuột` rồi gọi `findByName("Chuột")`:

```text
IncorrectResultSizeDataAccessException
  gốc NonUniqueResultException: Query did not return a unique result: 2 results were returned
```

Kết quả thật với `findFirstByNameStartingWith("Zzz")` khai báo trả `Product`: `null`. Kiểu trả về đơn mà không bọc `Optional` có thể trả `null`, nên dùng `Optional`.

`findByName` chỉ an toàn khi cột có ràng buộc `unique`. Nếu không, dùng `findFirstByName` hoặc trả `List`.

---

## 1.5 Đếm, kiểm tra tồn tại, xóa

| Method | Kết quả thật | Câu SQL |
|---|---|---|
| `countByStockLessThan(20)` | `2` | `select count(p1_0.id) from products p1_0 where p1_0.stock<?` |
| `existsByName("Chuột")` | `true` | `select p1_0.id from products p1_0 where p1_0.name=? fetch first ? rows only` |
| `deleteByStockLessThan(5)` | | `select ... where p1_0.stock<?` rồi `delete from products where id=? and version=?` cho từng dòng |

`existsBy` dừng ở dòng đầu tiên, rẻ hơn `count`. Chú ý `existsById` của phần 00 lại dùng `count(*)`.

`deleteBy` đọc từng entity rồi xóa **từng cái một**, cần giao dịch. Xóa nghìn dòng là nghìn câu `delete`. Ở thí nghiệm, sản phẩm `Màn hình` đang nằm trong một đơn hàng, câu `delete` vi phạm khóa ngoại:

```text
DataIntegrityViolationException ... Referential integrity constraint violation ... ORDER_ITEMS FOREIGN KEY(PRODUCT_ID)
```

Muốn một câu `delete` cho nhiều dòng, dùng `@Modifying @Query`, ghi chú 4.

---

## 1.6 Sai tên lúc khởi động

```java
List<Product> findByNam(String name);   // gõ thiếu chữ e
```

Kết quả thật: ứng dụng **không khởi động**:

```text
PropertyReferenceException: No property 'nam' found for type 'Product'; Did you mean 'name'
```

Đây là điểm mạnh so với chuỗi SQL trong Module 14: lỗi tên thuộc tính lộ ra ngay lúc khởi động, kể cả gợi ý sửa. Một test khởi động context là đủ để bắt mọi lỗi kiểu này.

---

## 1.7 Khi nào tên quá dài

```java
List<Product> findByCategoryNameAndPriceGreaterThanEqualAndStockGreaterThanOrderByPriceDescNameAsc(...);
```

Đúng cú pháp nhưng không ai đọc nổi. Quy tắc thực tế: tối đa hai điều kiện trong tên. Nhiều hơn thì chuyển sang `@Query` với một tên method có nghĩa nghiệp vụ, ghi chú 2. Bộ lọc tùy chọn như trang tìm kiếm thì theo tài liệu Spring Data dùng `Specification` hoặc Query by Example, nằm ngoài phạm vi phần này.

---

## 1.8 Câu hỏi ôn tập

1. Tên method gồm những phần nào? Điều kiện dùng tên thuộc tính hay tên cột?
2. `Containing` có thoát ký tự `%` người dùng nhập không? Kết quả thí nghiệm?
3. `findByCategoryName` sinh câu SQL thế nào? Khi nào cần dấu gạch dưới?
4. `Optional<Product> findByName` khi có hai dòng thì sao?
5. So sánh câu SQL của `existsByName` và `existsById`.
6. `deleteBy` xóa thế nào? Vì sao không hợp với xóa nhiều dòng?
7. Gõ sai tên thuộc tính thì lỗi xuất hiện lúc nào?
