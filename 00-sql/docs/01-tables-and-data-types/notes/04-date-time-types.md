# 4. Kiểu ngày giờ

## Mục lục

1. [Bốn kiểu ngày giờ](#41-bốn-kiểu-ngày-giờ)
2. [Viết giá trị ngày giờ](#42-viết-giá-trị-ngày-giờ)
3. [Múi giờ](#43-múi-giờ)
4. [Cộng trừ ngày tháng](#44-cộng-trừ-ngày-tháng)
5. [Tách thành phần với EXTRACT](#45-tách-thành-phần-với-extract)
6. [Lọc theo ngày đúng cách](#46-lọc-theo-ngày-đúng-cách)
7. [Giờ hiện tại](#47-giờ-hiện-tại)
8. [Câu hỏi ôn tập](#48-câu-hỏi-ôn-tập)

---

## 4.1 Bốn kiểu ngày giờ

| Kiểu | Lưu | Ví dụ | Dùng cho | Kiểu Java tương ứng |
|---|---|---|---|---|
| `DATE` | Ngày | `2024-02-29` | Ngày sinh, ngày đặt hàng | `LocalDate` |
| `TIME` | Giờ trong ngày | `13:45:00` | Giờ mở cửa | `LocalTime` |
| `TIMESTAMP` | Ngày và giờ, **không** múi giờ | `2024-02-29 13:45:00` | Lịch hẹn theo giờ địa phương | `LocalDateTime` |
| `TIMESTAMP WITH TIME ZONE` | Ngày, giờ và độ lệch múi giờ | `2024-02-29 13:45:00+07:00` | Thời điểm sự kiện: tạo đơn, thanh toán | `OffsetDateTime` |

Kết quả thật khi lưu cùng một thời điểm vào bốn cột:

```text
D          | T        | TS                    | TZ
-----------+----------+-----------------------+-----------------------
2024-02-29 | 13:45:00 | 2024-02-29 13:45:00.0 | 2024-02-29T13:45+07:00
(1 row)
```

---

## 4.2 Viết giá trị ngày giờ

Dạng chuẩn là `YYYY-MM-DD` cho ngày và `HH:MI:SS` cho giờ. Viết kèm từ khóa kiểu để rõ ràng:

```sql
DATE '2024-02-29'
TIME '13:45:00'
TIMESTAMP '2024-02-29 13:45:00'
TIMESTAMP WITH TIME ZONE '2024-02-29 13:45:00+07:00'
```

Ngày không tồn tại bị từ chối. Kết quả thật:

```text
> INSERT INTO event (d) VALUES (DATE '2023-02-29')
ERROR 22007: Cannot parse "DATE" constant "2023-02-29"
> INSERT INTO event (d) VALUES ('2024-13-01')
ERROR 22007: Cannot parse "DATE" constant "2024-13-01"
> INSERT INTO event (d) VALUES ('2024-03-01')
rows affected: 1
```

Năm 2023 không nhuận nên không có ngày 29 tháng 2. Chuỗi `'2024-03-01'` không ghi `DATE` vẫn được H2 tự chuyển. Tránh các dạng phụ thuộc vùng miền như `01/03/2024`: không ai biết đó là mùng 1 tháng 3 hay mùng 3 tháng 1.

---

## 4.3 Múi giờ

`TIMESTAMP` không múi giờ chỉ là "con số trên đồng hồ". Cùng giá trị `2024-02-29 13:45` ở Hà Nội và ở London là hai thời điểm cách nhau 7 tiếng.

`TIMESTAMP WITH TIME ZONE` lưu kèm độ lệch nên chuyển được sang múi giờ khác. Kết quả thật:

```text
> SELECT tz AT TIME ZONE 'UTC' AS in_utc FROM event WHERE tz IS NOT NULL
IN_UTC
------------------
2024-02-29T06:45Z
(1 row)
```

13:45 giờ Việt Nam, UTC+7, là 06:45 UTC. Chữ `Z` nghĩa là UTC.

| Quy ước | Cách làm |
|---|---|
| Thời điểm xảy ra sự kiện | `TIMESTAMP WITH TIME ZONE`, hoặc `TIMESTAMP` với quy ước toàn hệ thống luôn lưu UTC |
| Lịch theo giờ địa phương của người dùng | `TIMESTAMP` cộng một cột riêng lưu tên múi giờ, ví dụ `Asia/Ho_Chi_Minh` |
| Ngày không cần giờ | `DATE` |

Lỗi kinh điển: máy chủ ứng dụng và máy chủ cơ sở dữ liệu đặt múi giờ khác nhau, giờ lưu vào cột `TIMESTAMP` bị lệch vài tiếng mà không ai báo lỗi.

---

## 4.4 Cộng trừ ngày tháng

Kết quả thật:

```text
> SELECT d + 1 AS next_day FROM event WHERE d = DATE '2024-02-29'
NEXT_DAY
----------
2024-03-01
(1 row)
> SELECT DATEADD(MONTH, 1, DATE '2024-01-31') AS plus_month, DATE '2024-01-31' + INTERVAL '1' MONTH AS plus_interval
PLUS_MONTH | PLUS_INTERVAL
-----------+--------------
2024-02-29 | 2024-02-29
(1 row)
> SELECT DATEDIFF(DAY, DATE '2024-01-01', DATE '2024-03-01') AS days, DATE '2024-03-01' - DATE '2024-01-01' AS diff
DAYS | DIFF
-----+------------------
60   | INTERVAL '60' DAY
(1 row)
```

| Cách viết | Chuẩn | Ghi chú |
|---|---|---|
| `d + INTERVAL '1' MONTH` | Có | PostgreSQL, H2 |
| `DATEADD(MONTH, 1, d)` | Không | H2, SQL Server |
| `DATE_ADD(d, INTERVAL 1 MONTH)` | Không | MySQL |
| `d1 - d2` | Có | Ra khoảng thời gian, `INTERVAL` |
| `DATEDIFF(DAY, d1, d2)` | Không | H2, SQL Server; MySQL có `DATEDIFF` với thứ tự tham số khác |

Cộng một tháng vào 31 tháng 1 ra **29 tháng 2**, ngày cuối của tháng sau, không phải 2 tháng 3. Nghiệp vụ tính kỳ hạn theo tháng cần test các ngày cuối tháng.

---

## 4.5 Tách thành phần với EXTRACT

Ngày 15 tháng 6 năm 2024 là thứ Bảy. Kết quả thật:

```text
> SELECT EXTRACT(YEAR FROM DATE '2024-06-15') AS y, EXTRACT(MONTH FROM DATE '2024-06-15') AS m, EXTRACT(DOW FROM DATE '2024-06-15') AS dow, EXTRACT(ISO_DAY_OF_WEEK FROM DATE '2024-06-15') AS iso_dow
Y    | M | DOW | ISO_DOW
-----+---+-----+--------
2024 | 6 | 7   | 6
(1 row)
```

H2 đánh số `DOW` từ Chủ nhật là 1, nên thứ Bảy là 7. Chuẩn ISO đánh số từ thứ Hai là 1, thứ Bảy là 6. Cách đánh số thứ trong tuần khác nhau giữa các hệ: luôn thử với một ngày đã biết trước khi viết báo cáo theo thứ.

Lấy phần ngày của một `TIMESTAMP` bằng `CAST`. Kết quả thật:

```text
> SELECT CAST(TIMESTAMP '2024-06-15 23:59:59.999' AS DATE) AS only_date
ONLY_DATE
----------
2024-06-15
(1 row)
```

---

## 4.6 Lọc theo ngày đúng cách

Bảng có một sự kiện lúc `2024-02-29 13:45`. Tìm các sự kiện trong ngày 29 tháng 2. Kết quả thật:

```text
> SELECT COUNT(*) FROM event WHERE ts BETWEEN DATE '2024-02-29' AND DATE '2024-02-29'
COUNT(*)
--------
0
(1 row)
> SELECT COUNT(*) FROM event WHERE ts >= DATE '2024-02-29' AND ts < DATE '2024-03-01'
COUNT(*)
--------
1
(1 row)
```

`DATE '2024-02-29'` được hiểu là `2024-02-29 00:00:00`. `BETWEEN` hai mốc đó chỉ bắt đúng nửa đêm, bỏ sót mọi giờ khác trong ngày.

Mẫu an toàn cho mọi khoảng thời gian: **mốc đầu bao gồm, mốc cuối loại trừ**.

```sql
WHERE ts >= DATE '2024-02-01' AND ts < DATE '2024-03-01'   -- cả tháng 2
```

Mẫu này đúng với mọi độ chính xác của giờ, không phải đoán `23:59:59.999` hay `.999999`, và còn dùng được chỉ mục trên cột `ts`, phần 09.

---

## 4.7 Giờ hiện tại

| Hàm | Trả về |
|---|---|
| `CURRENT_DATE` | Ngày hiện tại |
| `LOCALTIMESTAMP` | Ngày giờ hiện tại, không múi giờ |
| `CURRENT_TIMESTAMP` | Ngày giờ hiện tại, có múi giờ |

Trên H2, trong cùng một giao dịch các hàm trên trả cùng một giá trị cho mọi câu lệnh. Thí nghiệm: chèn hai dòng với `CURRENT_TIMESTAMP` trong cùng giao dịch, giữa hai lần chèn chạy một truy vấn đếm ba triệu số, rồi chèn dòng thứ ba ở giao dịch sau. Kết quả thật:

```text
> SELECT COUNT(DISTINCT t) AS distinct_in_tx FROM ts WHERE n IN (1, 2)
DISTINCT_IN_TX
--------------
1
(1 row)
> SELECT COUNT(DISTINCT t) AS distinct_all FROM ts
DISTINCT_ALL
------------
2
(1 row)
```

Nhờ vậy các dòng ghi trong cùng giao dịch có cùng thời điểm. Giao dịch học ở phần 10.

Dùng làm giá trị mặc định cho cột thời điểm tạo:

```sql
created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
```

---

## 4.8 Câu hỏi ôn tập

1. Chọn kiểu cho: ngày sinh, giờ mở cửa, thời điểm thanh toán, lịch hẹn khám bệnh.
2. `TIMESTAMP` và `TIMESTAMP WITH TIME ZONE` khác nhau thế nào? Kiểu Java tương ứng?
3. Vì sao không nên viết ngày dạng `01/03/2024`?
4. Cộng một tháng vào ngày 31 tháng 1 ra gì?
5. Vì sao `ts BETWEEN DATE '2024-02-29' AND DATE '2024-02-29'` ra 0 dòng? Viết lại cho đúng.
6. `DOW` của thứ Bảy trên H2 là bao nhiêu? Vì sao phải kiểm tra trên hệ của mình?
