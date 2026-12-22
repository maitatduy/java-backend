# 3. Khóa lạc quan

## Mục lục

1. [Mất cập nhật](#31-mất-cập-nhật)
2. [Cột version](#32-cột-version)
3. [Thí nghiệm hai người cùng sửa](#33-thí-nghiệm-hai-người-cùng-sửa)
4. [Báo cho người dùng](#34-báo-cho-người-dùng)
5. [Thử lại](#35-thử-lại)
6. [Khóa bi quan](#36-khóa-bi-quan)
7. [Câu hỏi ôn tập](#37-câu-hỏi-ôn-tập)

---

## 3.1 Mất cập nhật

Hai nhân viên cùng mở trang sửa sản phẩm `Bàn phím`, giá 450 000.

```text
A đọc: giá 450 000          B đọc: giá 450 000
A sửa thành 460 000, lưu
                            B sửa thành 300 000, lưu
```

Câu lệnh của B là `update products set price = 300000 where id = 1`. Kết quả thật: `1` dòng bị ảnh hưởng, giá trị của A bị ghi đè mà không ai biết. Đây là hiện tượng **mất cập nhật**.

Giao dịch không giải quyết được: hai lần lưu là hai yêu cầu HTTP khác nhau, cách nhau vài phút. Không thể giữ một giao dịch mở trong lúc người dùng suy nghĩ.

---

## 3.2 Cột version

Thêm một cột đếm số lần sửa. Mỗi câu `UPDATE` vừa tăng nó, vừa kiểm tra nó chưa đổi kể từ lúc đọc:

```sql
update products
   set price = :price, version = version + 1
 where id = :id and version = :version
```

- Còn đúng phiên bản đã đọc: sửa 1 dòng, phiên bản tăng.
- Người khác đã sửa trước: phiên bản không khớp, sửa **0 dòng**.

Gọi là **lạc quan** vì không khóa gì khi đọc, chỉ phát hiện xung đột lúc ghi. Phù hợp khi xung đột hiếm.

Cột `version` có thể thay bằng cột `updated_at`, nhưng hai lần sửa trong cùng một tích tắc có thể cho cùng thời điểm. Số nguyên an toàn hơn.

---

## 3.3 Thí nghiệm hai người cùng sửa

```java
Product a = findById(1);   // A đọc
Product b = findById(1);   // B đọc
update(a, 460000);         // A lưu
update(b, 300000);         // B lưu
```

Kết quả thật:

```text
A đọc       : Product[id=1, name=Bàn phím, price=450000.00, version=0]
B đọc       : Product[id=1, name=Bàn phím, price=450000.00, version=0]
A sửa       : 1 dòng
B sửa       : 0 dòng
sau cùng    : Product[id=1, name=Bàn phím, price=460000.00, version=1]
```

Thay đổi của A được giữ, B bị từ chối. Repository biến `0 dòng` thành `OptimisticLockingFailureException`, ghi chú 2 mục 2.4.

---

## 3.4 Báo cho người dùng

Phiên bản phải đi cùng dữ liệu tới tận giao diện và quay về:

```text
GET  /products/1        -> { "id": 1, "price": 450000, "version": 0 }
PUT  /products/1        <- { "price": 300000, "version": 0 }
                        -> 409 Conflict: sản phẩm đã bị người khác sửa
```

Ở tầng web, một `@ExceptionHandler` cho `OptimisticLockingFailureException` trả `409 Conflict`, module Spring Boot REST API phần 04. Giao diện tải lại dữ liệu mới và để người dùng quyết định.

HTTP có sẵn cơ chế tương tự: `ETag` và `If-Match`, theo tài liệu RFC 9110. Giá trị `ETag` có thể chính là `version`.

---

## 3.5 Thử lại

Khi không có người dùng ở giữa, ví dụ trừ tồn kho hay cộng điểm, có thể đọc lại và thử lại:

```java
public void addPoints(long id, int points) {
    for (int attempt = 1; ; attempt++) {
        try {
            tx.executeWithoutResult(s -> {
                Customer c = repo.findById(id).orElseThrow();
                repo.updatePoints(c, c.points() + points);   // ném khi 0 dòng
            });
            return;
        } catch (OptimisticLockingFailureException e) {
            if (attempt == 3) throw e;
        }
    }
}
```

- Mỗi lần thử là **một giao dịch mới**. Thử lại bên trong giao dịch cũ không đọc được giá trị mới ở một số mức isolation, và giao dịch có thể đã bị đánh dấu rollback.
- Giới hạn số lần thử.
- Chỉ thử lại lỗi transient, ghi chú 1 mục 1.4.

Với phép cộng đơn giản, một câu `update ... set points = points + :n` không cần phiên bản hay thử lại. Khóa lạc quan dành cho trường hợp giá trị mới phụ thuộc logic Java trên giá trị cũ.

---

## 3.6 Khóa bi quan

Ngược lại, **khóa bi quan** khóa dòng ngay khi đọc:

```sql
select id, stock from products where id = :id for update
```

Phiên khác muốn đọc `for update` hoặc sửa dòng đó phải chờ tới khi giao dịch đầu kết thúc, theo tài liệu PostgreSQL và H2.

| | Lạc quan | Bi quan |
|---|---|---|
| Khóa khi đọc | Không | Có |
| Phát hiện xung đột | Lúc ghi, 0 dòng | Không có xung đột, phải chờ |
| Hợp với | Xung đột hiếm, sửa qua giao diện | Xung đột thường xuyên, giao dịch ngắn |
| Rủi ro | Phải thử lại hoặc báo người dùng | Chờ lâu, deadlock |
| Lỗi Spring | `OptimisticLockingFailureException` | `CannotAcquireLockException`, `PessimisticLockingFailureException` |

---

## 3.7 Câu hỏi ôn tập

1. Mô tả hiện tượng mất cập nhật bằng ví dụ hai nhân viên. Vì sao giao dịch không giải quyết được?
2. Viết câu `UPDATE` có kiểm tra phiên bản. Khi nào nó sửa 0 dòng?
3. Kể lại kết quả thí nghiệm A và B.
4. Phiên bản đi qua REST API thế nào? Trả mã HTTP nào khi xung đột?
5. Vì sao mỗi lần thử lại phải là một giao dịch mới?
6. So sánh khóa lạc quan và khóa bi quan.
