# 2. LocalDate, LocalTime, LocalDateTime

## Mục lục

1. [Tạo object](#21-tạo-object)
2. [Đọc thành phần](#22-đọc-thành-phần)
3. [Cộng và trừ](#23-cộng-và-trừ)
4. [Bẫy cuối tháng](#24-bẫy-cuối-tháng)
5. [with và TemporalAdjusters](#25-with-và-temporaladjusters)
6. [So sánh](#26-so-sánh)
7. [Chuyển đổi giữa các kiểu](#27-chuyển-đổi-giữa-các-kiểu)
8. [Câu hỏi ôn tập](#28-câu-hỏi-ôn-tập)

---

## 2.1 Tạo object

```java
LocalDate today = LocalDate.now();
LocalDate d = LocalDate.of(2024, 3, 9);
LocalDate d2 = LocalDate.of(2024, Month.MARCH, 9);
LocalDate d3 = LocalDate.parse("2024-03-09");               // ISO
LocalDate d4 = LocalDate.ofYearDay(2024, 100);              // ngày thứ 100 của năm

LocalTime t = LocalTime.of(14, 5);                          // 14:05
LocalTime t2 = LocalTime.parse("14:05:30");
LocalTime.MIDNIGHT;  LocalTime.NOON;

LocalDateTime dt = LocalDateTime.of(2024, 3, 9, 14, 5);
LocalDateTime dt2 = LocalDateTime.parse("2024-03-09T14:05");
LocalDateTime dt3 = d.atTime(9, 30);                        // ghép ngày và giờ
LocalDateTime dt4 = d.atStartOfDay();                       // 2024-03-09T00:00
```

`now()` dùng múi giờ mặc định của máy chạy. Ứng dụng chạy trên server ở múi giờ khác có thể cho ngày khác. Xem ghi chú 4 về `Clock` và múi giờ.

---

## 2.2 Đọc thành phần

```java
LocalDate d = LocalDate.of(2024, 1, 31);
d.getYear();            // 2024
d.getMonth();           // JANUARY, enum Month
d.getMonthValue();      // 1
d.getDayOfMonth();      // 31
d.getDayOfWeek();       // WEDNESDAY, enum DayOfWeek
d.getDayOfYear();       // 31
d.lengthOfMonth();      // 31
d.isLeapYear();         // true: 2024 là năm nhuận

LocalTime t = LocalTime.of(14, 5, 30);
t.getHour();  t.getMinute();  t.getSecond();
```

`DayOfWeek` có `getValue()` từ 1 là thứ Hai tới 7 là Chủ nhật, theo chuẩn ISO.

Kiểm tra cuối tuần:

```java
boolean weekend = d.getDayOfWeek() == DayOfWeek.SATURDAY
               || d.getDayOfWeek() == DayOfWeek.SUNDAY;
```

---

## 2.3 Cộng và trừ

```java
LocalDate d = LocalDate.of(2024, 2, 28);
d.plusDays(1);              // 2024-02-29: năm nhuận
d.plusWeeks(2);
d.plusMonths(1);
d.minusYears(1);
d.plus(3, ChronoUnit.DECADES);
d.plus(Period.ofMonths(6));

LocalTime.of(23, 30).plusHours(2);      // 01:30: quay vòng qua nửa đêm, ngày không đổi
LocalDateTime.of(2024, 3, 9, 23, 30).plusHours(2);     // 2024-03-10T01:30: sang ngày mới
```

Chú ý `LocalTime` không có ngày nên cộng giờ chỉ quay vòng. Cần biết đã sang ngày mới thì dùng `LocalDateTime`.

Mọi method trả về object **mới**, nhớ gán lại.

---

## 2.4 Bẫy cuối tháng

Cộng tháng vào ngày 31 cho kết quả **ngày cuối của tháng đích** nếu tháng đó ngắn hơn:

```java
LocalDate d = LocalDate.of(2024, 1, 31);
d.plusMonths(1);                    // 2024-02-29
d.plusMonths(1).plusMonths(1);      // 2024-03-29: không về lại 31!
d.plusMonths(2);                    // 2024-03-31
```

Cộng hai lần một tháng **khác** cộng một lần hai tháng. Hệ quả với nghiệp vụ:

- Gia hạn gói cước hằng tháng: tính từ **ngày gốc** cộng `n` tháng, không cộng dồn từ kết quả kỳ trước.
- Cần "ngày cuối tháng" thì dùng `TemporalAdjusters.lastDayOfMonth()`, không dựa vào số 31.

```java
LocalDate start = LocalDate.of(2024, 1, 31);
for (int i = 1; i <= 3; i++) {
    LocalDate renew = start.plusMonths(i);      // 02-29, 03-31, 04-30: đúng
}
```

---

## 2.5 with và TemporalAdjusters

`with` tạo bản sao với một thành phần thay đổi:

```java
LocalDate d = LocalDate.of(2024, 1, 31);
d.withDayOfMonth(1);        // 2024-01-01
d.withMonth(6);             // 2024-06-30: tháng 6 chỉ có 30 ngày
d.withYear(2025);
```

`TemporalAdjusters` có sẵn các phép điều chỉnh hay dùng:

```java
import static java.time.temporal.TemporalAdjusters.*;

d.with(firstDayOfMonth());                  // 2024-01-01
d.with(lastDayOfMonth());                   // 2024-01-31
d.with(firstDayOfNextMonth());
d.with(lastDayOfYear());
LocalDate.of(2024, 3, 9).with(next(DayOfWeek.MONDAY));        // 2024-03-11
d.with(nextOrSame(DayOfWeek.FRIDAY));
d.with(firstInMonth(DayOfWeek.MONDAY));     // thứ Hai đầu tiên của tháng
d.with(previous(DayOfWeek.SUNDAY));
```

Tự viết adjuster, ví dụ ngày làm việc tiếp theo:

```java
TemporalAdjuster nextWorkingDay = t -> {
    LocalDate date = LocalDate.from(t).plusDays(1);
    while (date.getDayOfWeek().getValue() >= 6) date = date.plusDays(1);
    return date;
};
d.with(nextWorkingDay);
```

Truncate để bỏ phần nhỏ:

```java
LocalDateTime.of(2024, 3, 9, 14, 5).truncatedTo(ChronoUnit.HOURS);     // 2024-03-09T14:00
```

---

## 2.6 So sánh

```java
LocalDate a = LocalDate.of(2024, 3, 9);
LocalDate b = LocalDate.of(2024, 3, 10);

a.isBefore(b);          // true
a.isAfter(b);           // false
a.isEqual(b);           // false
a.equals(b);
a.compareTo(b);         // số âm

!d.isBefore(start) && !d.isAfter(end)      // d nằm trong đoạn [start, end]
```

Không dùng `==` để so sánh ngày, đây là object.

Các class đều `Comparable` nên sắp xếp, `max`, `TreeMap` dùng trực tiếp được:

```java
orders.sort(Comparator.comparing(Order::getOrderDate));
LocalDate latest = Collections.max(dates);
```

---

## 2.7 Chuyển đổi giữa các kiểu

```java
LocalDateTime dt = LocalDateTime.of(2024, 3, 9, 14, 5);
dt.toLocalDate();               // 2024-03-09
dt.toLocalTime();               // 14:05

LocalDate d = LocalDate.of(2024, 3, 9);
d.atTime(LocalTime.NOON);
d.atStartOfDay();

YearMonth ym = YearMonth.from(d);       // 2024-03
ym.lengthOfMonth();                     // 31
YearMonth.of(2024, 2).lengthOfMonth();  // 29
ym.atEndOfMonth();                      // 2024-03-31
Year.of(2100).isLeap();                 // false: chia hết cho 100 nhưng không cho 400
MonthDay.of(2, 29);                     // --02-29, dùng cho sinh nhật hằng năm
```

Truy vấn "mọi đơn trong ngày" với cột kiểu ngày giờ:

```java
LocalDateTime from = day.atStartOfDay();
LocalDateTime to = day.plusDays(1).atStartOfDay();
// WHERE created_at >= from AND created_at < to
```

Dùng nửa khoảng `[from, to)` thay cho `<= 23:59:59` để không bỏ sót phần nano giây.

---

## 2.8 Câu hỏi ôn tập

1. Nêu bốn cách tạo `LocalDate`.
2. `LocalTime.of(23, 30).plusHours(2)` cho kết quả gì? Với `LocalDateTime` thì sao?
3. `LocalDate.of(2024, 1, 31).plusMonths(1).plusMonths(1)` cho kết quả gì? Vì sao khác `plusMonths(2)`?
4. Lấy ngày cuối tháng, thứ Hai tiếp theo thế nào?
5. Kiểm tra một ngày nằm trong đoạn `[start, end]` thế nào?
6. Tạo khoảng truy vấn cho mọi bản ghi trong một ngày thế nào?
7. `YearMonth`, `MonthDay` dùng khi nào?
