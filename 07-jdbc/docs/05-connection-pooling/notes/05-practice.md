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

Thêm HikariCP và Logback vào `pom.xml`, rồi đặt code của phần này trong package `com.backend.jdbc.pool`:

```text
src/main/java/com/backend/jdbc/
├── introduction/
├── statement/
├── prepared/
├── transaction/
├── performance/
└── pool/
    ├── theory/
    │   ├── PoolDemo.java
    │   ├── PoolSize.java
    │   ├── LeakDetect.java
    │   └── MinIdle.java
    └── exercises/
        ├── Ex01PoolBenchmark.java
        ├── Ex02PoolFactory.java
        ├── Ex03PoolStats.java
        ├── Ex04Exhaustion.java
        ├── Ex05SizingTable.java
        ├── Ex06LeakHunt.java
        ├── Ex07SlowExternalCall.java
        ├── Ex08StateReset.java
        ├── Ex09TwoPools.java
        └── Ex10FindBug.java
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `PoolDemo.java` | Ghi chú 1, 2, 3, 4 | Đo có và không có pool qua TCP, class proxy và `unwrap`, pool cạn, trả kết nối, đặt lại autocommit |
| `PoolSize.java` | Ghi chú 3 | Tám luồng với pool 2, 4, 8, 16, thời gian chờ kết nối |
| `LeakDetect.java` | Ghi chú 2 và 4 | Giá trị mặc định của `HikariConfig`, cảnh báo rò rỉ với Logback |
| `MinIdle.java` | Ghi chú 2 | `minimumIdle` trước và sau khi khởi động pool, cảnh báo SLF4J khi thiếu cài đặt |

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `Connection is not available, request timed out` | Pool cạn: rò rỉ, truy vấn chậm, tải quá cao | Tìm rò rỉ, tăng tốc truy vấn, sau cùng mới tăng pool |
| Ứng dụng treo sau vài giờ, khởi động lại thì hết | Rò rỉ kết nối | try-with-resources, `leakDetectionThreshold` |
| Không thấy log nào của pool | Thiếu cài đặt SLF4J | Thêm Logback |
| Mỗi request chậm thêm vài ms tới vài chục ms | Tạo pool hoặc kết nối mới mỗi request | Một pool cho cả ứng dụng |
| Cơ sở dữ liệu báo quá nhiều kết nối | Pool lớn nhân số bản ứng dụng | Giảm `maximumPoolSize` |
| Kết nối chết sau thời gian dài không dùng | Tường lửa hoặc máy chủ cắt kết nối | `maxLifetime` nhỏ hơn thời gian bị cắt |
| Cảnh báo rò rỉ cho truy vấn hợp lệ | Ngưỡng quá nhỏ | Đặt ngưỡng lớn hơn truy vấn dài nhất |
| Dùng kết nối sau khi `close()` | Giữ tham chiếu tới proxy đã trả | Không lưu kết nối vào field |

---

## 5.4 Thử nhanh với dòng lệnh

Cần jar của H2, HikariCP, SLF4J API, và Logback nếu muốn thấy log. Trên Windows ngăn cách bằng `;`, trên Linux và macOS bằng `:`.

```text
java -cp "h2-2.4.240.jar;HikariCP-6.3.3.jar;slf4j-api-2.0.17.jar" PoolSize.java
java -cp "h2-2.4.240.jar;HikariCP-6.3.3.jar;slf4j-api-2.0.17.jar;logback-classic-1.5.18.jar;logback-core-1.5.18.jar" LeakDetect.java
```

---

## 5.5 Bài tập

1. **Đo pool**: lặp lại thí nghiệm 500 request có và không có pool qua H2 TCP server, thử với 100, 500, 2000 request.

2. **Nhà máy pool**: viết class `PoolFactory` đọc URL, user, mật khẩu, kích thước pool từ biến môi trường, trả về `HikariDataSource`.

3. **Thống kê pool**: viết luồng nền in `active`, `idle`, `waiting`, `total` mỗi giây trong khi 20 luồng gửi request.

4. **Cạn kết nối**: tái hiện lỗi "Connection is not available", in thời gian chờ và thông báo lỗi, sau đó trả một kết nối và chứng minh request tiếp theo thành công.

5. **Bảng kích thước**: chạy thí nghiệm kích thước pool với 4, 8, 16 luồng và pool 2, 4, 8, 16, in bảng tổng thời gian.

6. **Săn rò rỉ**: cho một đoạn code có ba method, một method quên đóng kết nối. Bật `leakDetectionThreshold`, dùng stack trace để chỉ ra method đó.

7. **Gọi API chậm**: mô phỏng gọi API ngoài 200 ms bằng `Thread.sleep`. So sánh khi gọi trong lúc giữ kết nối và khi gọi trước lúc mượn kết nối, pool 4, 16 luồng.

8. **Đặt lại trạng thái**: thử với `readOnly` và mức cô lập: đổi trên kết nối, trả về, mượn lại, in giá trị nhận được.

9. **Hai pool**: một pool cho request web, một pool nhỏ cho báo cáo nặng. Chứng minh báo cáo chậm không làm cạn pool của request web.

10. **Tìm bug**: đoạn code sau là một repository dùng pool. Tìm năm vấn đề:

```java
public class ProductRepository {
    private Connection connection;

    public String findName(long id) throws SQLException {
        HikariConfig cfg = new HikariConfig();
        cfg.setJdbcUrl("jdbc:h2:mem:shop"); cfg.setMaximumPoolSize(200);
        HikariDataSource ds = new HikariDataSource(cfg);
        connection = ds.getConnection();
        connection.setAutoCommit(false);
        PreparedStatement ps = connection.prepareStatement("SELECT name FROM product WHERE id = ?");
        ps.setLong(1, id);
        ResultSet rs = ps.executeQuery();
        return rs.next() ? rs.getString(1) : null;
    }
}
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Chi phí mở kết nối, pool nhanh hơn bao nhiêu trong thí nghiệm, `close()` trả về pool.
- Tạo `HikariDataSource`, các cấu hình chính và mặc định, kết nối proxy, cần SLF4J.
- Pool cạn và thông báo lỗi, kích thước pool ảnh hưởng thời gian chờ, vì sao không đặt pool quá lớn.
- Rò rỉ kết nối, `leakDetectionThreshold`, đặt lại trạng thái, danh sách kiểm tra.
