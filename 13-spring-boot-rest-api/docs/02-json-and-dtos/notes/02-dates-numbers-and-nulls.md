# 2. Ngày giờ, số và null

## Mục lục

1. [Các kiểu ngày giờ thành JSON thế nào](#21-các-kiểu-ngày-giờ-thành-json-thế-nào)
2. [Chọn kiểu ngày giờ cho API](#22-chọn-kiểu-ngày-giờ-cho-api)
3. [Múi giờ khi đọc vào](#23-múi-giờ-khi-đọc-vào)
4. [@JsonFormat](#24-jsonformat)
5. [Tiền và số thực](#25-tiền-và-số-thực)
6. [Số lớn và JavaScript](#26-số-lớn-và-javascript)
7. [Giá trị null](#27-giá-trị-null)
8. [Câu hỏi ôn tập](#28-câu-hỏi-ôn-tập)

---

## 2.1 Các kiểu ngày giờ thành JSON thế nào

Cùng một thời điểm 9 giờ 30 sáng ngày 22 tháng 12 năm 2026 tại Hà Nội, biểu diễn bằng nhiều kiểu:

```java
LocalDateTime ldt = LocalDateTime.of(2026, 12, 22, 9, 30);
ZonedDateTime z = ldt.atZone(ZoneId.of("Asia/Ho_Chi_Minh"));
```

Kết quả thật:

| Kiểu Java | JSON |
|---|---|
| `LocalDate` | `"2026-12-22"` |
| `LocalDateTime` | `"2026-12-22T09:30:00"` |
| `Instant` | `"2026-12-22T02:30:00Z"` |
| `OffsetDateTime` | `"2026-12-22T09:30:00+07:00"` |
| `ZonedDateTime` | `"2026-12-22T09:30:00+07:00"` |
| `java.util.Date` | `"2026-12-22T02:30:00.000+00:00"` |
| `Duration` 90 phút | `"PT1H30M"` |

Mọi kiểu đều ra chuỗi theo chuẩn **ISO 8601**, không phải con số. Đó là nhờ Spring Boot tắt `WRITE_DATES_AS_TIMESTAMPS` và có sẵn module `jackson-datatype-jsr310`. Phần 00 đã cho thấy mất module này thì `LocalDate` gây lỗi 500.

---

## 2.2 Chọn kiểu ngày giờ cho API

| Dữ liệu | Kiểu Java | Ví dụ JSON |
|---|---|---|
| Ngày không có giờ: ngày sinh, ngày giao hàng | `LocalDate` | `"2026-12-25"` |
| Một thời điểm: lúc tạo đơn, lúc thanh toán | `Instant` hoặc `OffsetDateTime` | `"2026-12-22T02:30:00Z"` |
| Giờ địa phương không gắn thời điểm: giờ mở cửa | `LocalTime` | `"08:00:00"` |
| Khoảng thời gian | `Duration` | `"PT1H30M"` |

`LocalDateTime` **không** có múi giờ. `"2026-12-22T09:30:00"` gửi cho một client ở Tokyo là 9 giờ 30 theo giờ nào? Không ai biết. Với thời điểm xảy ra sự kiện, dùng `Instant` hoặc `OffsetDateTime`, giống bài học về `TIMESTAMP WITH TIME ZONE` ở module 00-sql.

---

## 2.3 Múi giờ khi đọc vào

```java
public record DateIn(LocalDate date, OffsetDateTime at, Instant instant) {}
```

Gửi thời điểm kèm múi `+07:00`. Kết quả thật:

```text
> curl -X POST localhost:8080/json/date-in -H "Content-Type: application/json" \
       -d '{"date":"2026-12-22","at":"2026-12-22T09:30:00+07:00","instant":"2026-12-22T02:30:00Z"}'
{"date":"2026-12-22","at":"2026-12-22T02:30:00Z","instant":"2026-12-22T02:30:00Z"}
```

Client gửi `09:30+07:00`, server trả lại `02:30Z`. Vẫn **cùng một thời điểm**, nhưng múi giờ gốc đã mất: Jackson mặc định quy mọi `OffsetDateTime` đọc vào về múi giờ của nó, là UTC. Nếu nghiệp vụ cần biết người dùng đặt hàng lúc mấy giờ địa phương, lưu múi giờ thành một trường riêng, hoặc tắt hành vi này:

```properties
spring.jackson.deserialization.adjust-dates-to-context-time-zone=false
```

Sai định dạng thì 400. Kết quả thật khi gửi `"deliveryDate":"25/12/2026"` cho trường `LocalDate`:

```text
Resolved [HttpMessageNotReadableException: JSON parse error: Cannot deserialize value of type
`java.time.LocalDate` from String "25/12/2026": ... Text '25/12/2026' could not be parsed at index 0]
```

---

## 2.4 @JsonFormat

Đổi định dạng cho một trường:

```java
@JsonFormat(pattern = "dd/MM/yyyy") LocalDate vnDate
```

Kết quả thật: `"vnDate":"22/12/2026"`.

Có thể dùng, nhưng hãy cân nhắc: API là hợp đồng giữa các chương trình, không phải màn hình cho người đọc. Định dạng ISO được mọi ngôn ngữ đọc được ngay. Việc hiển thị `22/12/2026` là việc của giao diện.

---

## 2.5 Tiền và số thực

```java
public record Money(BigDecimal price, double ratio, ...) {}
new Money(new BigDecimal("1999000.50"), 0.1 + 0.2, ...)
```

Kết quả thật:

```text
{"price":1999000.50,"ratio":0.30000000000000004,...}
```

- `BigDecimal` giữ nguyên số chữ số thập phân `.50`. Dùng cho tiền, như `DECIMAL` trong SQL.
- `double` mang theo sai số nhị phân `0.30000000000000004`. Không dùng cho tiền.

Với tiền Việt Nam không có phần lẻ, `long` theo đơn vị đồng cũng được. Quan trọng là thống nhất và không dùng `double`.

---

## 2.6 Số lớn và JavaScript

Java `long` có 64 bit. JavaScript lưu mọi số bằng số thực 64 bit, chỉ chính xác tới `2^53 - 1` là `9007199254740991`. Server trả về số lớn hơn, kết quả thật:

```text
{"bigId":9007199254740993}
```

Phía JavaScript đọc chuỗi JSON đó, kết quả thật trên Node.js:

```text
> JSON.parse('{"bigId":9007199254740993}').bigId
9007199254740992
```

Số id đã **sai lệch 1 mà không có lỗi nào**. Giao diện dùng id này để gọi `GET /orders/9007199254740992` sẽ lấy nhầm bản ghi hoặc nhận 404. Id tự tăng hiếm khi lớn tới vậy, nhưng id sinh theo thuật toán Snowflake hay số tài khoản thì có.

Cách xử lý: trả số lớn dưới dạng chuỗi.

```java
@JsonFormat(shape = JsonFormat.Shape.STRING) Long bigIdAsString
```

Kết quả thật:

```text
{"bigId":9007199254740993,"bigIdAsString":"9007199254740993"}
```

---

## 2.7 Giá trị null

Mặc định trường `null` vẫn được ghi: `"note":null`. Ba lựa chọn:

| Cách | Phạm vi |
|---|---|
| `spring.jackson.default-property-inclusion=non_null` | Toàn ứng dụng |
| `@JsonInclude(JsonInclude.Include.NON_NULL)` trên class | Một class |
| `@JsonInclude(NON_EMPTY)` | Bỏ cả chuỗi rỗng, danh sách rỗng |

Giữ hay bỏ `null` đều được, miễn thống nhất. Giữ `null` giúp client thấy rõ cấu trúc. Bỏ `null` làm JSON gọn hơn. Một nguyên tắc nên theo: **danh sách không bao giờ là `null`**, hãy trả `[]`, để client không phải kiểm tra hai trường hợp.

Khi đọc vào, `null` cũng có bẫy riêng với kiểu nguyên thủy, xem ghi chú 4.

---

## 2.8 Câu hỏi ôn tập

1. `LocalDate`, `LocalDateTime`, `Instant` trở thành chuỗi JSON thế nào?
2. Vì sao không nên dùng `LocalDateTime` cho thời điểm tạo đơn hàng?
3. Client gửi `"2026-12-22T09:30:00+07:00"` vào trường `OffsetDateTime`. Server trả lại gì? Thông tin nào bị mất?
4. Vì sao không dùng `double` cho tiền?
5. Server trả id `9007199254740993`. Giao diện JavaScript nhận được số nào? Sửa thế nào?
6. Nêu ba cách bỏ trường `null` khỏi JSON. Danh sách rỗng nên trả `null` hay `[]`?
