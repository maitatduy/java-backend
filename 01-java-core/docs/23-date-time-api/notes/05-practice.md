# 5. Thực hành

## Mục lục

1. [Cấu trúc code gợi ý](#51-cấu-trúc-code-gợi-ý)
2. [Nội dung từng file](#52-nội-dung-từng-file)
3. [Lỗi thường gặp](#53-lỗi-thường-gặp)
4. [Thử nhanh với jshell](#54-thử-nhanh-với-jshell)
5. [Bài tập](#55-bài-tập)
6. [Tự kiểm tra](#56-tự-kiểm-tra)

---

## 5.1 Cấu trúc code gợi ý

Đặt code của phần này trong package `com.backend.javacore.datetime`, chia thành hai package con:

```text
src/main/java/com/backend/javacore/
├── ...
├── optional/
└── datetime/
    ├── theory/
    │   ├── LegacyProblems.java
    │   ├── LocalDateTimeDemo.java
    │   ├── MonthEndTrap.java
    │   ├── PeriodAndDuration.java
    │   ├── FormattingDemo.java
    │   └── ZonesDemo.java
    └── exercises/
        ├── Ex01AgeCalculator.java
        ├── Ex02Calendar.java
        ├── Ex03WorkingDays.java
        ├── Ex04Subscription.java
        ├── Ex05SafeParser.java
        ├── Ex06MeetingPlanner.java
        ├── Ex07Countdown.java
        ├── Ex08ClockService.java
        ├── Ex09DailyReport.java
        └── Ex10FindBug.java
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `LegacyProblems.java` | Ghi chú 1 | `Date` thay đổi được, tháng bắt đầu từ 0 của `Calendar` |
| `LocalDateTimeDemo.java` | Ghi chú 2 | Tạo, đọc thành phần, cộng trừ, `with`, `TemporalAdjusters`, so sánh |
| `MonthEndTrap.java` | Ghi chú 2 | `plusMonths` từ ngày 31, cộng dồn và cộng từ ngày gốc |
| `PeriodAndDuration.java` | Ghi chú 3 | Tính tuổi, `ChronoUnit.between`, đo thời gian chạy |
| `FormattingDemo.java` | Ghi chú 3 | Định dạng, phân tích, bẫy `YYYY`, `mm`, `hh`, chế độ `STRICT` |
| `ZonesDemo.java` | Ghi chú 4 | `Instant`, đổi múi giờ, giờ mùa hè New York, `Clock.fixed` |

---

## 5.3 Lỗi thường gặp

| Lỗi | Nguyên nhân | Cách sửa |
|---|---|---|
| Ngày không đổi sau `plusDays` | Quên gán lại, object bất biến | `d = d.plusDays(1)` |
| `DateTimeException: Invalid date` | Ngày không tồn tại như 29/2 năm thường | Kiểm tra đầu vào, dùng `YearMonth.lengthOfMonth` |
| `DateTimeParseException` | Chuỗi không khớp định dạng | Kiểm tra pattern, bắt exception |
| Năm sai vào cuối tháng 12 | Dùng `YYYY` | `yyyy` |
| Tháng hiển thị bằng số phút | Dùng `mm` cho tháng | `MM` |
| Lệch 7 giờ khi lưu và đọc | Múi giờ JVM và database khác nhau | Lưu UTC, cấu hình `hibernate.jdbc.time_zone` |
| Ngày khác nhau trên máy dev và server | `LocalDate.now()` dùng múi giờ máy | Truyền `ZoneId` hoặc `Clock` |
| Test lúc đúng lúc sai | Phụ thuộc thời gian hiện tại | Inject `Clock`, dùng `Clock.fixed` trong test |
| Bỏ sót bản ghi cuối ngày | Truy vấn `<= 23:59:59` | Nửa khoảng `>= start AND < nextDayStart` |
| `UnsupportedTemporalTypeException` | Gọi đơn vị không có, như `plusHours` qua `ChronoUnit` trên `LocalDate` | Dùng đúng kiểu, `LocalDateTime` cho giờ |

---

## 5.4 Thử nhanh với jshell

Mở `jshell` rồi đoán kết quả trước khi chạy:

```text
jshell> import java.time.*
jshell> var d = LocalDate.of(2024, 1, 31)
jshell> d.plusDays(1); d
jshell> d.plusMonths(1).plusMonths(1)
jshell> d.plusMonths(2)
jshell> LocalDate.of(2023, 2, 29)
jshell> LocalTime.of(23, 30).plusHours(2)
jshell> Period.between(LocalDate.of(2000, 5, 20), LocalDate.of(2024, 3, 10))
jshell> java.time.temporal.ChronoUnit.DAYS.between(LocalDate.of(2024, 1, 1), LocalDate.of(2024, 12, 31))
jshell> java.time.format.DateTimeFormatter.ofPattern("YYYY-MM-dd").format(LocalDate.of(2024, 12, 30))
jshell> java.time.format.DateTimeFormatter.ofPattern("yyyy-mm-dd").format(LocalDateTime.of(2024, 3, 9, 14, 5))
jshell> LocalDateTime.of(2024, 3, 9, 14, 5).atZone(ZoneId.of("Asia/Ho_Chi_Minh")).toInstant()
jshell> ZonedDateTime.of(LocalDateTime.of(2024, 3, 10, 2, 30), ZoneId.of("America/New_York"))
jshell> Duration.ofMinutes(135)
```

---

## 5.5 Bài tập

1. **Tính tuổi**: nhập ngày sinh dạng `dd/MM/yyyy`, in số tuổi, số ngày đã sống, thứ trong tuần của ngày sinh, số ngày tới sinh nhật tiếp theo. Xử lý người sinh ngày 29/2.

2. **Lịch tháng**: in lịch của một `YearMonth` theo dạng bảng bảy cột từ thứ Hai tới Chủ nhật.

3. **Ngày làm việc**: đếm số ngày làm việc giữa hai ngày, bỏ thứ Bảy, Chủ nhật và danh sách ngày lễ. Viết `TemporalAdjuster` cho ngày làm việc tiếp theo.

4. **Gói cước**: gói bắt đầu ngày 31/1, gia hạn mỗi tháng. In 12 ngày gia hạn, so sánh cách cộng dồn và cách cộng từ ngày gốc.

5. **Phân tích an toàn**: method nhận chuỗi ngày ở nhiều định dạng `dd/MM/yyyy`, `yyyy-MM-dd`, `d-M-yyyy`, trả `Optional<LocalDate>`. Từ chối ngày không tồn tại như `31/04/2024`.

6. **Lịch họp quốc tế**: cuộc họp 9 giờ sáng giờ Hà Nội. In giờ tương ứng ở Tokyo, London, New York cho một ngày tháng 1 và một ngày tháng 7. Giải thích vì sao chênh lệch với New York khác nhau.

7. **Đếm ngược**: in thời gian còn lại tới một sự kiện theo dạng `X ngày Y giờ Z phút`.

8. **Service dùng Clock**: viết `CouponService.isValid(coupon)` dựa vào ngày hết hạn, inject `Clock`, viết test với `Clock.fixed` cho ba trường hợp trước, đúng ngày, sau hạn.

9. **Báo cáo theo ngày**: cho danh sách đơn hàng có `Instant createdAt`, nhóm theo ngày giờ Việt Nam và tính tổng tiền mỗi ngày bằng stream.

10. **Tìm bug**: đoạn code sau có năm chỗ sai, hãy tìm và sửa:

```java
LocalDate start = LocalDate.of(2024, 1, 31);
start.plusDays(7);

DateTimeFormatter f = DateTimeFormatter.ofPattern("dd/mm/YYYY");

LocalDate end = start;
for (int i = 0; i < 3; i++) end = end.plusMonths(1);

boolean expired = LocalDate.now().isAfter(coupon.getEndDate());

LocalDateTime createdAt = LocalDateTime.now();
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Vấn đề của `Date`, `Calendar`, `SimpleDateFormat`.
- Chọn `LocalDate`, `LocalTime`, `LocalDateTime`, `Instant`, `ZonedDateTime`.
- Bất biến, tạo, đọc, cộng trừ, `with`, `TemporalAdjusters`, so sánh.
- Bẫy cuối tháng, năm nhuận.
- `Period`, `Duration`, `ChronoUnit.between`.
- `DateTimeFormatter`, bẫy `YYYY`, `mm`, `hh`, phân tích an toàn.
- Đổi múi giờ, giờ mùa hè.
- Lưu UTC, ISO-8601 trong JSON, `Clock` cho test.
