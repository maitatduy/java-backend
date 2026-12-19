# 5. Thực hành

## Mục lục

1. [Cấu trúc code gợi ý](#51-cấu-trúc-code-gợi-ý)
2. [Nội dung từng file](#52-nội-dung-từng-file)
3. [Lỗi thường gặp](#53-lỗi-thường-gặp)
4. [Thử nhanh với dòng lệnh](#54-thử-nhanh-với-dòng-lệnh)
5. [Bài tập](#55-bài-tập)
6. [Tự kiểm tra](#56-tự-kiểm-tra)

---

## 5.1 Cấu trúc code gợi ý

Đặt code của phần này trong package `com.backend.jdbc.transaction`:

```text
src/main/java/com/backend/jdbc/
├── introduction/
├── statement/
├── prepared/
└── transaction/
    ├── theory/
    │   ├── TxDemo.java
    │   ├── LostUpdate.java
    │   └── Optimistic.java
    └── exercises/
        ├── Ex01SafeTransfer.java
        ├── Ex02TxTemplate.java
        ├── Ex03PlaceOrder.java
        ├── Ex04ImportWithSavepoints.java
        ├── Ex05Visibility.java
        ├── Ex06AtomicStock.java
        ├── Ex07SeatBooking.java
        ├── Ex08OptimisticProfile.java
        ├── Ex09LockTimeout.java
        └── Ex10FindBug.java
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `TxDemo.java` | Ghi chú 1, 2, 3 | Autocommit làm mất tiền, rollback, commit, vi phạm `CHECK`, savepoint, khả năng nhìn thấy giữa hai kết nối, đóng kết nối khi chưa commit |
| `LostUpdate.java` | Ghi chú 4 | Bốn luồng bán hàng với ba cách, chờ khóa và `LOCK_TIMEOUT` |
| `Optimistic.java` | Ghi chú 4 | Cột `version`, thử lại khi `executeUpdate` trả 0 |

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| Tiền bị trừ mà không được cộng | Autocommit bật, mỗi câu một giao dịch | `setAutoCommit(false)`, commit cuối |
| Lỗi logic không rollback | Chỉ `catch (SQLException e)` | `catch (Exception e)` |
| Rollback không hủy được câu lệnh | Câu lệnh chạy trên kết nối khác | Truyền cùng `Connection` cho mọi bước |
| Tồn kho sai, không có exception | Đọc rồi ghi đè giá trị tính trong Java | `UPDATE ... SET qty = qty - 1` |
| Bán quá số lượng | Thiếu điều kiện tồn kho | `WHERE qty >= ?`, kiểm tra số dòng trả về |
| Request treo rồi timeout | Giao dịch giữ khóa quá lâu | Giao dịch ngắn, không gọi API bên ngoài bên trong |
| `FOR UPDATE` không có tác dụng | Autocommit vẫn bật | Tắt autocommit |
| Dữ liệu biến mất sau khi đóng | Quên `commit` | Luôn kết thúc bằng `commit` hoặc `rollback` |

---

## 5.4 Thử nhanh với dòng lệnh

```text
java -cp h2-2.4.240.jar TxDemo.java
java -cp h2-2.4.240.jar LostUpdate.java
java -cp h2-2.4.240.jar Optimistic.java
```

Thời gian và số lần xung đột thay đổi giữa các lần chạy. Kết quả đúng hay sai của từng cách thì không đổi.

---

## 5.5 Bài tập

1. **Chuyển tiền an toàn**: viết `transfer(from, to, amount)` dùng giao dịch, ném exception nếu tài khoản không tồn tại, tức `executeUpdate` trả 0.

2. **Khuôn mẫu giao dịch**: viết `inTransaction(DataSource ds, TxWork work)` với `TxWork` là functional interface nhận `Connection`. Method tự tắt autocommit, commit, rollback khi có exception.

3. **Đặt hàng**: tạo đơn hàng, thêm các dòng chi tiết, trừ tồn kho từng sản phẩm. Một sản phẩm hết hàng thì cả đơn bị hủy.

4. **Nhập dữ liệu với savepoint**: nhập danh sách 20 khách hàng, trong đó có 3 dòng trùng email. Dùng savepoint để bỏ qua dòng lỗi, lưu 17 dòng còn lại, in danh sách dòng bị bỏ qua.

5. **Khả năng nhìn thấy**: mở hai kết nối, chứng minh thay đổi chưa commit không nhìn thấy từ kết nối kia, sau rollback cũng không.

6. **Tồn kho nguyên tử**: viết `sell(productId, qty)` trả `false` khi không đủ hàng. Chạy 8 luồng bán đồng thời, kiểm tra tồn kho không bao giờ âm.

7. **Đặt chỗ**: bảng `seat` có cột `booked_by`. Mười luồng cùng đặt một ghế. Chỉ đúng một luồng thành công, dùng `UPDATE ... WHERE booked_by IS NULL`.

8. **Hồ sơ với khóa lạc quan**: hai người cùng mở một hồ sơ, cùng sửa. Người lưu sau nhận thông báo "dữ liệu đã bị người khác thay đổi".

9. **Chờ khóa**: dùng `LOCK_TIMEOUT`, đo thời gian kết nối thứ hai chờ, bắt `SQLException` và in SQLState.

10. **Tìm bug**: đoạn code sau đặt hàng. Tìm năm vấn đề:

```java
void placeOrder(DataSource ds, long productId, int qty) throws SQLException {
    Connection c = ds.getConnection();
    int stock;
    try (PreparedStatement ps = c.prepareStatement("SELECT qty FROM stock WHERE product_id = ?")) {
        ps.setLong(1, productId);
        ResultSet rs = ps.executeQuery(); rs.next(); stock = rs.getInt(1);
    }
    if (stock < qty) throw new IllegalStateException("out of stock");
    try (PreparedStatement ps = c.prepareStatement("UPDATE stock SET qty = ? WHERE product_id = ?")) {
        ps.setInt(1, stock - qty); ps.setLong(2, productId); ps.executeUpdate();
    }
    notifyWarehouseByHttp(productId, qty);
    try (Connection other = ds.getConnection();
         PreparedStatement ps = other.prepareStatement("INSERT INTO orders (product_id, qty) VALUES (?, ?)")) {
        ps.setLong(1, productId); ps.setInt(2, qty); ps.executeUpdate();
    }
}
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Autocommit mặc định, vì sao chuyển tiền bị mất tiền, bốn tính chất ACID.
- Khuôn mẫu giao dịch, rollback khi vi phạm ràng buộc, đóng kết nối khi chưa commit, savepoint.
- Khả năng nhìn thấy thay đổi chưa commit, bốn mức cô lập, mặc định của H2.
- Mất cập nhật và ba cách sửa, chờ khóa, giữ giao dịch ngắn.
