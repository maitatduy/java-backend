# 2. Đọc ResultSet

## Mục lục

1. [ResultSet là một con trỏ](#21-resultset-là-một-con-trỏ)
2. [Đọc theo nhãn và theo chỉ số](#22-đọc-theo-nhãn-và-theo-chỉ-số)
3. [Alias và cột tính toán](#23-alias-và-cột-tính-toán)
4. [Một dòng hoặc không có dòng nào](#24-một-dòng-hoặc-không-có-dòng-nào)
5. [Chọn getter theo kiểu cột](#25-chọn-getter-theo-kiểu-cột)
6. [Câu hỏi ôn tập](#26-câu-hỏi-ôn-tập)

---

## 2.1 ResultSet là một con trỏ

```text
          ┌────┬───────┬─────────┐
 trước ──►│    │       │         │   ◄─ vị trí ban đầu
          ├────┼───────┼─────────┤
 next() ─►│ 1  │ An    │ an@x.vn │   true
 next() ─►│ 2  │ Binh  │ null    │   true
 next() ─►│ 3  │ Chi   │ chi@x.vn│   true
 next() ─►│    hết dòng          │   false
          └──────────────────────┘
```

`ResultSet` không phải danh sách nằm sẵn trong bộ nhớ. Nó là con trỏ đứng trên một dòng tại một thời điểm. `next()` chuyển sang dòng kế và báo còn dòng hay không. Mặc định chỉ đi tới, không quay lại được.

---

## 2.2 Đọc theo nhãn và theo chỉ số

```java
while (rs.next()) {
    int id = rs.getInt("id");          // theo nhãn cột
    String name = rs.getString(2);     // theo chỉ số, bắt đầu từ 1
}
```

| Cách | Ưu điểm | Nhược điểm |
|---|---|---|
| Theo nhãn | Dễ đọc, không lệ thuộc thứ tự cột | Gõ sai nhãn chỉ lộ lúc chạy |
| Theo chỉ số | Gọn | Thêm cột vào `SELECT` là đọc nhầm cột |

Chỉ số bắt đầu từ **1**, không phải 0. Nhãn không phân biệt hoa thường. Kết quả thật khi gõ sai nhãn:

```text
typo nme: Column "nme" not found [42122-240]
```

Nên dùng nhãn và viết rõ danh sách cột trong `SELECT` thay cho `SELECT *`.

---

## 2.3 Alias và cột tính toán

Cột tính toán như `points * 2` không có tên tự nhiên, nên đặt alias bằng `AS`:

```java
ResultSet rs = st.executeQuery(
    "SELECT name AS customer_name, points * 2 AS doubled FROM customer WHERE id = 1");
rs.next();
rs.getString("customer_name");   // An
rs.getInt("doubled");            // 240
```

Kết quả thật:

```text
alias: An 240, by index: An
```

Tham số của `getString(String)` có tên là `columnLabel`: chuẩn JDBC đọc theo **nhãn**, tức alias nếu có. Thí nghiệm cho thấy H2 vẫn chấp nhận tên gốc `name` sau khi đã đặt alias, nhưng đừng dựa vào hành vi đó vì nó tùy driver.

---

## 2.4 Một dòng hoặc không có dòng nào

Truy vấn theo khóa chính trả về một dòng hoặc không có dòng nào. Dùng `if` thay cho `while`:

```java
try (ResultSet rs = st.executeQuery("SELECT name FROM customer WHERE id = 42")) {
    if (rs.next()) return rs.getString(1);
    return null;      // phần 06 dùng Optional
}
```

Đọc cột khi `next()` đã trả `false` là lỗi. Kết quả thật:

```text
no row: next()=false
getString without row: No data is available [2000-240]
```

---

## 2.5 Chọn getter theo kiểu cột

| Kiểu SQL | Getter | Kiểu Java |
|---|---|---|
| `INT` | `getInt` | `int` |
| `BIGINT` | `getLong` | `long` |
| `VARCHAR` | `getString` | `String` |
| `BOOLEAN` | `getBoolean` | `boolean` |
| `DECIMAL` | `getBigDecimal` | `BigDecimal` |
| `DATE` | `getObject(..., LocalDate.class)` | `LocalDate` |
| `TIMESTAMP` | `getObject(..., LocalDateTime.class)` | `LocalDateTime` |

Driver tự chuyển đổi khi có thể, ví dụ `getDouble` trên cột `DECIMAL`, nhưng có thể mất độ chính xác. Kết quả thật với cột `DECIMAL(12,2)`:

```text
balance=1500000.50 getDouble=1500000.5
```

Ghi chú 3 bàn về `NULL` và các kiểu ngày giờ.

---

## 2.6 Câu hỏi ôn tập

1. Ban đầu con trỏ `ResultSet` đứng ở đâu?
2. Chỉ số cột bắt đầu từ mấy?
3. So sánh đọc theo nhãn và theo chỉ số.
4. Vì sao nên đặt alias cho cột tính toán?
5. Truy vấn theo khóa chính nên dùng `if` hay `while`?
6. Cột `DECIMAL` nên đọc bằng getter nào?
