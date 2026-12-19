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

Thêm driver H2 vào `pom.xml` của module:

```xml
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <version>2.4.240</version>
</dependency>
```

Đặt code của phần này trong package `com.backend.jdbc.introduction`:

```text
src/main/java/com/backend/jdbc/
└── introduction/
    ├── theory/
    │   ├── FirstQuery.java
    │   └── Urls.java
    └── exercises/
        ├── Ex01PrintDriverInfo.java
        ├── Ex02CreateSchema.java
        ├── Ex03ListProducts.java
        ├── Ex04CountByCategory.java
        ├── Ex05FileDatabase.java
        ├── Ex06ConfigFromEnv.java
        ├── Ex07SqlStateReport.java
        ├── Ex08DataSourceVersion.java
        ├── Ex09TwoDatabases.java
        └── Ex10FindBug.java
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `FirstQuery.java` | Ghi chú 2 và 4 | Thông tin driver, class thật của `Connection`, tạo bảng, thêm, đọc, lỗi thiếu driver |
| `Urls.java` | Ghi chú 3 và 4 | H2 trong bộ nhớ có và không có `DB_CLOSE_DELAY`, H2 dạng file, lỗi cú pháp và SQLState |

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `No suitable driver found` | Thiếu jar driver, hoặc sai tiền tố URL | Thêm dependency, kiểm tra `jdbc:h2:` |
| `Table "PRODUCT" not found` khi test | H2 trong bộ nhớ đã bị xóa khi kết nối trước đóng | `DB_CLOSE_DELAY=-1`, hoặc dùng chung một kết nối |
| `No data is available` | Đọc cột khi chưa gọi `next()` hoặc `next()` đã trả `false` | Luôn đọc bên trong `while (rs.next())` hoặc sau `if (rs.next())` |
| `JdbcSQLSyntaxErrorException` | Câu SQL sai cú pháp | In câu SQL, chạy thử trong công cụ SQL |
| Ứng dụng chậm dần rồi treo | Không đóng `Connection` | try-with-resources |
| Mật khẩu cơ sở dữ liệu trên GitHub | Viết thẳng trong code | Biến môi trường |
| Số tiền bị lệch | Dùng `double` | `DECIMAL` và `BigDecimal` |
| Thư mục `data` lọt vào commit | Quên `.gitignore` | Bỏ qua file `*.mv.db` |

---

## 5.4 Thử nhanh với dòng lệnh

Không cần Maven, chạy file nguồn đơn với jar H2 trên classpath. Trên Windows dùng dấu `;` để ngăn cách classpath, trên Linux và macOS dùng `:`.

```text
java -cp h2-2.4.240.jar FirstQuery.java
java -cp h2-2.4.240.jar Urls.java
java FirstQuery.java          # không có driver: No suitable driver found
```

---

## 5.5 Bài tập

1. **In thông tin driver**: in tên, phiên bản driver, tên cơ sở dữ liệu, phiên bản JDBC, URL đang dùng.

2. **Tạo schema**: tạo ba bảng `category`, `product`, `customer` với khóa chính, `NOT NULL`, cột tiền kiểu `DECIMAL`. Chạy hai lần, lần hai xử lý thế nào để không lỗi?

3. **Liệt kê sản phẩm**: thêm 10 sản phẩm, in dạng bảng căn cột, sắp theo giá giảm dần.

4. **Đếm theo danh mục**: dùng `GROUP BY`, in tên danh mục và số sản phẩm, kể cả danh mục chưa có sản phẩm.

5. **Cơ sở dữ liệu dạng file**: chạy chương trình hai lần, lần hai in ra dữ liệu lần một đã thêm.

6. **Cấu hình từ biến môi trường**: đọc `DB_URL`, `DB_USER`, `DB_PASSWORD`, thiếu biến nào thì báo lỗi rõ ràng và dừng.

7. **Báo cáo SQLState**: cố tình gây năm lỗi khác nhau: sai cú pháp, trùng khóa chính, `NULL` vào cột `NOT NULL`, bảng không tồn tại, sai kiểu. In class, SQLState, error code của từng lỗi.

8. **DataSource**: viết lại bài 3 dùng `JdbcDataSource` thay `DriverManager`, method đọc dữ liệu nhận tham số kiểu `DataSource`.

9. **Hai cơ sở dữ liệu**: mở `jdbc:h2:mem:a` và `jdbc:h2:mem:b`, tạo cùng tên bảng ở cả hai, chứng minh dữ liệu tách biệt.

10. **Tìm bug**: đoạn code sau in danh sách sản phẩm. Tìm năm vấn đề:

```java
public class Ex10FindBug {
    public static void main(String[] args) throws Exception {
        Class.forName("org.h2.Driver");
        Connection conn = DriverManager.getConnection("jdbc:h2:mem:shop", "admin", "P@ssw0rd!");
        Statement st = conn.createStatement();
        st.execute("CREATE TABLE product (id INT PRIMARY KEY, name VARCHAR(50), price DOUBLE)");
        st.execute("INSERT INTO product VALUES (1, 'Keyboard', 450000.10)");
        ResultSet rs = st.executeQuery("SELECT * FROM product");
        System.out.println(rs.getString("name") + " " + rs.getDouble("price"));
        conn.close();
    }
}
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- JDBC là bộ interface, driver là phần cài đặt, vị trí của JDBC dưới JPA và Spring.
- Bốn interface chính, `DriverManager` chọn driver, `ServiceLoader`, lỗi thiếu driver, `DataSource`.
- Cấu trúc URL, bốn chế độ của H2, `DB_CLOSE_DELAY`, không đặt mật khẩu trong code.
- Tám bước của chương trình đầu tiên, try-with-resources, SQLState.
