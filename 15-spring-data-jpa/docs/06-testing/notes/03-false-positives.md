# 3. Test xanh nhưng sai

## Mục lục

1. [Cập nhật không bao giờ được gửi](#31-cập-nhật-không-bao-giờ-được-gửi)
2. [Flush để lộ lỗi](#32-flush-để-lộ-lỗi)
3. [IDENTITY insert ngay](#33-identity-insert-ngay)
4. [Nạp lười bị che](#34-nạp-lười-bị-che)
5. [Ngoại lệ không được dịch](#35-ngoại-lệ-không-được-dịch)
6. [Câu hỏi ôn tập](#36-câu-hỏi-ôn-tập)

---

## 3.1 Cập nhật không bao giờ được gửi

`email` của khách hàng là duy nhất. Test đổi email của khách 2 thành email của khách 1:

```java
Customer b = customers.findById(2L).orElseThrow();
b.setEmail("an@example.com");
```

Kết quả thật:

```text
passed, statements=0
```

Test xanh. Câu `update` chờ flush, nhưng test kết thúc bằng **rollback**, không có flush nào, CSDL không bao giờ nhìn thấy câu `update`. Ở môi trường thật, giao dịch commit, flush chạy, và lỗi trùng email xuất hiện.

---

## 3.2 Flush để lộ lỗi

Cùng test, thêm `tem.flush()`. Kết quả thật:

```text
ConstraintViolationException | could not execute statement [Unique index or primary key violation:
  "PUBLIC.CONSTRAINT_62 INDEX PUBLIC.CONSTRAINT_INDEX_62 ON PUBLIC.CUSTOMERS(EMAIL NULLS FIRST)
   VALUES ( /* 1 */ 'an@example.com' )"
```

Quy tắc: test nào **ghi** thì kết thúc bằng `flush`, hoặc dùng `saveAndFlush`. Đó là cách duy nhất để ràng buộc của CSDL được kiểm tra trong một test có rollback.

---

## 3.3 IDENTITY insert ngay

Thêm một khách hàng mới trùng email bằng `save`. Kết quả thật:

```text
duplicate insert identity : DataIntegrityViolationException
```

Lần này lỗi xuất hiện ngay không cần flush: khóa `IDENTITY` buộc Hibernate chạy `insert` lập tức, phần 05 ghi chú 4. Đổi sang `SEQUENCE`, câu `insert` cũng chờ flush như `update`, và test sẽ xanh sai như mục 3.1. Đừng dựa vào chi tiết này, luôn flush.

---

## 3.4 Nạp lười bị che

Đọc đơn hàng rồi đếm dòng chi tiết. Kết quả thật:

| Test | Kết quả |
|---|---|
| `@DataJpaTest` mặc định | `items=2` |
| Thêm `@Transactional(propagation = Propagation.NOT_SUPPORTED)` | `LazyInitializationException` |

Trong `@DataJpaTest`, cả method test là một giao dịch, persistence context mở suốt test, nên mọi quan hệ lười đều nạp được. Ở môi trường thật, gọi repository từ controller không có giao dịch sẽ ném `LazyInitializationException`, như phần 03 ghi chú 4.

Test cho code ở tầng trên service, như controller hay mapper DTO, nên chạy **không có** giao dịch của test để thấy đúng hành vi.

---

## 3.5 Ngoại lệ không được dịch

So sánh hai kết quả thật ở trên:

| Gây lỗi bằng | Ngoại lệ |
|---|---|
| `customers.save(...)`, repository | `DataIntegrityViolationException` của Spring |
| `tem.flush()`, `TestEntityManager` | `ConstraintViolationException` của Hibernate |

Repository Spring Data được bọc một proxy dịch ngoại lệ sang `DataAccessException`, module 14 phần 05. `TestEntityManager` thì không. Test khẳng định `assertThatThrownBy(...).isInstanceOf(DataIntegrityViolationException.class)` phải gây lỗi qua repository, ví dụ `saveAndFlush`, nếu không sẽ đỏ dù code đúng.

---

## 3.6 Câu hỏi ôn tập

1. Vì sao test đổi email trùng lại xanh? Ở môi trường thật thì sao?
2. Sửa test đó thế nào để nó đỏ đúng?
3. Vì sao thêm khách trùng email bằng `save` lỗi ngay mà không cần flush?
4. Vì sao `@DataJpaTest` che `LazyInitializationException`? Làm sao để thấy nó?
5. Gây lỗi bằng `TestEntityManager` và bằng repository cho ra ngoại lệ khác nhau thế nào?
