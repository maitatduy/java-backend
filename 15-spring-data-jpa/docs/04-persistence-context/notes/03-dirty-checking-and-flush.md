# 3. Dirty checking và flush

## Mục lục

1. [Dirty checking là gì](#31-dirty-checking-là-gì)
2. [Khi nào không có update](#32-khi-nào-không-có-update)
3. [Flush là gì](#33-flush-là-gì)
4. [Tự flush trước truy vấn JPQL](#34-tự-flush-trước-truy-vấn-jpql)
5. [JdbcClient không thấy thay đổi chưa flush](#35-jdbcclient-không-thấy-thay-đổi-chưa-flush)
6. [readOnly và rollback](#36-readonly-và-rollback)
7. [Câu hỏi ôn tập](#37-câu-hỏi-ôn-tập)

---

## 3.1 Dirty checking là gì

Khi một entity được nạp vào persistence context, theo tài liệu Hibernate, Hibernate lưu một bản chụp các giá trị ban đầu. Lúc flush, nó so sánh từng entity được quản lý với bản chụp. Entity nào khác thì sinh câu `update`.

Bạn không gọi `save`, không gọi `update`. Chỉ cần sửa trường của một đối tượng được quản lý.

---

## 3.2 Khi nào không có update

Ba thí nghiệm, mỗi cái trong một giao dịch riêng. Kết quả thật:

| Thao tác | SQL |
|---|---|
| Chỉ đọc sản phẩm 1 | Chỉ `select` |
| `p.setStock(p.getStock())`, gán lại giá trị cũ | Chỉ `select` |
| Tăng `stock` thêm 5 rồi đặt lại giá trị cũ | Chỉ `select` |

Dirty checking so **giá trị**, không đếm số lần gọi setter. Thay đổi rồi trả lại như cũ thì coi như không thay đổi.

---

## 3.3 Flush là gì

Flush là lúc Hibernate **gửi** các câu SQL đang chờ xuống CSDL. Flush khác commit:

| | Flush | Commit |
|---|---|---|
| Làm gì | Gửi `insert`, `update`, `delete` | Kết thúc giao dịch, thay đổi trở nên vĩnh viễn |
| Rollback được không | Được, nếu giao dịch chưa commit | Không |

Theo tài liệu Hibernate, với chế độ mặc định `AUTO`, flush xảy ra:

- Trước khi commit.
- Trước một truy vấn JPQL hoặc HQL có thể bị ảnh hưởng bởi thay đổi đang chờ.
- Khi bạn gọi `entityManager.flush()` hoặc `repository.flush()`, `saveAndFlush`.

---

## 3.4 Tự flush trước truy vấn JPQL

```java
Product p = products.findById(1L).orElseThrow();
p.setStock(0);
long n = products.count();
```

Kết quả thật, theo thứ tự:

```text
select ... from products p1_0 where p1_0.id=?
update products set category_id=?,name=?,price=?,stock=?,version=? where id=? and version=?
select count(*) from products p1_0
```

Câu `update` chạy **trước** `count`, dù bạn chưa commit. Hibernate flush để truy vấn thấy dữ liệu mới nhất. Nếu sau đó giao dịch rollback, câu `update` vẫn bị hủy.

---

## 3.5 JdbcClient không thấy thay đổi chưa flush

Cùng giao dịch, sửa bằng entity rồi đọc bằng `JdbcClient`:

```java
Product p = products.findById(2L).orElseThrow();
p.setStock(0);
db.sql("select stock from products where id = 2").query(Long.class).single();
```

Kết quả thật:

```text
jdbc sees stock=25
update products set ... where id=? and version=?     chạy lúc commit, sau câu JdbcClient
```

`JdbcClient` đi thẳng qua JDBC, Hibernate không biết có truy vấn đó nên không flush. Kết nối và giao dịch là một, nhưng thay đổi vẫn nằm trong bộ nhớ.

Gọi `em.flush()` trước, kết quả thật: `jdbc sees stock=0`.

Quy tắc: trộn JPA với `JdbcClient`, `JdbcTemplate` hoặc native query trong một giao dịch thì `flush()` trước khi đọc bằng SQL thuần.

---

## 3.6 readOnly và rollback

Sửa giá trong một giao dịch `readOnly = true`, kết quả thật:

```text
select ... from products ...    không có update
giá sau đó : 450000.00, không đổi
```

Theo tài liệu Spring, với giao dịch chỉ đọc Spring đặt chế độ flush của Hibernate là `MANUAL`, nên không có flush nào. Theo tài liệu Hibernate, ở chế độ này Hibernate cũng có thể bỏ việc giữ bản chụp, tiết kiệm bộ nhớ. Thay đổi bị bỏ **im lặng**, không có lỗi.

Sửa giá rồi ném ngoại lệ, giao dịch rollback. Kết quả thật: giá vẫn là `450000.00`, không có câu `update` nào được gửi.

Đặt `@Transactional(readOnly = true)` cho các method service chỉ đọc. Đừng dựa vào nó để chặn ghi: đó là tối ưu, không phải cơ chế bảo vệ.

---

## 3.7 Câu hỏi ôn tập

1. Dirty checking hoạt động thế nào? Cần gì để nó chạy?
2. Tăng rồi trả lại giá trị cũ thì có `update` không? Vì sao?
3. Flush khác commit thế nào? Kể các thời điểm flush trong chế độ `AUTO`.
4. Vì sao câu `update` chạy trước `select count(*)`?
5. Vì sao `JdbcClient` không thấy thay đổi chưa flush? Sửa thế nào?
6. Sửa entity trong giao dịch `readOnly` thì sao?
