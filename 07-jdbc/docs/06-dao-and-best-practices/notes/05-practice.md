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

Đặt code của phần này trong package `com.backend.jdbc.dao`:

```text
src/main/java/com/backend/jdbc/
├── introduction/
├── statement/
├── prepared/
├── transaction/
├── performance/
├── pool/
└── dao/
    ├── theory/
    │   ├── DaoDemo.java
    │   └── TxScope.java
    └── exercises/
        ├── Ex01CustomerDao.java
        ├── Ex02JdbcHelper.java
        ├── Ex03ExceptionTranslator.java
        ├── Ex04OrderService.java
        ├── Ex05TxTemplate.java
        ├── Ex06MoneyReport.java
        ├── Ex07EventTimes.java
        ├── Ex08EnumColumns.java
        ├── Ex09MiniShop.java
        └── Ex10FindBug.java
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `DaoDemo.java` | Ghi chú 1, 2, 3, 4 | `ProductDao` và `JdbcProductDao`, `RowMapper`, hàm `query` tổng quát, `DuplicateKeyException`, `double` và `BigDecimal`, `TIMESTAMP` và `WITH TIME ZONE` |
| `TxScope.java` | Ghi chú 3 | Hai thao tác trên hai kết nối riêng và trên cùng một kết nối |

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| SQL giống nhau lặp ở nhiều nơi | Không có DAO | Gom vào DAO |
| Đổi tên cột phải sửa nhiều chỗ | Đọc `ResultSet` ở từng method | Một `RowMapper` |
| `throws SQLException` lan khắp tầng nghiệp vụ | Không chuyển exception | `translate` thành exception không kiểm tra |
| Mất chi tiết lỗi trong log | Bọc exception mà bỏ `cause` | Truyền `SQLException` làm `cause` |
| Dữ liệu nửa vời khi đặt hàng | Mỗi thao tác DAO một kết nối riêng | Cùng một `Connection`, hoặc `@Transactional` |
| Tiền lệch vài đồng | `double` | `DECIMAL` và `BigDecimal` |
| Giờ lệch 7 tiếng | `TIMESTAMP` không múi giờ, máy chủ khác múi giờ | `WITH TIME ZONE` hoặc quy ước UTC |
| Trạng thái sai sau khi thêm giá trị enum | Lưu số thứ tự enum | Lưu tên enum |
| Không phân biệt "không tìm thấy" | Trả `null` | `Optional` hoặc `boolean` |

---

## 5.4 Thử nhanh với dòng lệnh

```text
java -cp h2-2.4.240.jar DaoDemo.java
java -cp h2-2.4.240.jar TxScope.java
```

---

## 5.5 Bài tập

1. **CustomerDao**: viết `CustomerDao` với `insert`, `findById`, `findByEmail`, `update`, `delete`, dùng `record Customer`.

2. **JdbcHelper**: tách hàm `query`, `queryOne` trả `Optional`, `update` trả số dòng, `insertReturningId` thành class dùng chung cho mọi DAO.

3. **Bộ chuyển exception**: phân loại các lỗi vi phạm ràng buộc của H2 thành exception riêng: `23505` trùng khóa, `23502` thiếu giá trị, `23513` vi phạm `CHECK`, `23506` thêm dòng con trỏ tới dòng cha không tồn tại, `23503` xóa dòng cha còn dòng con. Viết test gây ra từng lỗi.

4. **OrderService**: đặt hàng dùng `ProductDao` và `OrderDao` trong một giao dịch, các method DAO nhận `Connection` làm tham số.

5. **TxTemplate**: viết `<T> T inTransaction(Function<Connection, T> work)` tự commit, rollback, trả kết nối. Viết lại bài 4 bằng nó.

6. **Báo cáo tiền**: thêm 1000 giao dịch 0,1 và 0,2 vào cột `DOUBLE` và `DECIMAL`, in tổng của cả hai, tính lại trong Java bằng `double` và `BigDecimal`.

7. **Thời điểm sự kiện**: lưu thời điểm tạo đơn bằng `OffsetDateTime`, in lại theo giờ Việt Nam và giờ UTC.

8. **Cột enum**: thêm giá trị `ON_SALE` vào giữa enum `Status`. Chứng minh lưu bằng tên vẫn đúng, lưu bằng số thứ tự thì sai.

9. **Cửa hàng mini**: ghép các phần của module: pool HikariCP, DAO cho sản phẩm, khách hàng, đơn hàng, đặt hàng trong giao dịch với `UPDATE` nguyên tử, danh sách đơn hàng không bị N+1.

10. **Tìm bug**: DAO sau có năm vấn đề. Tìm và sửa:

```java
public class OrderDao {
    private final Connection connection;
    public OrderDao(Connection connection) { this.connection = connection; }

    public Order findById(long id) throws SQLException {
        Statement st = connection.createStatement();
        ResultSet rs = st.executeQuery("SELECT * FROM orders WHERE id = " + id);
        if (!rs.next()) return null;
        return new Order(rs.getLong(1), rs.getDouble("total"), Status.values()[rs.getInt("status")]);
    }

    public void insert(Order o) {
        try {
            PreparedStatement ps = connection.prepareStatement("INSERT INTO orders (total, status) VALUES (?, ?)");
            ps.setDouble(1, o.total()); ps.setInt(2, o.status().ordinal());
            ps.executeUpdate();
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }
}
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Mẫu DAO, interface và cài đặt, nhận `DataSource`, `Optional`, không giữ `Connection` trong field.
- `RowMapper`, hàm truy vấn tổng quát với `setObject`, lưu enum bằng tên, lấy id tự sinh.
- Chuyển `SQLException` theo SQLState, giữ `cause`, giao dịch qua nhiều DAO cần cùng một kết nối.
- `BigDecimal` cho tiền, `LocalDate` và `OffsetDateTime`, múi giờ, bảy câu cần nhớ của module.
