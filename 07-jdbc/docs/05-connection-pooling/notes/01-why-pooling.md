# 1. Vì sao cần pool

## Mục lục

1. [Mở kết nối tốn những gì](#11-mở-kết-nối-tốn-những-gì)
2. [Đo thật](#12-đo-thật)
3. [Pool hoạt động thế nào](#13-pool-hoạt-động-thế-nào)
4. [Thư viện pool](#14-thư-viện-pool)
5. [Câu hỏi ôn tập](#15-câu-hỏi-ôn-tập)

---

## 1.1 Mở kết nối tốn những gì

```text
ứng dụng                                  cơ sở dữ liệu
   │── mở kết nối TCP ─────────────────────►│
   │── bắt tay, có thể cả TLS ─────────────►│
   │── gửi user, mật khẩu, xác thực ───────►│
   │                                         │ tạo phiên làm việc
   │◄──────────────────────── sẵn sàng ─────│
   │── câu truy vấn thật ──────────────────►│
```

Trước khi chạy được câu truy vấn đầu tiên, cần nhiều round-trip và công việc ở phía máy chủ. Với một request web chỉ chạy vài câu truy vấn nhỏ, phần mở kết nối có thể tốn hơn chính các câu truy vấn.

---

## 1.2 Đo thật

500 request, mỗi request chạy `SELECT 1`, qua H2 TCP server. Kết quả thật, hai lần chạy:

```text
500 requests, new connection each time: 4963 ms, about 9927 us per request
500 requests, HikariCP pool: 168 ms, about 336 us per request

500 requests, new connection each time: 4985 ms, about 9970 us per request
500 requests, HikariCP pool: 181 ms, about 362 us per request
```

Pool nhanh hơn khoảng **30 lần**. Thời gian mỗi request giảm từ khoảng 10 ms xuống dưới 0,4 ms.

Ghi chú về cách đo: lần đo đầu tiên không giữ kết nối nào mở suốt thời gian đo. Mỗi lần kết nối cuối đóng, H2 đóng cả cơ sở dữ liệu, lần sau phải mở lại file, nên ra khoảng 45 ms mỗi request. Bản đo trên giữ sẵn một kết nối để chỉ đo chi phí mở kết nối.

---

## 1.3 Pool hoạt động thế nào

```text
          ┌──────── connection pool ────────┐
request ─►│ getConnection(): mượn kết nối   │
          │   [conn0] [conn1] [conn2] ...   │◄── mở sẵn, dùng lại
request ◄─│ close(): trả lại, không đóng    │
          └─────────────────────────────────┘
```

| Không có pool | Có pool |
|---|---|
| Mỗi request mở kết nối mới | Mượn kết nối đã mở sẵn |
| `close()` đóng kết nối thật | `close()` trả kết nối về pool |
| Số kết nối không giới hạn | Tối đa `maximumPoolSize`, bảo vệ cơ sở dữ liệu |

Code ứng dụng gần như không đổi: vẫn `getConnection()` và try-with-resources. Chỉ thay `DataSource` đơn giản bằng `DataSource` có pool.

---

## 1.4 Thư viện pool

Module này dùng HikariCP, thư viện pool mà Spring Boot chọn mặc định cho JDBC. Các thư viện khác như Apache Commons DBCP, Tomcat JDBC Pool có cùng ý tưởng, khác tên cấu hình.

---

## 1.5 Câu hỏi ôn tập

1. Mở một kết nối cơ sở dữ liệu tốn những bước nào?
2. Trong thí nghiệm, pool nhanh hơn bao nhiêu lần?
3. Vì sao lần đo đầu tiên ra khoảng 45 ms mỗi request?
4. Với pool, `close()` làm gì?
5. Pool bảo vệ cơ sở dữ liệu bằng cách nào?
6. Code ứng dụng phải thay đổi gì khi chuyển sang dùng pool?
