# 4. Repository đầu tiên

## Mục lục

1. [Khai báo repository](#41-khai-báo-repository)
2. [Các interface có sẵn](#42-các-interface-có-sẵn)
3. [Đọc: mỗi method một câu SQL](#43-đọc-mỗi-method-một-câu-sql)
4. [save với đối tượng mới](#44-save-với-đối-tượng-mới)
5. [save với đối tượng đã có](#45-save-với-đối-tượng-đã-có)
6. [Sửa mà không save](#46-sửa-mà-không-save)
7. [Xóa](#47-xóa)
8. [Câu hỏi ôn tập](#48-câu-hỏi-ôn-tập)

---

## 4.1 Khai báo repository

```java
public interface ProductRepository extends JpaRepository<Product, Long> {
}
```

Hai tham số kiểu: entity và kiểu của khóa. Spring Data tạo bean lúc khởi động. Kết quả thật: bean là một proxy JDK, lớp thật bên dưới là `org.springframework.data.jpa.repository.support.SimpleJpaRepository`.

Theo tài liệu Spring Data, mọi method của `SimpleJpaRepository` có `@Transactional`, method đọc có `readOnly = true`. Vì vậy gọi repository ngoài một service có giao dịch thì mỗi lời gọi là một giao dịch riêng.

---

## 4.2 Các interface có sẵn

| Interface | Thêm gì |
|---|---|
| `Repository` | Không có method nào, chỉ đánh dấu |
| `CrudRepository` | `save`, `findById`, `existsById`, `findAll`, `count`, `deleteById`, `delete`, trả `Iterable` |
| `ListCrudRepository` | Như trên nhưng trả `List` |
| `PagingAndSortingRepository` | `findAll(Sort)`, `findAll(Pageable)`, phần 02 |
| `JpaRepository` | Gộp tất cả, thêm `flush`, `saveAndFlush`, `deleteAllInBatch`, `getReferenceById` |

`JpaRepository` là lựa chọn phổ biến. Muốn hạn chế, ví dụ repository chỉ đọc, kế thừa `Repository` và tự khai báo những method cần:

```java
public interface ProductReadRepository extends Repository<Product, Long> {
    Optional<Product> findById(Long id);
    List<Product> findAll();
}
```

---

## 4.3 Đọc: mỗi method một câu SQL

Kết quả thật, ghi lại bằng `StatementInspector`:

| Gọi | Kết quả | Câu SQL |
|---|---|---|
| `findById(2L)` | `Product[id=2, name=Chuột, ...]` | `select p1_0.id,p1_0.category_id,p1_0.name,p1_0.price,p1_0.stock,p1_0.version from products p1_0 where p1_0.id=?` |
| `findById(99L)` | `Optional.empty` | Như trên |
| `count()` | `3` | `select count(*) from products p1_0` |
| `existsById(1L)` | `true` | `select count(*) from products p1_0 where p1_0.id=?` |
| `findAll()` | 3 sản phẩm | `select ... from products p1_0` |

Hibernate tự đặt bí danh `p1_0` cho bảng và liệt kê đủ cột. Không có `select *`.

`findAll()` không phân trang. Trên bảng một triệu dòng, nó đọc cả triệu dòng vào bộ nhớ. Phần 02 có phân trang.

---

## 4.4 save với đối tượng mới

```java
products.save(new Product("Tai nghe", new BigDecimal("900000"), 7));
```

Kết quả thật:

```text
trả về : Product[id=4, name=Tai nghe, price=900000, stock=7, version=0]
sql    : insert into products (category_id,name,price,stock,version,id) values (?,?,?,?,?,default)
```

Một câu `insert`, khóa do CSDL sinh được gán lại vào đối tượng. `version` được Hibernate đặt là `0`.

Làm sao Spring Data biết đây là đối tượng mới? Theo tài liệu Spring Data: nếu entity có trường `@Version` kiểu đối tượng thì nhìn trường đó, nếu không thì nhìn khóa. Giá trị `null` nghĩa là mới, gọi `persist`. Khác `null` nghĩa là đã có, gọi `merge`.

---

## 4.5 save với đối tượng đã có

```java
Product p = products.findById(1L).orElseThrow();   // giao dịch 1 kết thúc
p.setPrice(new BigDecimal("460000"));
products.save(p);                                  // giao dịch 2
```

Kết quả thật:

```text
sql : select ... from products p1_0 where p1_0.id=?        findById
sql : select ... from products p1_0 where p1_0.id=?        save, merge đọc lại
sql : update products set category_id=?,name=?,price=?,stock=?,version=? where id=? and version=?
trả về : Product[id=1, name=Bàn phím, price=460000, stock=10, version=1]
```

Ba điều đáng chú ý:

- Sau `findById`, giao dịch đã kết thúc, `p` không còn được Hibernate theo dõi. `save` phải gọi `merge`: đọc lại bản ghi hiện tại, chép các giá trị của `p` vào, rồi mới ghi. Đó là câu `select` thứ hai.
- Câu `update` ghi **mọi cột**, không chỉ cột `price` vừa đổi.
- Có `and version=?` và phiên bản tăng lên `1`: khóa lạc quan có sẵn nhờ `@Version`, phần 04.

Kết quả thật khi bọc cùng đoạn code trong một giao dịch bằng `TransactionTemplate`: chỉ một câu `select` và một câu `update`, **có hay không gọi `save` đều như nhau**. Phần 04 giải thích.

---

## 4.6 Sửa mà không save

```java
Product p = products.findById(2L).orElseThrow();
p.setPrice(new BigDecimal("1"));
// không gọi save
products.findById(2L);
```

Kết quả thật: không có câu `update`, đọc lại vẫn là giá `200000.00`.

Ngoài giao dịch, đối tượng đã tách khỏi Hibernate, sửa nó chỉ là sửa một đối tượng Java. **Trong** một giao dịch thì khác hẳn: sửa là đủ, Hibernate tự ghi khi giao dịch kết thúc. Cùng một đoạn code, hai hành vi, phụ thuộc vào việc có giao dịch hay không. Đây là điều quan trọng nhất cần hiểu về JPA, phần 04.

---

## 4.7 Xóa

| Gọi | Kết quả thật | Câu SQL |
|---|---|---|
| `deleteById(4L)` | Xóa | `select ... where p1_0.id=?` rồi `delete from products where id=? and version=?` |
| `deleteById(99L)` | Không có ngoại lệ, không xóa gì | `select ... where p1_0.id=?` |

`deleteById` đọc entity trước rồi mới xóa. Lý do: Hibernate cần entity để xử lý cascade, callback và phiên bản. Muốn xóa không cần đọc, dùng truy vấn xóa hàng loạt, phần 02.

Id không tồn tại thì **im lặng**. Theo tài liệu Spring Data, đây là thay đổi từ phiên bản 3.0. Trước đó `deleteById` ném `EmptyResultDataAccessException`. Code cũ dựa vào ngoại lệ để báo "không tìm thấy" giờ không còn hoạt động. Muốn báo lỗi, kiểm tra trước bằng `findById` hoặc `existsById`.

---

## 4.8 Câu hỏi ôn tập

1. Lớp nào cài đặt các method của `JpaRepository`? Method của nó có giao dịch không?
2. Kể các interface repository và method mỗi cái thêm vào.
3. `existsById` sinh câu SQL gì?
4. Spring Data dựa vào đâu để quyết định `save` là thêm mới hay cập nhật?
5. Vì sao `save` một đối tượng đọc từ giao dịch trước sinh thêm một câu `select`? Câu `update` có gì đáng chú ý?
6. Sửa một entity mà không gọi `save` thì sao? Câu trả lời phụ thuộc vào điều gì?
7. `deleteById` với id không tồn tại cư xử thế nào trong Spring Data 3?
