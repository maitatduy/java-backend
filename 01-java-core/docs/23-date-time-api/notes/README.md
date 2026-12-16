# Notes: Date Time API

Ghi chú chi tiết cho phần 23-date-time-api, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Tổng quan java.time](01-date-time-overview.md) | Vấn đề của `Date` và `Calendar`, các class chính của `java.time`, nguyên tắc thiết kế |
| 2 | [LocalDate, LocalTime, LocalDateTime](02-local-date-and-time.md) | Tạo, đọc thành phần, cộng trừ, `with`, so sánh, cuối tháng, `TemporalAdjusters` |
| 3 | [Khoảng thời gian và định dạng](03-period-duration-and-formatting.md) | `Period`, `Duration`, `ChronoUnit.between`, `DateTimeFormatter`, bẫy `YYYY`, `mm`, `hh` |
| 4 | [Múi giờ và thực hành tốt](04-time-zones-and-best-practices.md) | `Instant`, `ZonedDateTime`, `OffsetDateTime`, giờ mùa hè, lưu database, JSON, `Clock` cho test |
| 5 | [Thực hành](05-practice.md) | Các file nên viết, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Tổng quan, ngày giờ local, mục 1 đến 10 |
| `images/02-page.png` | Khoảng thời gian, định dạng, múi giờ, mục 11 đến 20 |

## Kiến thức cần có trước

- [static và final](../../14-static-and-final/notes/README.md): object bất biến, factory method.
- [Exception](../../15-exceptions/notes/README.md): `DateTimeParseException`.
- [Enum và record](../../17-enums-and-records/notes/README.md): `DayOfWeek`, `Month`, `ChronoUnit` là enum.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Thử các phép tính ngày trong jshell, đặc biệt cuối tháng, năm nhuận và đổi múi giờ.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
