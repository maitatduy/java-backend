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

Đặt code của phần này trong package `com.backend.jdbc.statement`:

```text
src/main/java/com/backend/jdbc/
├── introduction/
└── statement/
    ├── theory/
    │   ├── StatementDemo.java
    │   └── NullDemo.java
    └── exercises/
        ├── Ex01ExecuteResults.java
        ├── Ex02TablePrinter.java
        ├── Ex03FindById.java
        ├── Ex04NullablePoints.java
        ├── Ex05DateColumns.java
        ├── Ex06CsvExport.java
        ├── Ex07ConstraintErrors.java
        ├── Ex08Report.java
        ├── Ex09SafeUpdate.java
        └── Ex10FindBug.java
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `StatementDemo.java` | Ghi chú 1, 2, 4 | Giá trị trả về của ba method, đọc theo nhãn và chỉ số, alias, `ResultSetMetaData`, dùng lại `Statement`, lỗi trùng khóa và `NOT NULL` |
| `NullDemo.java` | Ghi chú 2 và 3 | `getInt` trả 0 với `NULL`, `wasNull`, `getObject` với `Integer.class`, lỗi sai nhãn cột |

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `No data is available` | Đọc cột khi chưa gọi `next()` hoặc đã hết dòng | `if (rs.next())` hoặc `while (rs.next())` |
| `Column "..." not found` | Sai nhãn, hoặc đã đặt alias khác | Kiểm tra `SELECT`, dùng đúng alias |
| Giá trị 0 thay vì "không có" | `getInt` với cột `NULL` | `getObject(..., Integer.class)` hoặc `wasNull` |
| Đọc nhầm cột sau khi sửa `SELECT` | Đọc theo chỉ số | Đọc theo nhãn |
| `ResultSet` đã đóng giữa vòng lặp | Dùng lại `Statement` bên trong vòng lặp | `Statement` riêng hoặc `JOIN` |
| `ResultSet` đã đóng ở nơi gọi | Trả `ResultSet` ra ngoài method | Đọc thành `List` bên trong method |
| Update không có tác dụng mà không báo lỗi | Bỏ qua số dòng trả về | Kiểm tra `executeUpdate` trả 1 |
| Số tiền mất chữ số | `getDouble` trên cột `DECIMAL` | `getBigDecimal` |

---

## 5.4 Thử nhanh với dòng lệnh

```text
java -cp h2-2.4.240.jar StatementDemo.java
java -cp h2-2.4.240.jar NullDemo.java
```

---

## 5.5 Bài tập

1. **Giá trị trả về**: chạy lần lượt `CREATE`, `INSERT` ba dòng, `UPDATE` không khớp dòng nào, `SELECT` bằng `execute`, in giá trị trả về, `getUpdateCount` và `getResultSet` của từng câu.

2. **In bảng tổng quát**: viết method `printTable(Connection c, String sql)` dùng `ResultSetMetaData` để in kết quả của câu `SELECT` bất kỳ thành bảng căn cột.

3. **Tìm theo id**: viết method trả về tên khách hàng theo id, trả `null` nếu không có. Thử với id có và không có.

4. **Điểm có thể NULL**: đọc cột `points` thành `Integer`, in "chưa có" cho `NULL` và giá trị số cho các dòng khác, kể cả 0.

5. **Cột ngày**: thêm cột `DATE` và `TIMESTAMP`, đọc thành `LocalDate` và `LocalDateTime`, tính số ngày từ lúc tạo tới hôm nay.

6. **Xuất CSV**: xuất kết quả của một câu `SELECT` ra file CSV, dòng đầu là nhãn cột, giá trị `NULL` ghi thành ô trống.

7. **Lỗi ràng buộc**: gây lỗi trùng khóa, `NOT NULL`, `CHECK`. In thông báo tiếng Việt thân thiện dựa trên SQLState.

8. **Báo cáo**: dùng `GROUP BY` và alias, in số khách hàng và tổng số dư theo trạng thái `vip`.

9. **Cập nhật an toàn**: viết method `rename(id, newName)` ném exception nếu `executeUpdate` trả về khác 1.

10. **Tìm bug**: đoạn code sau in tên và điểm của khách hàng kèm số đơn hàng. Tìm năm vấn đề:

```java
static void report(Connection c) throws SQLException {
    Statement st = c.createStatement();
    ResultSet rs = st.executeQuery("SELECT * FROM customer");
    while (rs.next()) {
        String name = rs.getString(1);
        int points = rs.getInt("points");
        ResultSet orders = st.executeQuery("SELECT COUNT(*) FROM orders WHERE customer_id = " + rs.getInt("id"));
        orders.next();
        System.out.println(name + " " + (points == 0 ? "chưa có điểm" : points) + " " + orders.getInt(1));
    }
}
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Ba method thực thi, giá trị trả về, ý nghĩa của số dòng bị ảnh hưởng.
- Con trỏ `ResultSet`, đọc theo nhãn và chỉ số, alias, trường hợp không có dòng.
- `getInt` với `NULL`, `wasNull`, `getObject` với class, `java.time`, `ResultSetMetaData`.
- Vòng đời tài nguyên, dùng lại `Statement`, không trả `ResultSet` ra ngoài, SQLState nhóm `23`.
