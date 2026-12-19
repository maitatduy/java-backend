# 2. Commit, rollback và savepoint

## Mục lục

1. [Khuôn mẫu giao dịch](#21-khuôn-mẫu-giao-dịch)
2. [Kết quả khi có và không có lỗi](#22-kết-quả-khi-có-và-không-có-lỗi)
3. [Ràng buộc làm giao dịch thất bại](#23-ràng-buộc-làm-giao-dịch-thất-bại)
4. [Đóng kết nối khi chưa commit](#24-đóng-kết-nối-khi-chưa-commit)
5. [Savepoint](#25-savepoint)
6. [Câu hỏi ôn tập](#26-câu-hỏi-ôn-tập)

---

## 2.1 Khuôn mẫu giao dịch

```java
try (Connection c = ds.getConnection()) {
    c.setAutoCommit(false);              // 1. bắt đầu giao dịch
    try {
        transfer(c, "A", "B", 300);      // 2. mọi câu lệnh dùng CÙNG kết nối c
        c.commit();                      // 3. thành công: commit
    } catch (Exception e) {
        c.rollback();                    // 4. bất kỳ lỗi nào: rollback
        throw e;
    }
}
```

| Điểm cần nhớ | Lý do |
|---|---|
| Tắt autocommit trước câu lệnh đầu tiên | Bật thì mỗi câu tự commit |
| Mọi câu lệnh dùng cùng một `Connection` | Giao dịch gắn với kết nối, phần 06 đo hậu quả khi dùng nhiều kết nối |
| `catch (Exception e)`, không chỉ `SQLException` | Lỗi logic như `IllegalStateException` cũng phải rollback |
| Ném lại exception sau rollback | Nơi gọi cần biết thao tác thất bại |

---

## 2.2 Kết quả khi có và không có lỗi

Kết quả thật với cùng hàm `transfer` ở ghi chú 1, ban đầu A=1000 và B=500:

```text
transaction + crash + rollback: A=1000 B=500
transaction ok + commit: A=700 B=800
```

Có lỗi giữa chừng: rollback đưa cả hai tài khoản về như cũ. Không lỗi: cả hai thay đổi có hiệu lực cùng lúc. Tổng tiền luôn là 1500.

---

## 2.3 Ràng buộc làm giao dịch thất bại

Bảng có `CHECK (balance >= 0)`. Chuyển 5000 từ B, đang có 800:

```text
CHECK violated: SQLState=23513, after rollback: A=700 B=800
```

Cơ sở dữ liệu từ chối câu `UPDATE` làm số dư âm. Giao dịch rollback, dữ liệu giữ nguyên trạng thái của lần commit trước. Ràng buộc trong bảng là lớp bảo vệ cuối cùng, kể cả khi code Java quên kiểm tra số dư.

---

## 2.4 Đóng kết nối khi chưa commit

Tắt autocommit, chạy `UPDATE`, rồi đóng kết nối mà không commit hay rollback. Kết quả thật khi mở kết nối mới để xem:

```text
closed with uncommitted update (autoCommit=false), new connection sees: A=1000 B=500
```

H2 bỏ thay đổi chưa commit. Hành vi này không giống nhau giữa mọi cơ sở dữ liệu và driver, nên luôn kết thúc giao dịch bằng `commit` hoặc `rollback` tường minh.

---

## 2.5 Savepoint

Savepoint là điểm đánh dấu bên trong giao dịch. `rollback(savepoint)` chỉ hủy phần sau điểm đó:

```java
t.executeUpdate("UPDATE account SET balance = balance - 100 WHERE id = 'A'");  // phí
Savepoint sp = c.setSavepoint("afterFee");
t.executeUpdate("UPDATE account SET balance = balance - 900 WHERE id = 'A'");
c.rollback(sp);      // hủy lệnh trừ 900, giữ lệnh trừ 100
c.commit();
```

Kết quả thật, ban đầu A=1000:

```text
savepoint: kept fee, undid second update: A=900 B=500
```

Savepoint hữu ích khi xử lý danh sách dài: một mục lỗi thì bỏ qua mục đó mà không mất các mục trước. Sau `rollback(sp)` vẫn phải `commit` để lưu phần còn lại.

---

## 2.6 Câu hỏi ôn tập

1. Viết khuôn mẫu giao dịch JDBC đầy đủ.
2. Vì sao nên `catch (Exception e)` thay vì chỉ `SQLException`?
3. Vì sao mọi câu lệnh trong giao dịch phải dùng cùng một `Connection`?
4. Vi phạm `CHECK` trong giao dịch thì dữ liệu ra sao sau rollback?
5. Đóng kết nối khi chưa commit thì H2 làm gì? Có nên dựa vào hành vi này?
6. Savepoint dùng khi nào? Sau `rollback(sp)` cần làm gì?
