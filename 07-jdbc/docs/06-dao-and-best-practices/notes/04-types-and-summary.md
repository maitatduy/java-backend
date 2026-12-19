# 4. Kiểu dữ liệu và tổng kết

## Mục lục

1. [Tiền: DECIMAL và BigDecimal](#41-tiền-decimal-và-bigdecimal)
2. [Ngày giờ và múi giờ](#42-ngày-giờ-và-múi-giờ)
3. [Bảng ánh xạ kiểu nên dùng](#43-bảng-ánh-xạ-kiểu-nên-dùng)
4. [Tổng kết module](#44-tổng-kết-module)
5. [Câu hỏi ôn tập](#45-câu-hỏi-ôn-tập)

---

## 4.1 Tiền: DECIMAL và BigDecimal

`double` lưu số theo hệ nhị phân, không biểu diễn chính xác được 0,1. Kết quả thật:

```text
double 0.1 + 0.2 = 0.30000000000000004, BigDecimal = 0.3
Java double sum of ten 0.1 = 0.9999999999999999
SUM of ten 0.1: DOUBLE=1.0 DECIMAL=1.00
```

Cộng mười lần 0,1 bằng `double` trong Java ra 0,9999999999999999. Trong thí nghiệm, `SUM` của H2 trên cột `DOUBLE` lại ra đúng 1.0, nhưng đó là may mắn của cách cộng trong lần chạy này, không phải điều được bảo đảm. Cột `DECIMAL(12,2)` cho 1.00 chính xác theo thiết kế.

| Tầng | Kiểu cho tiền |
|---|---|
| Cơ sở dữ liệu | `DECIMAL(p, s)`, ví dụ `DECIMAL(12,2)` |
| JDBC | `getBigDecimal`, `setBigDecimal` |
| Java | `BigDecimal`, tạo từ chuỗi `new BigDecimal("0.1")` |

---

## 4.2 Ngày giờ và múi giờ

Thêm cùng thời điểm 9 giờ 30 ngày 19 tháng 12 năm 2026, giờ Việt Nam, vào hai loại cột. Kết quả thật:

```text
TIMESTAMP -> 2026-12-19T09:30, WITH TIME ZONE -> 2026-12-19T09:30+07:00 = 2026-12-19T02:30:00Z
```

| Kiểu cột | Kiểu Java | Lưu gì |
|---|---|---|
| `DATE` | `LocalDate` | Chỉ ngày: ngày sinh, ngày hết hạn |
| `TIMESTAMP` | `LocalDateTime` | Ngày giờ không kèm múi giờ |
| `TIMESTAMP WITH TIME ZONE` | `OffsetDateTime` | Ngày giờ kèm độ lệch, quy được về một thời điểm duy nhất |

Cột `TIMESTAMP` chỉ lưu `09:30`. Đọc lên không biết đó là 9 giờ 30 ở Hà Nội hay ở London. Với thời điểm sự kiện như lúc tạo đơn hàng, hoặc dùng `TIMESTAMP WITH TIME ZONE`, hoặc quy ước mọi giá trị đều ở UTC và tuân thủ ở mọi nơi trong hệ thống.

Đọc ghi bằng `getObject(..., LocalDate.class)` và `setObject`, tránh `java.sql.Date`, `java.sql.Timestamp` của API cũ.

---

## 4.3 Bảng ánh xạ kiểu nên dùng

| Dữ liệu | Cột SQL | Java | Đọc |
|---|---|---|---|
| Id | `BIGINT` tự tăng | `long`, `Long` khi chưa có | `getLong` |
| Số có thể `NULL` | `INT` | `Integer` | `getObject(..., Integer.class)` |
| Tiền | `DECIMAL(12,2)` | `BigDecimal` | `getBigDecimal` |
| Chuỗi | `VARCHAR(n)` | `String` | `getString` |
| Trạng thái | `VARCHAR` lưu tên enum | `enum` | `Enum.valueOf(getString(...))` |
| Ngày | `DATE` | `LocalDate` | `getObject(..., LocalDate.class)` |
| Thời điểm | `TIMESTAMP WITH TIME ZONE` | `OffsetDateTime` | `getObject(..., OffsetDateTime.class)` |
| Đúng sai | `BOOLEAN` | `boolean` | `getBoolean` |

---

## 4.4 Tổng kết module

| Phần | Ý chính | Một câu cần nhớ |
|---|---|---|
| 00 Nhập môn | JDBC là bộ interface, driver cài đặt | Luôn đóng `Connection` |
| 01 Statement và ResultSet | Ba method thực thi, con trỏ, getter | `getInt` với `NULL` trả 0 |
| 02 PreparedStatement | Tách lệnh khỏi dữ liệu | Không bao giờ ghép chuỗi SQL |
| 03 Giao dịch | Autocommit, rollback, khóa | Đọc rồi ghi đè là mất cập nhật |
| 04 Batch và hiệu năng | Round-trip, batch, N+1 | Đo trên môi trường có mạng |
| 05 Connection pool | Mượn và trả kết nối | `close()` là trả về pool |
| 06 DAO và thực hành tốt | Gom truy cập dữ liệu, ánh xạ, exception | Giao dịch gắn với một kết nối |

Các framework như Spring JDBC, JPA, Hibernate tự động hóa rất nhiều thứ trong bảng trên. Hiểu tầng JDBC giúp biết framework đang làm gì thay bạn, và đọc được lỗi khi nó không làm như bạn nghĩ.

---

## 4.5 Câu hỏi ôn tập

1. Vì sao không dùng `double` cho tiền? Cho ví dụ cụ thể.
2. Tạo `BigDecimal` cho 0,1 thế nào cho đúng?
3. So sánh cột `TIMESTAMP` và `TIMESTAMP WITH TIME ZONE` qua thí nghiệm.
4. Lưu thời điểm tạo đơn hàng bằng kiểu cột nào?
5. Vì sao nên lưu enum bằng tên?
6. Mỗi phần trong module có một câu cần nhớ. Nhắc lại bảy câu đó.
