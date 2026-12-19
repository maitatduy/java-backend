# 4. Chương trình JDBC đầu tiên

## Mục lục

1. [Toàn bộ chương trình](#41-toàn-bộ-chương-trình)
2. [Từng bước](#42-từng-bước)
3. [Đóng tài nguyên bằng try-with-resources](#43-đóng-tài-nguyên-bằng-try-with-resources)
4. [Đọc lỗi SQLException](#44-đọc-lỗi-sqlexception)
5. [Câu hỏi ôn tập](#45-câu-hỏi-ôn-tập)

---

## 4.1 Toàn bộ chương trình

```java
import java.sql.*;

public class FirstQuery {
    public static void main(String[] args) throws SQLException {
        String url = "jdbc:h2:mem:shop";
        try (Connection conn = DriverManager.getConnection(url, "sa", "");
             Statement st = conn.createStatement()) {
            st.execute("CREATE TABLE product (id INT PRIMARY KEY, name VARCHAR(100), price DECIMAL(10,2))");
            int n = st.executeUpdate("INSERT INTO product VALUES (1, 'Keyboard', 450000), (2, 'Mouse', 180000), (3, 'Monitor', 3200000)");
            System.out.println("inserted rows: " + n);
            try (ResultSet rs = st.executeQuery("SELECT id, name, price FROM product ORDER BY price")) {
                while (rs.next())
                    System.out.println(rs.getInt("id") + " | " + rs.getString("name") + " | " + rs.getBigDecimal("price"));
            }
        }
    }
}
```

Kết quả thật:

```text
inserted rows: 3
2 | Mouse | 180000.00
1 | Keyboard | 450000.00
3 | Monitor | 3200000.00
```

---

## 4.2 Từng bước

| Bước | Code | Ghi chú |
|---|---|---|
| 1. Kết nối | `DriverManager.getConnection(url, user, pass)` | Driver được chọn theo URL |
| 2. Tạo statement | `conn.createStatement()` | Phần 02 thay bằng `PreparedStatement` |
| 3. Tạo bảng | `st.execute(...)` | Câu lệnh DDL |
| 4. Thêm dữ liệu | `st.executeUpdate(...)` | Trả về số dòng bị ảnh hưởng: 3 |
| 5. Truy vấn | `st.executeQuery(...)` | Trả về `ResultSet` |
| 6. Duyệt kết quả | `while (rs.next())` | `next()` chuyển sang dòng kế, hết dòng thì trả `false` |
| 7. Đọc cột | `rs.getInt("id")`, `rs.getBigDecimal("price")` | Chọn getter đúng kiểu, phần 01 |
| 8. Đóng | Cuối khối try | Theo thứ tự ngược: `ResultSet`, `Statement`, `Connection` |

`ResultSet` ban đầu đứng **trước** dòng đầu tiên, nên phải gọi `next()` trước khi đọc. Cột tiền dùng `DECIMAL` và `getBigDecimal`, không dùng `double`, phần 06 giải thích.

---

## 4.3 Đóng tài nguyên bằng try-with-resources

Cả ba interface đều cài `AutoCloseable`. Khai báo trong ngoặc của `try` thì Java tự đóng khi ra khỏi khối, kể cả khi có exception, theo thứ tự ngược với lúc mở.

Không đóng `Connection` là lỗi nghiêm trọng nhất: mỗi kết nối giữ một phiên ở cơ sở dữ liệu, và với connection pool, kết nối không trả lại sẽ làm ứng dụng treo. Phần 05 đo thật hiện tượng này.

```java
// SAI: exception ở executeQuery thì conn không bao giờ được đóng
Connection conn = DriverManager.getConnection(url, "sa", "");
Statement st = conn.createStatement();
ResultSet rs = st.executeQuery("SELECT ...");
conn.close();
```

---

## 4.4 Đọc lỗi SQLException

Kết quả thật khi gõ sai `SELECT` thành `SELEC`:

```text
bad SQL: JdbcSQLSyntaxErrorException SQLState=42001 errorCode=42001
```

| Thông tin | Ý nghĩa |
|---|---|
| Class con | Driver ném class con theo loại lỗi, ở đây là lỗi cú pháp |
| `getSQLState()` | Mã 5 ký tự theo chuẩn SQL. Hai ký tự đầu là nhóm: `42` cú pháp, `23` vi phạm ràng buộc, `08` kết nối |
| `getErrorCode()` | Mã riêng của từng nhà cung cấp |
| `getMessage()` | Mô tả, thường kèm câu SQL lỗi |

Code xử lý lỗi nên dựa vào nhóm SQLState thay vì so sánh chuỗi thông báo. Phần 01 và 06 dùng `23505`, trùng khóa, để báo lỗi thân thiện hơn.

---

## 4.5 Câu hỏi ôn tập

1. Kể tám bước của chương trình JDBC đầu tiên.
2. `executeUpdate` trả về gì?
3. Vì sao phải gọi `rs.next()` trước khi đọc cột?
4. try-with-resources đóng tài nguyên theo thứ tự nào? Có đóng khi có exception không?
5. Đoạn code ở mục 4.3 sai ở đâu?
6. SQLState là gì? Nhóm `23` và `42` nghĩa là gì?
