# 4. Phân trang và cập nhật hàng loạt

## Mục lục

1. [Pageable và Page](#41-pageable-và-page)
2. [Khi nào không có câu đếm](#42-khi-nào-không-có-câu-đếm)
3. [Slice](#43-slice)
4. [Sort và tên thuộc tính sai](#44-sort-và-tên-thuộc-tính-sai)
5. [@Modifying](#45-modifying)
6. [Dữ liệu cũ sau cập nhật hàng loạt](#46-dữ-liệu-cũ-sau-cập-nhật-hàng-loạt)
7. [Câu hỏi ôn tập](#47-câu-hỏi-ôn-tập)

---

## 4.1 Pageable và Page

```java
Page<Product> findByStockGreaterThan(int stock, Pageable pageable);

q.findByStockGreaterThan(0, PageRequest.of(0, 2, Sort.by("price").descending()));
```

Kết quả thật:

```text
[Màn hình, Bàn phím] total=3 pages=2 hasNext=true
select ... from products p1_0 where p1_0.stock>? order by p1_0.price desc fetch first ? rows only
select count(p1_0.id) from products p1_0 where p1_0.stock>?
```

`Page` cần **hai** câu: một lấy dữ liệu, một đếm tổng để biết số trang. Trang được đánh số từ `0`.

`fetch first ? rows only` và `offset ? rows` là cú pháp chuẩn SQL mà Hibernate sinh cho H2. Với MySQL thì là `limit`, theo tài liệu Hibernate. Bạn không phải viết.

---

## 4.2 Khi nào không có câu đếm

Kết quả thật với trang 1, cỡ 2:

```text
[Chuột] total=3
select ... order by p1_0.price desc offset ? rows fetch first ? rows only
```

**Không có** câu `count`. Trang trả về 1 dòng, ít hơn cỡ trang 2, nên Spring Data biết đây là trang cuối và tự tính tổng bằng `2 + 1 = 3`.

Kết quả thật với trang 5, cỡ 2: danh sách rỗng, tổng 3, **có** câu `count` vì không suy ra được.

Câu đếm trên bảng lớn có điều kiện phức tạp có thể chậm hơn câu lấy dữ liệu, Module 14 phần 05. Với `@Query` có `join` phức tạp, có thể viết câu đếm riêng gọn hơn bằng `countQuery`, theo tài liệu Spring Data.

---

## 4.3 Slice

```java
Slice<Product> findSliceByStockGreaterThan(int stock, Pageable pageable);
```

Kết quả thật với trang 0, cỡ 2:

```text
[Bàn phím, Chuột] hasNext=true
select ... order by p1_0.id fetch first ? rows only
```

Một câu duy nhất, không đếm. Theo tài liệu Spring Data, `Slice` lấy `size + 1` dòng: có dòng thừa nghĩa là còn trang sau. Đúng kỹ thuật ở Module 14 phần 05, nhưng có sẵn.

| | `Page` | `Slice` | `List` với `Pageable` |
|---|---|---|---|
| Câu đếm | Có, trừ trang cuối | Không | Không |
| Biết tổng số trang | Có | Không | Không |
| Biết còn trang sau | Có | Có | Không |
| Hợp với | Bảng có số trang | Cuộn vô hạn | Chỉ cần dữ liệu |

`Page` và `Slice` đều dùng `offset`, nên vẫn chậm dần ở trang sâu và bị trôi trang. Từ Spring Data 3.1 có phân trang keyset bằng `Window`:

```java
Window<Product> findFirst2ByOrderByIdAsc(ScrollPosition position);

Window<Product> w = q.findFirst2ByOrderByIdAsc(ScrollPosition.keyset());
Window<Product> w2 = q.findFirst2ByOrderByIdAsc(w.positionAt(w.size() - 1));
```

Kết quả thật:

```text
cửa sổ 1 : [Bàn phím, Chuột] hasNext=true
           select ... order by p1_0.id fetch first ? rows only
cửa sổ 2 : [Màn hình] hasNext=false
           select ... where p1_0.id>? order by p1_0.id fetch first ? rows only
```

Câu thứ hai có `where p1_0.id>?`, đúng kỹ thuật keyset của Module 14 phần 05, do Spring Data tự sinh.

---

## 4.4 Sort và tên thuộc tính sai

```java
PageRequest.of(0, 2, Sort.by("nme"))
```

Kết quả thật, lúc chạy:

```text
PropertyReferenceException: No property 'nme' found for type 'Product'; Did you mean 'name'
```

`Sort` nhận tên **thuộc tính**, Spring Data kiểm tra trước khi tạo truy vấn. Vì vậy truyền thẳng tên cột người dùng gửi lên không gây SQL injection như Module 14 phần 03, nhưng vẫn ném lỗi `500` nếu không kiểm tra. Danh sách cho phép vẫn là cách tốt nhất để ánh xạ tham số `sort` của API.

---

## 4.5 @Modifying

Cập nhật nhiều dòng bằng một câu:

```java
@Modifying
@Query("update Product p set p.price = p.price * 1.1 where p.category.id = :cat")
int raisePrices(@Param("cat") Long categoryId);
```

Kết quả thật: `rows=2`, một câu SQL:

```sql
update products p1_0 set price=(p1_0.price*1.1) where p1_0.category_id=?
```

Quên `@Modifying`, kết quả thật:

```text
InvalidDataAccessApiUsageException
  gốc IllegalSelectQueryException: Expecting a SELECT Query ..., but found ... SqmUpdateStatement
```

Hai điều cần nhớ:

- Cần giao dịch, như mọi thao tác ghi.
- Câu `update` hàng loạt **không** tăng `version`. Kết quả thật: sau hai lần tăng giá, `version` vẫn là `0`. Một người dùng khác đang sửa sản phẩm đó sẽ ghi đè mà không gặp xung đột. Theo tài liệu Hibernate, JPQL có cú pháp `update versioned` để tăng phiên bản.

---

## 4.6 Dữ liệu cũ sau cập nhật hàng loạt

Trong một giao dịch: đọc sản phẩm 1, tăng giá hàng loạt, đọc lại sản phẩm 1. Kết quả thật:

```text
@Modifying                         : rows=2 before=450000.00 again=450000.00 same=true
@Modifying(clearAutomatically=true): rows=2 before=495000.00 again=544500.00 same=false
```

Lần đầu, đọc lại vẫn thấy giá **cũ**, và đó là **cùng một đối tượng**. Câu `update` chạy thẳng trên CSDL, không đi qua các đối tượng Hibernate đang giữ trong persistence context. `findById` thấy đối tượng đã có sẵn và trả nó luôn, không cần hỏi CSDL. Phần 04 giải thích cơ chế này.

`clearAutomatically = true` xóa persistence context sau câu `update`, lần đọc sau phải hỏi lại CSDL và thấy giá mới. Đổi lại, mọi đối tượng đang giữ đều bị tách ra, thay đổi chưa ghi của chúng bị **mất**. Theo tài liệu Spring Data, `flushAutomatically = true` ghi các thay đổi đó trước. Dùng cả hai khi không chắc.

---

## 4.7 Câu hỏi ôn tập

1. `Page` sinh mấy câu SQL? Khi nào không có câu đếm?
2. `Slice` biết còn trang sau bằng cách nào?
3. So sánh `Page`, `Slice` và `List` với `Pageable`.
4. `Sort.by("nme")` lỗi lúc nào? Có gây SQL injection không?
5. Quên `@Modifying` thì sao? Câu `update` hàng loạt có tăng `version` không?
6. Vì sao đọc lại sau cập nhật hàng loạt vẫn thấy giá cũ? `clearAutomatically` sửa thế nào và mất gì?
