# 4. Khóa lạc quan và bi quan

## Mục lục

1. [Mất cập nhật](#41-mất-cập-nhật)
2. [@Version](#42-version)
3. [Thí nghiệm xung đột](#43-thí-nghiệm-xung-đột)
4. [Xử lý xung đột](#44-xử-lý-xung-đột)
5. [Khóa bi quan với @Lock](#45-khóa-bi-quan-với-lock)
6. [Chọn cách nào](#46-chọn-cách-nào)
7. [Câu hỏi ôn tập](#47-câu-hỏi-ôn-tập)

---

## 4.1 Mất cập nhật

Hai người cùng mở trang sửa sản phẩm 1. Người A đổi giá thành 460 000, lưu. Người B đổi giá thành 300 000 dựa trên dữ liệu cũ, lưu. Không có khóa, thay đổi của A biến mất mà không ai biết.

Module 14 phần 05 giải quyết bằng cột `version` viết tay trong câu `update`. JPA làm việc đó bằng một annotation.

---

## 4.2 @Version

```java
@Version
private Integer version;
```

Kết quả thật, mọi câu `update` của `Product` có dạng:

```text
update products set category_id=?,name=?,price=?,stock=?,version=? where id=? and version=?
```

Hibernate tăng `version` lên 1 và chỉ cập nhật nếu `version` trong CSDL vẫn bằng giá trị lúc đọc. Bạn không bao giờ tự gán trường này.

---

## 4.3 Thí nghiệm xung đột

Hai lần đọc ngoài giao dịch, tức hai đối tượng tách rời cùng `version = 0`:

```java
Product a = products.findById(1L).orElseThrow();
Product b = products.findById(1L).orElseThrow();
a.setPrice(bd("460000")); products.save(a);
b.setPrice(bd("300000")); products.save(b);
```

Kết quả thật:

```text
select ...                       đọc a
select ...                       đọc b
select ...                       merge a
update products set ... where id=? and version=?
select ...                       merge b, thấy version trong CSDL là 1
ObjectOptimisticLockingFailureException
  gốc StaleObjectStateException: Row was updated or deleted by another transaction
      (or unsaved-value mapping was incorrect): [com.backend.springdatajpa.domain.Product#1]
version sau đó : 1
```

Lần lưu thứ hai không gửi `update` nào: khi `merge`, Hibernate đọc dòng hiện tại, thấy `version` đã là 1 trong khi `b` vẫn là 0, và dừng ngay. Giá của A được giữ.

Khi cả hai cùng nằm trong giao dịch, theo tài liệu Hibernate, xung đột được phát hiện lúc flush: câu `update ... and version=?` trả về 0 dòng và Hibernate ném cùng loại ngoại lệ.

---

## 4.4 Xử lý xung đột

`ObjectOptimisticLockingFailureException` là một `DataAccessException` của Spring, như mọi ngoại lệ ở module 14 phần 05.

| Tình huống | Cách xử lý |
|---|---|
| Người dùng sửa form | Trả HTTP 409, yêu cầu tải lại dữ liệu mới rồi sửa lại |
| Tác vụ tự động như trừ kho | Thử lại toàn bộ giao dịch, đọc lại từ đầu, giới hạn số lần |

Để API phát hiện được xung đột giữa hai yêu cầu HTTP, client phải gửi lại `version` đã đọc. Service đặt `version` đó vào entity trước khi lưu, hoặc so sánh rồi tự ném lỗi.

Không thử lại bằng cách lưu lại cùng đối tượng cũ: nó vẫn mang `version` cũ và sẽ thất bại lần nữa.

---

## 4.5 Khóa bi quan với @Lock

```java
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("select p from Product p where p.id = :id")
Optional<Product> findForUpdate(@Param("id") Long id);
```

Kết quả thật:

```text
select ... from products p1_0 where p1_0.id=? for update
```

Thí nghiệm hai luồng: luồng 1 khóa sản phẩm 2 rồi giữ 800 ms, luồng 2 khóa cùng dòng ngay sau đó. Kết quả thật:

```text
T1 done at 809, T2 got lock at 812
```

Luồng 2 bị chặn cho tới khi luồng 1 commit. Khóa được giữ đến hết giao dịch.

`@Lock` cần một giao dịch đang mở. Gọi `findForUpdate` ngoài giao dịch, kết quả thật:

```text
InvalidDataAccessApiUsageException
  gốc TransactionRequiredException: Query requires transaction be in progress,
      but no transaction is known to be in progress
```

Theo tài liệu Spring Data JPA, `@QueryHints` với `jakarta.persistence.lock.timeout` đặt thời gian chờ tối đa. Hỗ trợ khác nhau giữa các CSDL.

---

## 4.6 Chọn cách nào

| | Lạc quan `@Version` | Bi quan `@Lock` |
|---|---|---|
| Khi nào kiểm tra | Lúc ghi | Lúc đọc, chặn người khác |
| Xung đột | Ném lỗi, xử lý sau | Chờ |
| Hợp với | Xung đột hiếm, giao dịch dài, sửa qua form | Xung đột thường xuyên, giao dịch ngắn, như trừ kho hàng hot |
| Rủi ro | Phải xử lý lỗi, thử lại | Deadlock, giảm khả năng chạy song song |

Mặc định: thêm `@Version` cho mọi entity có thể bị sửa đồng thời. Chỉ dùng `@Lock` ở vài chỗ cụ thể mà đo được là xung đột nhiều. Với trừ kho đơn giản, một câu `update ... set stock = stock - ? where stock >= ?` như phần 02 thường tốt hơn cả hai.

---

## 4.7 Câu hỏi ôn tập

1. Mất cập nhật là gì? Cho ví dụ.
2. `@Version` thay đổi câu `update` thế nào?
3. Kể lại thí nghiệm xung đột. Vì sao lần lưu thứ hai không có câu `update`?
4. Xử lý `ObjectOptimisticLockingFailureException` thế nào cho form và cho tác vụ tự động?
5. `@Lock(PESSIMISTIC_WRITE)` sinh câu SQL nào? Luồng thứ hai bị gì?
6. Khi nào chọn khóa lạc quan, khi nào chọn khóa bi quan?
