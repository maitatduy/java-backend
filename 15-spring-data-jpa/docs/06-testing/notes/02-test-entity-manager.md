# 2. TestEntityManager và bộ đệm

## Mục lục

1. [Lưu rồi đọc lại không chạm CSDL](#21-lưu-rồi-đọc-lại-không-chạm-csdl)
2. [TestEntityManager](#22-testentitymanager)
3. [flush và clear](#23-flush-và-clear)
4. [Chuẩn bị dữ liệu](#24-chuẩn-bị-dữ-liệu)
5. [Câu hỏi ôn tập](#25-câu-hỏi-ôn-tập)

---

## 2.1 Lưu rồi đọc lại không chạm CSDL

Test kiểu phổ biến:

```java
Product p = products.save(new Product("Tai nghe", new BigDecimal("900000"), 7));
Product again = products.findById(p.getId()).orElseThrow();
assertThat(again.getName()).isEqualTo("Tai nghe");
```

Kết quả thật:

```text
same instance : true
statements    : insert into products (...) values (...)       không có select
```

`findById` trả lại **chính đối tượng** vừa lưu từ bộ đệm cấp một, phần 04 ghi chú 2. Test này không kiểm tra ánh xạ cột, không kiểm tra chuyển đổi kiểu, không kiểm tra dữ liệu thật trong bảng. Một trường quên ánh xạ vẫn có giá trị trong đối tượng Java, test vẫn xanh.

---

## 2.2 TestEntityManager

`TestEntityManager` bọc `EntityManager` với các method tiện cho test:

| Method | Làm gì |
|---|---|
| `persist(e)` | Như `em.persist` |
| `persistAndFlush(e)` | Lưu và gửi SQL ngay |
| `persistFlushFind(e)` | Lưu, flush, xóa khỏi context, đọc lại từ CSDL |
| `find(Class, id)` | Như `em.find` |
| `flush()`, `clear()` | Như `em.flush`, `em.clear` |

Kết quả thật với `persistFlushFind`:

```text
Micro
insert into products (...) values (...)
select p1_0.id,... from products p1_0 where p1_0.id=?
```

Có câu `select`: đối tượng trả về được đọc từ bảng, đúng thứ cần kiểm tra.

---

## 2.3 flush và clear

Viết tay cùng ý:

```java
Product p = products.save(...);
tem.flush();
tem.clear();
Product reloaded = products.findById(p.getId()).orElseThrow();
```

Kết quả thật:

```text
reloaded == p : false
statements    : 1, câu select
```

Quy tắc cho test repository: **ghi xong thì `flush` và `clear` trước khi đọc lại**. Có vậy test mới đi qua CSDL như ở môi trường thật.

---

## 2.4 Chuẩn bị dữ liệu

| Cách | Hợp với |
|---|---|
| `data.sql` dùng chung | Dữ liệu tham chiếu ít đổi |
| `@Sql("/orders-fixture.sql")` trên test | Dữ liệu riêng một nhóm test, theo tài liệu Spring |
| `tem.persist(...)` trong test | Dữ liệu ngay cạnh khẳng định, dễ đọc nhất |

Ưu tiên tạo dữ liệu ngay trong test. Người đọc thấy được đầu vào mà không phải mở file khác, và test không vỡ khi ai đó sửa `data.sql`.

---

## 2.5 Câu hỏi ôn tập

1. Vì sao test lưu rồi đọc lại bằng `findById` không chạm CSDL?
2. Test đó bỏ sót những lỗi nào?
3. `persistFlushFind` làm gì? Sinh những câu SQL nào?
4. Viết lại test lưu và đọc với `flush` và `clear`.
5. So sánh ba cách chuẩn bị dữ liệu.
