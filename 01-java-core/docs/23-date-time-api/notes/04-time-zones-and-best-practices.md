# 4. Múi giờ và thực hành tốt

## Mục lục

1. [Instant](#41-instant)
2. [ZoneId và ZonedDateTime](#42-zoneid-và-zoneddatetime)
3. [OffsetDateTime](#43-offsetdatetime)
4. [Giờ mùa hè](#44-giờ-mùa-hè)
5. [Lưu ngày giờ trong database](#45-lưu-ngày-giờ-trong-database)
6. [JSON và API](#46-json-và-api)
7. [Clock cho test](#47-clock-cho-test)
8. [Làm việc với Date cũ](#48-làm-việc-với-date-cũ)
9. [Câu hỏi ôn tập](#49-câu-hỏi-ôn-tập)

---

## 4.1 Instant

`Instant` là một **điểm trên trục thời gian**, tính bằng giây và nano giây kể từ **epoch** `1970-01-01T00:00:00Z`. Không có khái niệm ngày, tháng, múi giờ.

```java
Instant now = Instant.now();
Instant.ofEpochSecond(0);                   // 1970-01-01T00:00:00Z
Instant.ofEpochMilli(1_710_000_000_000L);
Instant.parse("2024-03-09T07:05:00Z");      // Z là UTC
now.toEpochMilli();
now.plus(Duration.ofHours(1));
now.isBefore(other);
```

Hai người ở Hà Nội và Tokyo cùng bấm nút lúc nào thì `Instant` của họ **giống nhau**, dù đồng hồ treo tường khác nhau.

Dùng `Instant` cho: thời điểm tạo, cập nhật bản ghi, log, token hết hạn, so sánh sự kiện xảy ra trước sau.

---

## 4.2 ZoneId và ZonedDateTime

```java
ZoneId hcm = ZoneId.of("Asia/Ho_Chi_Minh");
ZoneId tokyo = ZoneId.of("Asia/Tokyo");
ZoneId.systemDefault();             // múi giờ của máy chạy
ZoneId.getAvailableZoneIds();       // khoảng 600 múi giờ
```

Dùng tên vùng dạng `Khu_vực/Thành_phố`, không dùng viết tắt như `ICT`, `EST` vì mơ hồ.

```java
LocalDateTime ldt = LocalDateTime.of(2024, 3, 9, 14, 5);
ZonedDateTime inHcm = ldt.atZone(hcm);
// 2024-03-09T14:05+07:00[Asia/Ho_Chi_Minh]

inHcm.withZoneSameInstant(tokyo);
// 2024-03-09T16:05+09:00[Asia/Tokyo]: cùng thời điểm, đồng hồ khác

inHcm.withZoneSameLocal(tokyo);
// 2024-03-09T14:05+09:00[Asia/Tokyo]: cùng giờ trên đồng hồ, thời điểm khác

inHcm.toInstant();                  // 2024-03-09T07:05:00Z
Instant.parse("2024-03-09T07:05:00Z").atZone(hcm).toLocalDateTime();   // 2024-03-09T14:05
```

Luồng chuẩn trong ứng dụng:

```text
người dùng nhập giờ địa phương + múi giờ của họ
        -> ZonedDateTime -> Instant -> lưu database
đọc ra Instant -> ZonedDateTime theo múi giờ người xem -> hiển thị
```

---

## 4.3 OffsetDateTime

`OffsetDateTime` chỉ có **độ lệch cố định** như `+07:00`, không có quy tắc của một vùng:

```java
OffsetDateTime odt = OffsetDateTime.of(ldt, ZoneOffset.ofHours(7));
// 2024-03-09T14:05+07:00
```

| | `ZonedDateTime` | `OffsetDateTime` |
|---|---|---|
| Thông tin | Vùng `Asia/Ho_Chi_Minh` | Độ lệch `+07:00` |
| Hiểu giờ mùa hè | Có | Không |
| Dùng khi | Lập lịch theo giờ địa phương trong tương lai | Trao đổi dữ liệu, lưu database, JSON |

JDBC và PostgreSQL ánh xạ `TIMESTAMP WITH TIME ZONE` sang `OffsetDateTime`.

---

## 4.4 Giờ mùa hè

Nhiều nước chỉnh đồng hồ theo mùa, gọi là **Daylight Saving Time**. Việt Nam không dùng, nhưng hệ thống phục vụ khách quốc tế phải tính tới.

Ngày 10/3/2024 ở New York, đồng hồ nhảy từ 02:00 lên 03:00. Giờ 02:30 **không tồn tại**:

```java
ZonedDateTime.of(LocalDateTime.of(2024, 3, 10, 2, 30), ZoneId.of("America/New_York"));
// 2024-03-10T03:30-04:00[America/New_York]: tự dời sang 03:30
```

Hệ quả: ngày đó chỉ có 23 giờ.

```java
ZonedDateTime start = ...;          // 2024-03-09T12:00 New York
start.plusDays(1);                  // 12:00 ngày hôm sau: theo lịch
start.plus(Duration.ofHours(24));   // 13:00 ngày hôm sau: đúng 24 giờ
```

Đây là lý do có cả `Period` và `Duration`. `ZonedDateTime` xử lý đúng nhờ cơ sở dữ liệu múi giờ IANA đi kèm JDK. Cần cập nhật JDK để có quy tắc múi giờ mới nhất.

---

## 4.5 Lưu ngày giờ trong database

| Dữ liệu | Kiểu Java | Kiểu cột MySQL | PostgreSQL |
|---|---|---|---|
| Ngày sinh | `LocalDate` | `DATE` | `date` |
| Giờ mở cửa | `LocalTime` | `TIME` | `time` |
| Thời điểm tạo | `Instant` hoặc `OffsetDateTime` | `TIMESTAMP` hoặc `DATETIME` lưu UTC | `timestamptz` |
| Lịch hẹn theo giờ địa phương | `LocalDateTime` kèm cột múi giờ | `DATETIME` | `timestamp` |

Nguyên tắc:

1. Lưu **thời điểm** theo **UTC**.
2. Đặt múi giờ của JVM, database, kết nối rõ ràng, đừng phụ thuộc vào múi giờ máy chủ.
3. Chuyển sang giờ địa phương **chỉ khi hiển thị**.

Spring Boot với Hibernate:

```properties
spring.jpa.properties.hibernate.jdbc.time_zone=UTC
```

```java
@Entity
public class Order {
    private LocalDate deliveryDate;
    @CreationTimestamp
    private Instant createdAt;
    @UpdateTimestamp
    private Instant updatedAt;
}
```

Hibernate 6 ánh xạ trực tiếp các class `java.time`, không cần converter.

---

## 4.6 JSON và API

Jackson trong Spring Boot có module `jackson-datatype-jsr310` hỗ trợ `java.time`. Mặc định Spring Boot ghi ra chuỗi **ISO-8601**:

```json
{
  "birthDate": "2000-05-20",
  "createdAt": "2024-03-09T07:05:00Z",
  "meetingAt": "2024-03-09T14:05:00+07:00"
}
```

Quy tắc cho API:

- Dùng ISO-8601, không dùng số mili giây hay `dd/MM/yyyy`.
- Thời điểm luôn kèm `Z` hoặc độ lệch, để client hiểu đúng.
- `LocalDateTime` trong API dễ gây hiểu nhầm vì không có múi giờ, chỉ dùng khi múi giờ đã rõ trong nghiệp vụ.

Đổi định dạng một field khi cần:

```java
@JsonFormat(pattern = "dd/MM/yyyy")
private LocalDate birthDate;
```

---

## 4.7 Clock cho test

Code gọi `LocalDate.now()` trực tiếp rất khó test: kết quả đổi theo ngày chạy.

Truyền `Clock` vào:

```java
public class SubscriptionService {
    private final Clock clock;

    public SubscriptionService(Clock clock) {
        this.clock = clock;
    }

    public boolean isExpired(Subscription s) {
        return LocalDate.now(clock).isAfter(s.getEndDate());
    }
}

// trong ứng dụng
new SubscriptionService(Clock.systemUTC());

// trong test
Clock fixed = Clock.fixed(Instant.parse("2024-01-01T00:00:00Z"), ZoneOffset.UTC);
new SubscriptionService(fixed);     // LocalDate.now(fixed) luôn là 2024-01-01
```

Với Spring, khai báo `@Bean Clock clock()` rồi inject vào service. Test thay bằng `Clock.fixed`.

---

## 4.8 Làm việc với Date cũ

Thư viện cũ vẫn dùng `java.util.Date`, `java.sql.Timestamp`. Chuyển đổi ở biên:

```java
Date old = new Date(0);
Instant i = old.toInstant();                    // 1970-01-01T00:00:00Z
Date back = Date.from(Instant.now());

java.sql.Date sqlDate = java.sql.Date.valueOf(LocalDate.of(2024, 3, 9));
LocalDate ld = sqlDate.toLocalDate();
Timestamp ts = Timestamp.valueOf(LocalDateTime.now());

Calendar cal = Calendar.getInstance();
ZonedDateTime zdt = ((GregorianCalendar) cal).toZonedDateTime();
```

Quy tắc: chuyển sang `java.time` **ngay khi nhận** từ thư viện cũ, chỉ chuyển ngược lại khi **gọi** thư viện cũ.

---

## 4.9 Câu hỏi ôn tập

1. `Instant` là gì? Hai người ở hai múi giờ bấm nút cùng lúc có cùng `Instant` không?
2. `withZoneSameInstant` và `withZoneSameLocal` khác nhau thế nào?
3. `ZonedDateTime` và `OffsetDateTime` khác nhau thế nào?
4. Giờ 02:30 ngày 10/3/2024 ở New York xử lý thế nào? Vì sao `plusDays(1)` khác `plus(Duration.ofHours(24))`?
5. Nêu ba nguyên tắc lưu ngày giờ trong database.
6. API JSON nên trả ngày giờ dạng nào?
7. Vì sao truyền `Clock` thay vì gọi `LocalDate.now()` trực tiếp?
8. Chuyển `java.util.Date` sang `Instant` thế nào?
