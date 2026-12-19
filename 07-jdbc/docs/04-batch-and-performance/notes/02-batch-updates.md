# 2. Batch

## Mục lục

1. [addBatch và executeBatch](#21-addbatch-và-executebatch)
2. [Chia lô](#22-chia-lô)
3. [Giá trị trả về](#23-giá-trị-trả-về)
4. [Khi một câu trong batch lỗi](#24-khi-một-câu-trong-batch-lỗi)
5. [Câu hỏi ôn tập](#25-câu-hỏi-ôn-tập)

---

## 2.1 addBatch và executeBatch

```java
c.setAutoCommit(false);
try (PreparedStatement ps = c.prepareStatement("INSERT INTO event VALUES (?, ?, ?)")) {
    for (int i = 0; i < n; i++) {
        ps.setInt(1, i); ps.setString(2, "view"); ps.setString(3, "payload-" + i);
        ps.addBatch();                // ghi nhớ bộ tham số, chưa gửi
    }
    ps.executeBatch();                // gửi tất cả
}
c.commit();
```

`addBatch` chỉ lưu bộ tham số hiện tại vào danh sách chờ. `executeBatch` gửi cả danh sách tới cơ sở dữ liệu.

---

## 2.2 Chia lô

Gom hàng triệu dòng vào một batch thì danh sách chờ chiếm nhiều bộ nhớ. Gửi theo lô cố định:

```java
for (int i = 0; i < n; i++) {
    bind(ps, i);
    ps.addBatch();
    if ((i + 1) % 1000 == 0) ps.executeBatch();   // gửi mỗi 1000 dòng
}
ps.executeBatch();                                // phần còn lại
```

Đừng quên lệnh `executeBatch` cuối cùng: nếu `n` không chia hết cho 1000, các dòng cuối sẽ không bao giờ được gửi. Thí nghiệm ở ghi chú 1 dùng lô 1000.

---

## 2.3 Giá trị trả về

`executeBatch` trả về mảng `int`, mỗi phần tử là số dòng bị ảnh hưởng của một câu trong batch. Kết quả thật với batch hai câu `UPDATE`, câu thứ hai trỏ tới id không tồn tại:

```text
batch UPDATE counts: [1, 0]
```

Cũng như `executeUpdate`, giá trị 0 không phải lỗi. Duyệt mảng để phát hiện dòng không được cập nhật.

---

## 2.4 Khi một câu trong batch lỗi

Batch thêm bốn dòng với id `1, 2, 2, 3`, câu thứ ba trùng khóa. Kết quả thật:

```text
BatchUpdateException SQLState=23505 updateCounts=[1, 1, -3, 1] (EXECUTE_FAILED=-3)
rows after rollback: 0
```

| Quan sát | Ý nghĩa |
|---|---|
| Ném `BatchUpdateException` | Class con của `SQLException`, có thêm `getUpdateCounts()` |
| Phần tử `-3` | `Statement.EXECUTE_FAILED`, câu lệnh ở vị trí đó lỗi |
| Câu thứ tư vẫn là `1` | H2 chạy tiếp sau câu lỗi. Chuẩn JDBC cho phép driver dừng ngay hoặc chạy tiếp, nên kiểm tra với driver bạn dùng |
| 0 dòng sau rollback | Batch nằm trong giao dịch, rollback hủy cả các câu đã thành công |

Với dữ liệu nhập từ file, thường hoặc rollback cả lô rồi báo dòng lỗi, hoặc làm sạch dữ liệu trước khi đưa vào batch.

---

## 2.5 Câu hỏi ôn tập

1. `addBatch` và `executeBatch` làm gì?
2. Vì sao nên chia lô? Lệnh nào hay bị quên ở cuối?
3. `executeBatch` trả về gì?
4. Giá trị `-3` trong mảng kết quả nghĩa là gì?
5. Khi một câu trong batch lỗi, H2 có chạy các câu sau không? Driver khác thì sao?
6. Vì sao nên đặt batch trong một giao dịch?
