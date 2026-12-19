# 4. Đồng thời và khóa

## Mục lục

1. [Thí nghiệm bán hàng đồng thời](#41-thí-nghiệm-bán-hàng-đồng-thời)
2. [Đọc rồi ghi: mất cập nhật](#42-đọc-rồi-ghi-mất-cập-nhật)
3. [Cách 1: UPDATE nguyên tử](#43-cách-1-update-nguyên-tử)
4. [Cách 2: SELECT FOR UPDATE](#44-cách-2-select-for-update)
5. [Cách 3: khóa lạc quan với cột version](#45-cách-3-khóa-lạc-quan-với-cột-version)
6. [Chờ khóa và timeout](#46-chờ-khóa-và-timeout)
7. [Chọn cách nào](#47-chọn-cách-nào)
8. [Câu hỏi ôn tập](#48-câu-hỏi-ôn-tập)

---

## 4.1 Thí nghiệm bán hàng đồng thời

Tồn kho ban đầu 1000. Bốn luồng, mỗi luồng có kết nối riêng, mỗi luồng bán 100 lần, mỗi lần bán 1 sản phẩm trong một giao dịch. Kết quả đúng phải là 1000 - 400 = 600.

Bốn luồng mô phỏng bốn request đồng thời tới máy chủ. Thời gian in ra dưới đây là của một lần chạy trên một máy, chỉ dùng để so sánh tương đối.

---

## 4.2 Đọc rồi ghi: mất cập nhật

```java
long q;
try (ResultSet rs = c.prepareStatement("SELECT qty FROM stock WHERE id = 1").executeQuery()) {
    rs.next(); q = rs.getLong(1);
}
ps = c.prepareStatement("UPDATE stock SET qty = ? WHERE id = 1");
ps.setLong(1, q - 1);     // tính trong Java rồi ghi đè
```

Kết quả thật:

```text
read in Java, then UPDATE SET qty = ?: sold 400, stock 1000 -> 899 (expected 600) in 208 ms
```

```text
luồng 1:  đọc 900 ─────── ghi 899 ──
luồng 2:  ── đọc 900 ─────────── ghi 899 ──     ◄─ ghi đè, một lần bán biến mất
```

Bán 400 lần nhưng tồn kho chỉ giảm 101. Mỗi giao dịch đều hợp lệ khi xét riêng, nhưng hai giao dịch đọc cùng một giá trị cũ rồi ghi đè lên nhau. Lỗi không ném exception nào, chỉ lộ ra khi đối soát số liệu.

---

## 4.3 Cách 1: UPDATE nguyên tử

Để cơ sở dữ liệu tự tính trên giá trị hiện tại:

```sql
UPDATE stock SET qty = qty - 1 WHERE id = 1 AND qty >= 1
```

```text
atomic UPDATE SET qty = qty - 1: sold 400, stock 1000 -> 600 (expected 600) in 122 ms
```

Đúng và nhanh nhất. Điều kiện `qty >= 1` chặn bán quá tồn kho: hết hàng thì `executeUpdate` trả về 0, code dựa vào đó để báo "hết hàng".

---

## 4.4 Cách 2: SELECT FOR UPDATE

Khi cần đọc giá trị, xử lý logic trong Java, rồi mới ghi, khóa dòng ngay lúc đọc:

```sql
SELECT qty FROM stock WHERE id = 1 FOR UPDATE
```

```text
SELECT ... FOR UPDATE, then UPDATE: sold 400, stock 1000 -> 600 (expected 600) in 405 ms
```

Giao dịch khác muốn đọc `FOR UPDATE` hoặc sửa dòng đó phải chờ tới khi giao dịch giữ khóa commit hoặc rollback. Đúng, nhưng chậm hơn vì các luồng xếp hàng. Phải tắt autocommit, nếu không khóa được nhả ngay sau câu `SELECT`. Kết quả thật khi kết nối 1 chạy `SELECT ... FOR UPDATE` rồi kết nối 2 sửa cùng dòng, `LOCK_TIMEOUT=500`:

```text
autoCommit=true: other connection updated after 11 ms
autoCommit=false: other connection blocked, HYT00 after 543 ms
```

---

## 4.5 Cách 3: khóa lạc quan với cột version

Không khóa khi đọc. Khi ghi, kiểm tra dòng chưa bị ai sửa kể từ lúc đọc:

```sql
SELECT qty, version FROM stock WHERE id = 1;
UPDATE stock SET qty = ?, version = version + 1 WHERE id = 1 AND version = ?;
```

Nếu giao dịch khác đã sửa, `version` đã tăng, câu `UPDATE` trả về 0. Code đọc lại và thử lại. Kết quả thật, hai lần chạy:

```text
optimistic: stock 1000 -> 600, version=400, conflicts retried=405
optimistic: stock 1000 -> 600, version=400, conflicts retried=379
```

Kết quả đúng. Số lần xung đột phải thử lại thay đổi giữa các lần chạy, và rất cao vì thí nghiệm cố tình cho bốn luồng tranh nhau đúng một dòng. Khóa lạc quan hợp với dữ liệu ít tranh chấp, ví dụ hai người hiếm khi sửa cùng một hồ sơ cùng lúc.

---

## 4.6 Chờ khóa và timeout

Kết nối 1 sửa dòng và chưa commit. Kết nối 2 sửa cùng dòng với `LOCK_TIMEOUT=500` mili giây. Kết quả thật:

```text
second connection waits for row lock, after 524 ms: JdbcSQLTimeoutException SQLState=HYT00
```

Giao dịch giữ khóa càng lâu, các request khác chờ càng lâu. Quy tắc: giữ giao dịch **ngắn**, không gọi API bên ngoài, không chờ người dùng nhập liệu khi đang giữ khóa.

---

## 4.7 Chọn cách nào

| Cách | Đúng | Thời gian trong thí nghiệm | Dùng khi |
|---|---|---|---|
| Đọc rồi ghi | Sai: 899 | 208 ms | Không bao giờ, khi có đồng thời |
| `UPDATE` nguyên tử | Đúng | 122 ms | Phép tính đơn giản: cộng, trừ, đặt giá trị |
| `SELECT ... FOR UPDATE` | Đúng | 405 ms | Logic phức tạp cần đọc trước khi ghi, tranh chấp cao |
| Khóa lạc quan | Đúng | Thử lại khi xung đột | Tranh chấp thấp, thao tác do người dùng chỉnh sửa |

---

## 4.8 Câu hỏi ôn tập

1. Mất cập nhật là gì? Vì sao không có exception nào?
2. Trong thí nghiệm, vì sao bán 400 lần mà tồn kho chỉ giảm 101?
3. Viết câu `UPDATE` trừ tồn kho an toàn, không cho tồn kho âm.
4. `SELECT ... FOR UPDATE` hoạt động thế nào? Vì sao phải tắt autocommit?
5. Khóa lạc quan phát hiện xung đột bằng cách nào? Hợp với tình huống nào?
6. Vì sao giao dịch nên ngắn?
