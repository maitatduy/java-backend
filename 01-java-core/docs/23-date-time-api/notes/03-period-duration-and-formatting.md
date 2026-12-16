# 3. Khoảng thời gian và định dạng

## Mục lục

1. [Period](#31-period)
2. [Duration](#32-duration)
3. [ChronoUnit.between](#33-chronounitbetween)
4. [DateTimeFormatter](#34-datetimeformatter)
5. [Ký hiệu định dạng](#35-ký-hiệu-định-dạng)
6. [Bẫy định dạng](#36-bẫy-định-dạng)
7. [Phân tích chuỗi](#37-phân-tích-chuỗi)
8. [Câu hỏi ôn tập](#38-câu-hỏi-ôn-tập)

---

## 3.1 Period

`Period` là khoảng thời gian theo **lịch**: năm, tháng, ngày. Dùng với `LocalDate`.

```java
Period p = Period.of(1, 2, 10);             // P1Y2M10D
Period.ofMonths(14);                        // P14M
Period.ofMonths(14).normalized();           // P1Y2M
Period.ofWeeks(2);                          // P14D

Period age = Period.between(LocalDate.of(2000, 5, 20), LocalDate.of(2024, 3, 10));
// P23Y9M19D
age.getYears();     // 23
age.getMonths();    // 9
age.getDays();      // 19

LocalDate.now().plus(Period.ofYears(1));
```

`getMonths()` chỉ là **phần tháng**, không phải tổng số tháng. Tổng số tháng dùng `toTotalMonths()` hoặc `ChronoUnit.MONTHS.between`.

Tính tuổi:

```java
int age = Period.between(birthDate, LocalDate.now()).getYears();
```

---

## 3.2 Duration

`Duration` là khoảng thời gian **chính xác** theo giây và nano giây. Dùng với `LocalTime`, `LocalDateTime`, `Instant`.

```java
Duration d = Duration.ofMinutes(135);           // PT2H15M
Duration.ofDays(1);                             // PT24H: luôn đúng 24 giờ
Duration.ofSeconds(90).plusMillis(500);

Duration work = Duration.between(LocalTime.of(9, 0), LocalTime.of(17, 30));
work.toMinutes();           // 510
work.toHours();             // 8

Duration.ofSeconds(3725).toHoursPart();         // 1
Duration.ofSeconds(3725).toMinutesPart();       // 2
```

Đo thời gian chạy:

```java
Instant start = Instant.now();
doWork();
Duration elapsed = Duration.between(start, Instant.now());
log.info("Xong sau {} ms", elapsed.toMillis());
```

| | `Period` | `Duration` |
|---|---|---|
| Đơn vị | Năm, tháng, ngày | Giây, nano |
| Dùng với | `LocalDate` | `LocalTime`, `LocalDateTime`, `Instant` |
| "1 ngày" | Một ngày lịch, có thể 23 hoặc 25 giờ khi đổi giờ mùa hè | Đúng 24 giờ |
| `toString` | `P1Y2M10D` | `PT2H15M` |

Cấu hình Spring Boot dùng `Duration` cho timeout: `spring.mvc.async.request-timeout=30s`.

---

## 3.3 ChronoUnit.between

Cần **tổng** số đơn vị giữa hai thời điểm:

```java
ChronoUnit.DAYS.between(LocalDate.of(2024, 1, 1), LocalDate.of(2024, 12, 31));     // 365
ChronoUnit.MONTHS.between(start, end);
ChronoUnit.HOURS.between(dt1, dt2);
ChronoUnit.MINUTES.between(t1, t2);

start.until(end, ChronoUnit.DAYS);          // cách viết tương đương
```

`between` đếm số đơn vị **trọn vẹn**, bỏ phần lẻ. Từ 09:00 tới 10:59 là 1 giờ.

| Cần | Dùng |
|---|---|
| Tuổi, thời hạn "1 năm 2 tháng" | `Period.between` |
| Tổng số ngày, số tháng | `ChronoUnit.X.between` |
| Thời gian chạy, timeout | `Duration.between` |

---

## 3.4 DateTimeFormatter

`DateTimeFormatter` chuyển ngày giờ thành chuỗi và ngược lại. Bất biến, an toàn giữa thread:

```java
private static final DateTimeFormatter VN = DateTimeFormatter.ofPattern("dd/MM/yyyy HH:mm");

LocalDateTime dt = LocalDateTime.of(2024, 3, 9, 14, 5);
dt.format(VN);                              // "09/03/2024 14:05"
LocalDateTime.parse("09/03/2024 14:05", VN);    // 2024-03-09T14:05
```

Formatter có sẵn theo chuẩn ISO:

```java
DateTimeFormatter.ISO_LOCAL_DATE;           // 2024-03-09
DateTimeFormatter.ISO_LOCAL_DATE_TIME;      // 2024-03-09T14:05:00
DateTimeFormatter.ISO_INSTANT;              // 2024-03-09T07:05:00Z
```

Định dạng theo ngôn ngữ:

```java
DateTimeFormatter.ofPattern("EEEE, dd MMMM yyyy", Locale.forLanguageTag("vi-VN"))
// thứ trong tuần và tên tháng bằng tiếng Việt
```

Trong backend, API nên dùng **ISO-8601** cho JSON. Định dạng kiểu `dd/MM/yyyy` thuộc về giao diện, để frontend xử lý.

---

## 3.5 Ký hiệu định dạng

| Ký hiệu | Ý nghĩa | Ví dụ |
|---|---|---|
| `yyyy` | Năm | `2024` |
| `MM` | Tháng hai chữ số | `03` |
| `MMM`, `MMMM` | Tên tháng ngắn, đầy đủ | `Mar`, `March` |
| `dd` | Ngày trong tháng | `09` |
| `HH` | Giờ 0 tới 23 | `14` |
| `hh` | Giờ 1 tới 12 | `02` |
| `a` | SA hoặc CH, AM hoặc PM | `PM` |
| `mm` | **Phút** | `05` |
| `ss` | Giây | `30` |
| `SSS` | Mili giây | `123` |
| `E`, `EEEE` | Thứ trong tuần | `Sat`, `Saturday` |
| `VV` | Tên múi giờ | `Asia/Ho_Chi_Minh` |
| `XXX` | Độ lệch | `+07:00` |
| `'T'` | Ký tự nguyên văn đặt trong nháy đơn | `T` |

Phân biệt chữ hoa và thường rất quan trọng.

---

## 3.6 Bẫy định dạng

```java
DateTimeFormatter.ofPattern("YYYY-MM-dd").format(LocalDate.of(2024, 12, 30));
// "2025-12-30": YYYY là năm theo TUẦN, không phải năm lịch!

DateTimeFormatter.ofPattern("yyyy-mm-dd").format(LocalDateTime.of(2024, 3, 9, 14, 5));
// "2024-05-09": mm là PHÚT, không phải tháng

DateTimeFormatter.ofPattern("hh:mm").format(LocalTime.of(14, 5));
// "02:05": hh là giờ 12, thiếu a thì không biết sáng hay chiều
```

| Sai | Đúng | Ý nghĩa của bản sai |
|---|---|---|
| `YYYY` | `yyyy` | Năm theo tuần ISO, khác năm lịch ở vài ngày cuối và đầu năm |
| `mm` cho tháng | `MM` | Phút |
| `DD` | `dd` | Ngày trong **năm** |
| `hh` không có `a` | `HH` | Giờ 1 tới 12 |

Bẫy `YYYY` nguy hiểm vì chỉ sai vài ngày cuối tháng 12, test thường không phát hiện. Nhiều hệ thống lớn từng gặp lỗi này.

---

## 3.7 Phân tích chuỗi

```java
LocalDate.parse("2024-03-09");                      // ISO
LocalDate.parse("2024-3-9");
// DateTimeParseException: Text '2024-3-9' could not be parsed at index 5

LocalDate.parse("9/3/2024", DateTimeFormatter.ofPattern("d/M/yyyy"));   // một hoặc hai chữ số
```

Dữ liệu từ người dùng luôn có thể sai, phải bắt exception:

```java
public Optional<LocalDate> tryParse(String text) {
    try {
        return Optional.of(LocalDate.parse(text, VN_DATE));
    } catch (DateTimeParseException e) {
        return Optional.empty();
    }
}
```

Mặc định formatter dùng chế độ `SMART`: `31/04/2024` được chỉnh thành `30/04/2024` thay vì báo lỗi. Muốn kiểm tra chặt dùng `ResolverStyle.STRICT`, khi đó phải dùng `uuuu` thay cho `yyyy`:

```java
DateTimeFormatter strict = DateTimeFormatter.ofPattern("dd/MM/uuuu")
        .withResolverStyle(ResolverStyle.STRICT);
```

Trong Spring, `@DateTimeFormat(pattern = "dd/MM/yyyy")` cho tham số request và `@JsonFormat` cho field JSON làm việc này tự động.

---

## 3.8 Câu hỏi ôn tập

1. `Period` và `Duration` khác nhau thế nào? Mỗi loại dùng với class nào?
2. Tính tuổi từ ngày sinh thế nào?
3. `Period.between(...).getMonths()` có phải tổng số tháng không?
4. Đếm số ngày giữa hai ngày thế nào?
5. Vì sao `DateTimeFormatter` khai báo `static final` được?
6. `YYYY`, `mm`, `hh` gây lỗi gì?
7. Phân tích chuỗi ngày do người dùng nhập an toàn thế nào?
8. API JSON nên dùng định dạng ngày nào?
