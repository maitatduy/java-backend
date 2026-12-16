# 1. Tổng quan java.time

## Mục lục

1. [Vấn đề của Date và Calendar](#11-vấn-đề-của-date-và-calendar)
2. [Gói java.time](#12-gói-javatime)
3. [Chọn class nào](#13-chọn-class-nào)
4. [Nguyên tắc thiết kế](#14-nguyên-tắc-thiết-kế)
5. [Quy ước đặt tên method](#15-quy-ước-đặt-tên-method)
6. [Câu hỏi ôn tập](#16-câu-hỏi-ôn-tập)

---

## 1.1 Vấn đề của Date và Calendar

Trước Java 8, xử lý ngày giờ dùng `java.util.Date`, `java.util.Calendar` và `java.text.SimpleDateFormat`. Chúng có nhiều lỗi thiết kế:

| Vấn đề | Ví dụ |
|---|---|
| **Thay đổi được** | `date.setTime(...)` sửa object đang được chia sẻ ở nơi khác |
| Tháng **bắt đầu từ 0** | `new GregorianCalendar(2024, 1, 1)` là **tháng 2** |
| Năm tính từ 1900 | `new Date(124, 0, 1)` là năm 2024 |
| Tên gây hiểu nhầm | `Date` thật ra là một **thời điểm** có cả giờ, không phải ngày |
| `SimpleDateFormat` không an toàn giữa thread | Dùng chung một instance trong nhiều request cho kết quả sai |
| Không có kiểu "chỉ ngày", "chỉ giờ" | Ngày sinh phải lưu kèm giờ 00:00 và múi giờ |
| Múi giờ lẫn lộn | `toString` dùng múi giờ máy chạy |

```java
Date d = new Date();
someMethod(d);          // someMethod có thể gọi d.setTime(0): d của bạn bị đổi
```

Java 8 thêm gói **`java.time`**, dựa trên thư viện Joda-Time, giải quyết toàn bộ các vấn đề trên. Code mới **không dùng** `Date`, `Calendar`, `SimpleDateFormat`.

---

## 1.2 Gói java.time

| Class | Biểu diễn | Ví dụ |
|---|---|---|
| `LocalDate` | Ngày, không giờ, không múi giờ | `2024-03-09` |
| `LocalTime` | Giờ trong ngày | `14:05:30` |
| `LocalDateTime` | Ngày và giờ, không múi giờ | `2024-03-09T14:05` |
| `ZonedDateTime` | Ngày giờ kèm múi giờ có tên | `2024-03-09T14:05+07:00[Asia/Ho_Chi_Minh]` |
| `OffsetDateTime` | Ngày giờ kèm độ lệch UTC | `2024-03-09T14:05+07:00` |
| `Instant` | Một **thời điểm** trên trục thời gian, theo UTC | `2024-03-09T07:05:00Z` |
| `Duration` | Khoảng thời gian theo giây, nano | `PT2H15M` |
| `Period` | Khoảng thời gian theo năm, tháng, ngày | `P1Y2M10D` |
| `ZoneId`, `ZoneOffset` | Múi giờ, độ lệch | `Asia/Ho_Chi_Minh`, `+07:00` |
| `DateTimeFormatter` | Định dạng và phân tích chuỗi | `dd/MM/yyyy` |
| `YearMonth`, `Year`, `MonthDay` | Một phần của ngày | `2024-02`, `--02-29` |
| `DayOfWeek`, `Month` | Enum | `MONDAY`, `MARCH` |

Gói phụ: `java.time.format` cho định dạng, `java.time.temporal` cho `ChronoUnit`, `TemporalAdjusters`.

---

## 1.3 Chọn class nào

```text
Cần một thời điểm tuyệt đối, như lúc tạo đơn hàng, lúc đăng nhập?
├── Có  -> Instant         lưu database, log, so sánh trước sau
│          hiển thị cho người dùng thì đổi sang ZonedDateTime theo múi giờ của họ
└── Không, là khái niệm theo lịch:
     ├── Chỉ ngày: ngày sinh, ngày lễ, hạn nộp            -> LocalDate
     ├── Chỉ giờ: giờ mở cửa, giờ báo thức hằng ngày        -> LocalTime
     ├── Ngày và giờ "trên đồng hồ treo tường", múi giờ ngầm hiểu -> LocalDateTime
     └── Ngày giờ ở một múi giờ cụ thể: lịch họp quốc tế    -> ZonedDateTime
```

| Tình huống | Class |
|---|---|
| Ngày sinh | `LocalDate` |
| Giờ mở cửa cửa hàng | `LocalTime` |
| Thời điểm tạo bản ghi | `Instant` |
| Lịch hẹn của khách ở Hà Nội | `LocalDateTime` hoặc `ZonedDateTime` |
| Thời gian chạy của một tác vụ | `Duration` |
| Thời hạn hợp đồng 1 năm 6 tháng | `Period` |
| Tháng của báo cáo | `YearMonth` |

---

## 1.4 Nguyên tắc thiết kế

**Bất biến**: mọi class đều bất biến và an toàn giữa thread. Method "sửa" trả về object **mới**:

```java
LocalDate d = LocalDate.of(2024, 1, 31);
d.plusDays(1);              // kết quả bị bỏ đi
System.out.println(d);      // 2024-01-31: d không đổi

d = d.plusDays(1);          // phải gán lại
```

Lỗi quên gán lại rất phổ biến. IDE thường cảnh báo "result of method call ignored".

**Tháng đánh số từ 1**, có enum `Month`:

```java
LocalDate.of(2024, 3, 9);
LocalDate.of(2024, Month.MARCH, 9);
```

**Kiểm tra giá trị hợp lệ**, ném `DateTimeException`:

```java
LocalDate.of(2023, 2, 29);
// DateTimeException: Invalid date 'February 29' as '2023' is not a leap year
```

**Không có constructor public**: tạo bằng factory method `of`, `now`, `parse`.

**`toString` theo chuẩn ISO-8601**: `2024-03-09`, `2024-03-09T14:05`, `PT2H15M`. Đây cũng là định dạng chuẩn trong JSON.

`DateTimeFormatter` cũng bất biến, khai báo `static final` dùng chung an toàn, khác hẳn `SimpleDateFormat`.

---

## 1.5 Quy ước đặt tên method

Mọi class trong `java.time` dùng chung bộ tiền tố:

| Tiền tố | Ý nghĩa | Ví dụ |
|---|---|---|
| `of` | Tạo từ các thành phần | `LocalDate.of(2024, 3, 9)` |
| `now` | Thời điểm hiện tại | `LocalDate.now()` |
| `parse` | Tạo từ chuỗi | `LocalDate.parse("2024-03-09")` |
| `get` | Đọc thành phần | `getYear()`, `getDayOfWeek()` |
| `is` | Kiểm tra | `isBefore`, `isLeapYear` |
| `with` | Bản sao với một thành phần đổi | `withDayOfMonth(1)` |
| `plus`, `minus` | Cộng, trừ | `plusDays(7)` |
| `to` | Chuyển sang kiểu khác | `toLocalDate()`, `toInstant()` |
| `at` | Kết hợp thêm thông tin | `date.atTime(9, 0)`, `ldt.atZone(zone)` |
| `format` | Thành chuỗi | `date.format(formatter)` |

Học một class là đoán được cách dùng các class còn lại.

---

## 1.6 Câu hỏi ôn tập

1. Nêu bốn vấn đề của `Date`, `Calendar`, `SimpleDateFormat`.
2. `LocalDate`, `LocalDateTime`, `Instant`, `ZonedDateTime` khác nhau thế nào?
3. Lưu ngày sinh, thời điểm tạo đơn hàng, giờ mở cửa bằng class nào?
4. Vì sao `d.plusDays(1);` không đổi `d`?
5. `LocalDate.of(2023, 2, 29)` cho kết quả gì?
6. Vì sao `DateTimeFormatter` khai báo `static final` dùng chung được còn `SimpleDateFormat` thì không?
7. Tiền tố `with`, `at`, `to` có ý nghĩa gì?
