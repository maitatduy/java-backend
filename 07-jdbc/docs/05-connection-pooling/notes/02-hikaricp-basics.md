# 2. HikariCP cơ bản

## Mục lục

1. [Thêm thư viện](#21-thêm-thư-viện)
2. [Tạo pool](#22-tạo-pool)
3. [Các cấu hình chính](#23-các-cấu-hình-chính)
4. [Kết nối proxy](#24-kết-nối-proxy)
5. [Một pool cho cả ứng dụng](#25-một-pool-cho-cả-ứng-dụng)
6. [Câu hỏi ôn tập](#26-câu-hỏi-ôn-tập)

---

## 2.1 Thêm thư viện

```xml
<dependency>
    <groupId>com.zaxxer</groupId>
    <artifactId>HikariCP</artifactId>
    <version>6.3.3</version>
</dependency>
```

HikariCP ghi log qua SLF4J. Kết quả thật khi chạy mà không có cài đặt SLF4J nào trên classpath:

```text
SLF4J(W): No SLF4J providers were found.
SLF4J(W): Defaulting to no-operation (NOP) logger implementation
```

Mọi log của pool bị bỏ qua, kể cả cảnh báo rò rỉ ở ghi chú 4. Thêm một cài đặt SLF4J như Logback.

---

## 2.2 Tạo pool

```java
HikariConfig cfg = new HikariConfig();
cfg.setJdbcUrl("jdbc:h2:tcp://localhost:9124/pooldb");
cfg.setUsername("sa");
cfg.setPassword("");
cfg.setMaximumPoolSize(10);
cfg.setPoolName("app-pool");

try (HikariDataSource ds = new HikariDataSource(cfg)) {
    try (Connection c = ds.getConnection()) {
        ...
    }
}
```

`HikariDataSource` cài interface `DataSource`. Code nhận `DataSource` không cần biết phía sau là pool hay không. `HikariDataSource` cũng phải đóng khi ứng dụng tắt để đóng mọi kết nối thật.

---

## 2.3 Các cấu hình chính

Giá trị mặc định đọc thật từ `new HikariConfig()`:

```text
defaults: maximumPoolSize=10 connectionTimeout=30000 idleTimeout=600000 maxLifetime=1800000 leakDetectionThreshold=0
```

| Cấu hình | Mặc định | Ý nghĩa |
|---|---|---|
| `maximumPoolSize` | 10 | Số kết nối tối đa, ghi chú 3 |
| `connectionTimeout` | 30 000 ms | Chờ tối đa bao lâu khi pool hết kết nối rảnh |
| `idleTimeout` | 600 000 ms | Kết nối rảnh quá lâu thì đóng bớt |
| `maxLifetime` | 1 800 000 ms | Tuổi thọ tối đa của một kết nối, sau đó thay kết nối mới |
| `leakDetectionThreshold` | 0, tắt | Cảnh báo kết nối bị mượn quá lâu, ghi chú 4 |
| `minimumIdle` | Bằng `maximumPoolSize` khi không đặt | Số kết nối rảnh tối thiểu luôn giữ sẵn |

Với `minimumIdle`, kết quả thật khi chỉ đặt `maximumPoolSize=4`:

```text
before start: minimumIdle=-1
after start: minimumIdle=4 total=4
```

Giá trị `-1` nghĩa là chưa đặt, pool tự lấy bằng `maximumPoolSize` khi khởi động.

`maxLifetime` tồn tại vì cơ sở dữ liệu, tường lửa hoặc proxy ở giữa có thể tự cắt kết nối để lâu. Pool chủ động thay kết nối trước khi bị cắt.

---

## 2.4 Kết nối proxy

Kết quả thật:

```text
connection class: HikariProxyConnection, unwrap: org.h2.jdbc.JdbcConnection
```

Pool không đưa kết nối thật cho bạn mà đưa một proxy bọc bên ngoài. Proxy chặn lời gọi `close()` để trả kết nối về pool thay vì đóng. Muốn dùng tính năng riêng của driver thì gọi `unwrap` để lấy object thật, nhưng không được đóng object thật đó.

---

## 2.5 Một pool cho cả ứng dụng

Tạo pool tốn thời gian và mở nhiều kết nối. Tạo **một** `HikariDataSource` khi ứng dụng khởi động, dùng chung cho mọi request, đóng khi ứng dụng tắt. Tạo pool mới cho mỗi request còn tệ hơn không dùng pool.

---

## 2.6 Câu hỏi ôn tập

1. Vì sao cần thêm một cài đặt SLF4J khi dùng HikariCP?
2. `HikariDataSource` cài interface nào? Điều đó có lợi gì?
3. Kể năm cấu hình chính và giá trị mặc định.
4. Vì sao cần `maxLifetime`?
5. Class của kết nối lấy từ pool là gì? `close()` trên nó làm gì?
6. Nên tạo bao nhiêu pool trong một ứng dụng?
