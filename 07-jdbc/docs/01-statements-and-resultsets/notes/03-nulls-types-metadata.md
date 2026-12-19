# 3. NULL, kiểu dữ liệu và metadata

## Mục lục

1. [Cái bẫy của getInt với NULL](#31-cái-bẫy-của-getint-với-null)
2. [wasNull và getObject](#32-wasnull-và-getobject)
3. [Ngày giờ với java.time](#33-ngày-giờ-với-javatime)
4. [ResultSetMetaData](#34-resultsetmetadata)
5. [Câu hỏi ôn tập](#35-câu-hỏi-ôn-tập)

---

## 3.1 Cái bẫy của getInt với NULL

`getInt` trả về kiểu nguyên thủy `int`, không thể là `null`. Khi cột là `NULL`, nó trả về **0**. Kết quả thật với hai khách hàng, một người có 0 điểm, một người chưa có điểm:

```text
An: getInt=0 wasNull=false getObject=0
Binh: getInt=0 wasNull=true getObject=null
```

Chỉ nhìn `getInt` thì không phân biệt được "0 điểm" với "chưa có dữ liệu". Tương tự, `getLong`, `getDouble` trả 0, `getBoolean` trả `false`.

`getString`, `getBigDecimal`, `getObject` trả về đối tượng nên trả `null` đúng như cột.

---

## 3.2 wasNull và getObject

Hai cách phân biệt:

```java
// Cách 1: gọi wasNull ngay sau getter
int p = rs.getInt("points");
boolean missing = rs.wasNull();

// Cách 2: đọc thẳng ra wrapper
Integer points = rs.getObject("points", Integer.class);   // null nếu cột NULL
```

`wasNull` chỉ áp dụng cho getter **vừa gọi gần nhất**, nên phải gọi ngay sau. Cách 2 gọn hơn và hợp với `record` có field kiểu `Integer`.

| Cột có thể NULL | Nên dùng |
|---|---|
| Số nguyên | `getObject(..., Integer.class)` hoặc `Long.class` |
| Tiền | `getBigDecimal`, tự trả `null` |
| Chuỗi | `getString`, tự trả `null` |

---

## 3.3 Ngày giờ với java.time

Từ JDBC 4.2, `getObject` nhận class của `java.time`:

```java
LocalDate created = rs.getObject("created", LocalDate.class);
```

Kết quả thật:

```text
created=2026-01-15
getObject(LocalDate)=2026-12-19, legacy getDate class=java.sql.Date
```

`getDate`, `getTimestamp` là API cũ, trả về `java.sql.Date`, `java.sql.Timestamp`. Code mới nên dùng `LocalDate`, `LocalDateTime`, `OffsetDateTime`. Phần 06 bàn về múi giờ.

---

## 3.4 ResultSetMetaData

`ResultSetMetaData` cho biết số cột, nhãn, kiểu của kết quả, hữu ích khi viết công cụ in bảng hoặc xuất CSV cho câu SQL bất kỳ:

```java
ResultSetMetaData md = rs.getMetaData();
for (int i = 1; i <= md.getColumnCount(); i++)
    System.out.print(md.getColumnLabel(i) + ":" + md.getColumnTypeName(i) + " ");
```

Kết quả thật:

```text
columns: ID:INTEGER NAME:CHARACTER VARYING EMAIL:CHARACTER VARYING POINTS:INTEGER VIP:BOOLEAN CREATED:DATE BALANCE:DECIMAL
```

H2 lưu tên không đặt trong dấu nháy kép dưới dạng **chữ hoa**: bảng tạo với `name` hiện ra là `NAME`. `VARCHAR` hiện ra với tên chuẩn `CHARACTER VARYING`.

---

## 3.5 Câu hỏi ôn tập

1. `getInt` trả về gì khi cột là `NULL`?
2. Có mấy cách phân biệt 0 và `NULL`? Viết code cho mỗi cách.
3. `wasNull` áp dụng cho getter nào?
4. Đọc cột `DATE` thành `LocalDate` thế nào?
5. `ResultSetMetaData` dùng vào việc gì?
6. Vì sao metadata của H2 in tên cột bằng chữ hoa?
