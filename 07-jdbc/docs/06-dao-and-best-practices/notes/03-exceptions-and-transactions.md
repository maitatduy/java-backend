# 3. Exception và phạm vi giao dịch

## Mục lục

1. [Chuyển SQLException thành exception có nghĩa](#31-chuyển-sqlexception-thành-exception-có-nghĩa)
2. [Kết quả](#32-kết-quả)
3. [Giao dịch qua nhiều DAO](#33-giao-dịch-qua-nhiều-dao)
4. [Truyền cùng một Connection](#34-truyền-cùng-một-connection)
5. [Câu hỏi ôn tập](#35-câu-hỏi-ôn-tập)

---

## 3.1 Chuyển SQLException thành exception có nghĩa

`SQLException` là checked exception, buộc mọi tầng phải khai báo `throws`, và tầng nghiệp vụ phải biết về JDBC. DAO chuyển nó thành exception không kiểm tra, phân loại theo SQLState:

```java
class DataAccessException extends RuntimeException { ... }
class DuplicateKeyException extends DataAccessException { ... }

static DataAccessException translate(String op, SQLException e) {
    if ("23505".equals(e.getSQLState())) return new DuplicateKeyException(op + ": duplicate key", e);
    return new DataAccessException(op + " failed, SQLState=" + e.getSQLState(), e);
}
```

| Điểm cần nhớ | Lý do |
|---|---|
| Giữ `SQLException` gốc làm `cause` | Log vẫn có đầy đủ chi tiết để điều tra |
| Class riêng cho lỗi có thể xử lý | Tầng trên `catch (DuplicateKeyException e)` để báo "SKU đã tồn tại" |
| Phân loại theo SQLState | Không phụ thuộc thông báo lỗi của driver |

Spring làm đúng việc này ở quy mô lớn: chuyển `SQLException` của mọi driver thành một cây exception chung.

---

## 3.2 Kết quả

Thêm sản phẩm thứ hai trùng SKU `KB-01`. Kết quả thật:

```text
caught DuplicateKeyException: insert KB-01: duplicate key, cause JdbcSQLIntegrityConstraintViolationException
```

Tầng gọi bắt được lỗi nghiệp vụ rõ ràng mà không cần biết SQLState hay class của H2.

---

## 3.3 Giao dịch qua nhiều DAO

Đặt hàng gồm hai bước: trừ tồn kho, thêm đơn hàng. Nếu mỗi method DAO tự mượn kết nối riêng, mỗi bước là một giao dịch autocommit riêng. Bước hai lỗi do `CHECK (qty > 0)`. Kết quả thật, tồn kho ban đầu 10:

```text
each DAO call has its own connection, order fails: stock=7 orders=0
```

Tồn kho đã bị trừ 3 nhưng không có đơn hàng nào. Đây là lỗi ở phần 03, chỉ là giờ nó ẩn sau các lời gọi DAO trông rất gọn gàng.

---

## 3.4 Truyền cùng một Connection

Giao dịch gắn với kết nối. Muốn nhiều thao tác DAO nằm trong một giao dịch, tầng dịch vụ mở kết nối, bắt đầu giao dịch và truyền cùng kết nối đó cho từng thao tác:

```java
try (Connection c = ds.getConnection()) {
    c.setAutoCommit(false);
    try {
        addStock(c, 1, -3);
        insertOrder(c, 1, 0);
        c.commit();
    } catch (SQLException e) {
        c.rollback();
    }
}
```

Kết quả thật, tồn kho được đặt lại về 10 trước khi chạy:

```text
reset: stock=10 orders=0
same connection, one transaction, rollback: stock=10 orders=0
```

Truyền `Connection` qua tham số đúng nhưng làm chữ ký method rườm rà. Framework giải quyết bằng cách gắn kết nối của giao dịch hiện tại vào luồng đang chạy, để mọi DAO trong luồng tự dùng chung kết nối đó. Đó là việc `@Transactional` của Spring làm phía sau.

---

## 3.5 Câu hỏi ôn tập

1. Vì sao DAO nên chuyển `SQLException` thành exception không kiểm tra?
2. Vì sao phải giữ `SQLException` gốc làm `cause`?
3. Viết hàm `translate` phân loại lỗi trùng khóa.
4. Trong thí nghiệm, vì sao tồn kho bị trừ mà không có đơn hàng?
5. Làm sao để nhiều thao tác DAO nằm trong cùng một giao dịch?
6. `@Transactional` giải quyết vấn đề truyền `Connection` thế nào?
