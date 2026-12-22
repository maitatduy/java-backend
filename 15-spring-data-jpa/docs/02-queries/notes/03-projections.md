# 3. Projection

## Mục lục

1. [Vì sao cần projection](#31-vì-sao-cần-projection)
2. [Interface projection](#32-interface-projection)
3. [Record projection](#33-record-projection)
4. [Projection trong @Query](#34-projection-trong-query)
5. [Projection mở đọc mọi cột](#35-projection-mở-đọc-mọi-cột)
6. [Kiểu trả về động](#36-kiểu-trả-về-động)
7. [Câu hỏi ôn tập](#37-câu-hỏi-ôn-tập)

---

## 3.1 Vì sao cần projection

Trả entity nghĩa là đọc **mọi cột**, và Hibernate theo dõi mọi đối tượng đó để phát hiện thay đổi, phần 04. Một trang danh sách chỉ hiển thị tên và giá thì phần lớn công việc đó là thừa.

Projection trả về một kiểu nhỏ hơn, chỉ chứa những gì cần. Kết quả thật cho thấy câu SQL cũng nhỏ đi.

---

## 3.2 Interface projection

```java
interface NameAndPrice {
    String getName();
    BigDecimal getPrice();
}

List<NameAndPrice> findByStockGreaterThan(int stock);
```

Kết quả thật:

```text
[Bàn phím=450000.00 $Proxy147, Chuột=200000.00 $Proxy147]
select p1_0.name,p1_0.price from products p1_0 where p1_0.stock>?
```

- Chỉ hai cột được `select`.
- Đối tượng trả về là một proxy JDK do Spring Data sinh, cài đặt interface của bạn.
- Getter phải trùng tên thuộc tính của entity.

---

## 3.3 Record projection

```java
record NamePrice(String name, BigDecimal price) {}

List<NamePrice> findByCategoryId(Long categoryId);
```

Kết quả thật:

```text
[NamePrice[name=Bàn phím, price=450000.00], NamePrice[name=Chuột, price=200000.00]]
select p1_0.name,p1_0.price from products p1_0 left join categories c1_0 on ... where c1_0.id=?
```

Record là kiểu Java thật, không phải proxy: có `equals`, `toString`, dùng thẳng làm DTO trả về API. Tên tham số của constructor phải trùng tên thuộc tính.

| | Interface | Record |
|---|---|---|
| Đối tượng | Proxy | Đối tượng thật |
| `equals`, `toString` | Của proxy | Của record |
| Lồng projection theo quan hệ | Được, theo tài liệu | Không trực tiếp |
| Dùng làm DTO cho API | Được, nhưng là proxy | Tự nhiên hơn |

---

## 3.4 Projection trong @Query

Hai cách viết truyền thống:

```java
// 1. Bí danh trùng tên thành phần của record
@Query("select p.name as name, p.price as price from Product p where p.price < :max")
List<NamePrice> cheaperThan(@Param("max") BigDecimal max);

// 2. Constructor expression của JPQL
@Query("select new com.backend.springdatajpa.queries.ProductQueries$NamePrice(p.name, p.price) "
     + "from Product p where p.stock < :s")
List<NamePrice> lowStock(@Param("s") int s);
```

```text
cheaperThan(1000000) -> [NamePrice[name=Bàn phím, ...], NamePrice[name=Chuột, ...]]
                        select p1_0.name,p1_0.price from products p1_0 where p1_0.price<?
lowStock(20)         -> [NamePrice[name=Bàn phím, ...], NamePrice[name=Màn hình, ...]]
                        select p1_0.name,p1_0.price from products p1_0 where p1_0.stock<?
```

Constructor expression là cú pháp chuẩn của JPA, nhưng phải viết tên lớp đầy đủ, với lớp lồng thì có dấu `$`. Cách dùng bí danh ngắn hơn. Cách thứ ba, có từ Spring Data JPA 3.5: viết `select p` như bình thường, khai báo kiểu trả về là record. Kết quả thật:

```java
@Query("select p from Product p where p.stock > :s")
List<NamePrice> rewritten(@Param("s") int s);
```

```text
[NamePrice[name=Bàn phím, ...], NamePrice[name=Chuột, ...], NamePrice[name=Màn hình, ...]]
select p1_0.name,p1_0.price from products p1_0 where p1_0.stock>?
```

Spring Data tự viết lại truy vấn thành constructor expression, chỉ `select` hai cột. Ba cách viết, kết quả thật đều chỉ đọc hai cột.

---

## 3.5 Projection mở đọc mọi cột

```java
interface Open {
    @Value("#{target.name + ' - ' + target.price}")
    String getLabel();
}

List<Open> findByIdIn(List<Long> ids);
```

Kết quả thật:

```text
[Bàn phím - 450000.00, Chuột - 200000.00]
select p1_0.id,p1_0.category_id,p1_0.name,p1_0.price,p1_0.stock,p1_0.version
  from products p1_0 where p1_0.id in (?,?)
```

Biểu thức SpEL có thể đọc bất kỳ thuộc tính nào của `target`, nên Spring Data không biết cần cột nào và đọc **toàn bộ entity**. Projection mở tiện nhưng mất lợi ích về hiệu năng. Tính chuỗi hiển thị trong một method `default` của interface, hoặc trong record, thì tốt hơn.

---

## 3.6 Kiểu trả về động

```java
<T> List<T> findByPriceGreaterThan(BigDecimal p, Class<T> type);
```

Kết quả thật, cùng một method:

```text
findByPriceGreaterThan(300000, NamePrice.class)
  -> select p1_0.name,p1_0.price from products p1_0 where p1_0.price>?
findByPriceGreaterThan(300000, Product.class)
  -> select p1_0.id,p1_0.category_id,p1_0.name,p1_0.price,p1_0.stock,p1_0.version ...
```

Người gọi chọn kiểu, Spring Data chọn cột. Tránh phải khai báo nhiều method giống nhau chỉ khác kiểu trả về.

---

## 3.7 Câu hỏi ôn tập

1. Vì sao trả entity cho một trang danh sách là lãng phí?
2. Interface projection sinh câu SQL thế nào? Đối tượng trả về là gì?
3. So sánh interface projection và record projection.
4. Hai cách dùng record trong `@Query`. Cách nào ngắn hơn?
5. Vì sao projection mở đọc mọi cột?
6. Kiểu trả về động giải quyết vấn đề gì?
