# 4. Rò rỉ kết nối và trạng thái

## Mục lục

1. [Quên đóng kết nối](#41-quên-đóng-kết-nối)
2. [Phát hiện rò rỉ](#42-phát-hiện-rò-rỉ)
3. [Trạng thái kết nối khi trả về pool](#43-trạng-thái-kết-nối-khi-trả-về-pool)
4. [Danh sách kiểm tra](#44-danh-sách-kiểm-tra)
5. [Câu hỏi ôn tập](#45-câu-hỏi-ôn-tập)

---

## 4.1 Quên đóng kết nối

```java
Connection c = ds.getConnection();          // quên đóng
try (Statement s = c.createStatement(); ResultSet rs = s.executeQuery("SELECT COUNT(*) FROM product")) {
    rs.next();
}
```

Pool `maximumPoolSize=3`, `connectionTimeout=300`, chạy đoạn code trên cho 5 request. Kết quả thật:

```text
request 4: pit - Connection is not available, request timed out after 311ms (total=3, active=3, idle=0, waiting=0)
request 5: pit - Connection is not available, request timed out after 315ms (total=3, active=3, idle=0, waiting=0)
leaking handler served 3 of 5 requests, active=3
```

Ba request đầu chạy bình thường, mỗi cái giữ mãi một kết nối. Từ request thứ tư, ứng dụng không phục vụ được nữa. Trong ứng dụng thật, lỗi này thường lộ ra sau vài phút hay vài giờ chạy, khi số kết nối bị giữ tích lũy đủ lớn, và khởi động lại ứng dụng thì "tự hết" một thời gian.

Cách phòng: luôn mượn kết nối trong try-with-resources.

---

## 4.2 Phát hiện rò rỉ

`leakDetectionThreshold` cảnh báo khi một kết nối bị mượn lâu hơn ngưỡng. Kết quả thật với ngưỡng 2000 ms và Logback trên classpath:

```text
WARN com.zaxxer.hikari.pool.ProxyLeakTask -- Connection leak detection triggered for conn0: url=jdbc:h2:mem:leak user=SA on thread main, stack trace follows
java.lang.Exception: Apparent connection leak detected
	at com.zaxxer.hikari.HikariDataSource.getConnection(HikariDataSource.java:99)
	at LeakDetect.handler(LeakDetect.java:6)
	at LeakDetect.main(LeakDetect.java:15)
after 3 s: active=1
```

| Quan sát | Ý nghĩa |
|---|---|
| Stack trace chỉ tới `LeakDetect.handler`, dòng 6 | Đúng dòng gọi `getConnection` mà không đóng |
| `active=1` sau cảnh báo | Pool chỉ **cảnh báo**, không lấy lại kết nối |

Đặt ngưỡng lớn hơn thời gian giữ kết nối hợp lệ dài nhất, nếu không sẽ nhận cảnh báo nhầm cho truy vấn chậm nhưng đúng. Bật khi phát triển và kiểm thử, hoặc khi đang điều tra sự cố.

---

## 4.3 Trạng thái kết nối khi trả về pool

Kết nối được dùng lại, nên thay đổi của người mượn trước có thể ảnh hưởng người mượn sau. Mượn một kết nối, tắt autocommit, trả về, rồi mượn lại. Kết quả thật:

```text
borrowed again after returning one with autoCommit=false: autoCommit=true
```

HikariCP đặt lại autocommit về giá trị cấu hình khi kết nối quay về pool. Dù vậy, quy tắc an toàn vẫn là: **kết thúc giao dịch trước khi trả kết nối**, commit hoặc rollback. Giao dịch dở dang, bảng tạm, biến phiên là những thứ người mượn sau không nên phải gánh.

---

## 4.4 Danh sách kiểm tra

| Việc | Lý do |
|---|---|
| Một `HikariDataSource` cho cả ứng dụng, đóng khi tắt | Tạo pool tốn kém |
| Mượn kết nối trong try-with-resources | Tránh rò rỉ |
| Giữ kết nối ngắn, không gọi API ngoài khi đang giữ | Pool nhỏ vẫn đủ |
| Commit hoặc rollback trước khi trả | Không để lại trạng thái |
| Có cài đặt SLF4J | Thấy được log và cảnh báo của pool |
| Đặt `poolName` | Log dễ đọc khi có nhiều pool |
| `connectionTimeout` vừa phải | Báo lỗi nhanh thay vì treo request |
| Theo dõi `active`, `idle`, `waiting` | Phát hiện pool cạn sớm |

---

## 4.5 Câu hỏi ôn tập

1. Quên đóng kết nối với pool gây ra hiện tượng gì? Vì sao thường chỉ lộ ra sau một thời gian?
2. `leakDetectionThreshold` làm gì? Có lấy lại kết nối bị rò rỉ không?
3. Cảnh báo rò rỉ giúp tìm chỗ lỗi bằng cách nào?
4. Đặt ngưỡng phát hiện rò rỉ quá nhỏ thì sao?
5. Trả kết nối với autocommit tắt, người mượn sau nhận được gì?
6. Kể năm việc trong danh sách kiểm tra khi dùng pool.
