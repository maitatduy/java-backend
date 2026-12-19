# 2. Kiến trúc và driver

## Mục lục

1. [Bốn interface chính](#21-bốn-interface-chính)
2. [Driver và DriverManager](#22-driver-và-drivermanager)
3. [Driver tự nạp như thế nào](#23-driver-tự-nạp-như-thế-nào)
4. [Khi thiếu driver](#24-khi-thiếu-driver)
5. [DataSource](#25-datasource)
6. [Thông tin về driver và cơ sở dữ liệu](#26-thông-tin-về-driver-và-cơ-sở-dữ-liệu)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 Bốn interface chính

```text
DriverManager / DataSource
        │ getConnection()
        ▼
   Connection  ──── một phiên làm việc với cơ sở dữ liệu, có giao dịch
        │ createStatement(), prepareStatement()
        ▼
   Statement / PreparedStatement  ──── gửi câu SQL
        │ executeQuery()
        ▼
   ResultSet  ──── con trỏ duyệt qua các dòng kết quả
```

| Interface | Vai trò | Phải đóng |
|---|---|---|
| `Connection` | Kết nối mạng tới cơ sở dữ liệu, phạm vi giao dịch | Có, đắt nhất |
| `Statement` | Gửi SQL cố định | Có |
| `PreparedStatement` | Gửi SQL có tham số `?`, phần 02 | Có |
| `ResultSet` | Đọc từng dòng kết quả | Có |

Cả bốn đều giữ tài nguyên ở phía cơ sở dữ liệu hoặc mạng, nên đều phải đóng. Cách đóng an toàn là try-with-resources, ghi chú 4.

---

## 2.2 Driver và DriverManager

`DriverManager` giữ danh sách các driver đã đăng ký. Khi gọi `getConnection(url, ...)`, nó hỏi lần lượt từng driver: "bạn có nhận URL này không?". Driver H2 nhận URL bắt đầu bằng `jdbc:h2:`, driver PostgreSQL nhận `jdbc:postgresql:`.

| Cơ sở dữ liệu | Driver Maven | Tiền tố URL |
|---|---|---|
| H2 | `com.h2database:h2` | `jdbc:h2:` |
| PostgreSQL | `org.postgresql:postgresql` | `jdbc:postgresql:` |
| MySQL | `com.mysql:mysql-connector-j` | `jdbc:mysql:` |

Module này dùng H2 vì chạy được ngay trong JVM, không cần cài máy chủ. Mọi khái niệm áp dụng y hệt cho các cơ sở dữ liệu khác.

---

## 2.3 Driver tự nạp như thế nào

Code cũ hay có dòng `Class.forName("org.h2.Driver")` để nạp driver. Từ JDBC 4.0 không cần nữa: driver khai báo class của nó trong file `META-INF/services/java.sql.Driver` bên trong jar, và `DriverManager` dùng `ServiceLoader` để tìm. Kết quả thật khi đọc file đó trong jar H2:

```text
org.h2.Driver
```

Chương trình ở ghi chú 4 không gọi `Class.forName` lần nào mà vẫn kết nối được. Chỉ cần jar driver nằm trên classpath.

---

## 2.4 Khi thiếu driver

Kết quả thật khi chạy chương trình **không** có jar H2 trên classpath:

```text
Exception in thread "main" java.sql.SQLException: No suitable driver found for jdbc:h2:mem:shop
```

Kết quả thật khi dùng URL MySQL trong khi chỉ có driver H2:

```text
mysql url without driver: SQLException: No suitable driver found for jdbc:mysql://localhost/shop SQLState=08001
```

"No suitable driver" có hai nguyên nhân: thiếu jar driver, hoặc gõ sai tiền tố URL. Không phải lỗi kết nối mạng.

---

## 2.5 DataSource

`DataSource` là interface thay thế cho `DriverManager` trong ứng dụng thật:

```java
JdbcDataSource ds = new JdbcDataSource();     // DataSource của H2
ds.setURL("jdbc:h2:mem:dao;DB_CLOSE_DELAY=-1");
ds.setUser("sa");
Connection c = ds.getConnection();             // không cần truyền URL mỗi lần
```

| | `DriverManager` | `DataSource` |
|---|---|---|
| Cấu hình | Truyền URL, user, password mỗi lần | Cấu hình một lần, ở một chỗ |
| Connection pool | Không | Pool như HikariCP chính là một `DataSource`, phần 05 |
| Dùng khi | Ví dụ nhỏ, công cụ dòng lệnh | Ứng dụng thật, Spring |

Code truy cập dữ liệu nên nhận một `DataSource` từ bên ngoài, phần 06, để đổi được giữa H2 khi test và pool thật khi chạy.

---

## 2.6 Thông tin về driver và cơ sở dữ liệu

`DatabaseMetaData` cho biết đang nói chuyện với ai. Kết quả thật:

```text
driver: H2 JDBC Driver 2.4.240 (2025-09-22)
database: H2 2.4.240 (2025-09-22)
JDBC version: 4.3
```

Ghi các thông tin này vào log lúc ứng dụng khởi động giúp chẩn đoán lỗi do sai phiên bản driver.

---

## 2.7 Câu hỏi ôn tập

1. Kể bốn interface chính của JDBC và vai trò của từng cái.
2. `DriverManager` chọn driver cho một URL thế nào?
3. Vì sao không còn cần `Class.forName` để nạp driver?
4. Lỗi "No suitable driver found" có những nguyên nhân nào?
5. So sánh `DriverManager` và `DataSource`. Ứng dụng thật nên dùng cái nào?
6. Lấy tên và phiên bản driver bằng cách nào?
