# 4. Đọc kết quả lớn

## Mục lục

1. [Xử lý từng dòng thay vì gom hết](#41-xử-lý-từng-dòng-thay-vì-gom-hết)
2. [fetchSize](#42-fetchsize)
3. [Phân trang với OFFSET](#43-phân-trang-với-offset)
4. [Phân trang theo khóa](#44-phân-trang-theo-khóa)
5. [Timeout truy vấn](#45-timeout-truy-vấn)
6. [Chỉ lấy cột cần thiết](#46-chỉ-lấy-cột-cần-thiết)
7. [Câu hỏi ôn tập](#47-câu-hỏi-ôn-tập)

---

## 4.1 Xử lý từng dòng thay vì gom hết

Xuất 200 000 dòng nhật ký ra file: đọc dòng nào ghi dòng đó, không gom vào `List` rồi mới ghi.

```java
try (ResultSet rs = st.executeQuery("SELECT id, msg FROM log_line")) {
    while (rs.next()) writer.write(rs.getLong(1) + "," + rs.getString(2) + "\n");
}
```

Kết quả thật khi chỉ đếm số dòng đọc được theo cách này:

```text
streamed rows: 200000
```

Gom vào `List` thì bộ nhớ tăng theo số dòng. Xử lý từng dòng thì bộ nhớ ứng dụng gần như không đổi, miễn là driver không tự tải hết kết quả về trước.

---

## 4.2 fetchSize

`fetchSize` gợi ý cho driver số dòng lấy về trong mỗi round-trip khi duyệt `ResultSet`:

```java
st.setFetchSize(1000);
```

Kết quả thật khi đọc 200 000 dòng qua H2 TCP server:

```text
default fetchSize=100
fetchSize=10    rows=200000  1656 ms
fetchSize=100   rows=200000   570 ms
fetchSize=1000  rows=200000   412 ms
fetchSize=5000  rows=200000   309 ms
```

| fetchSize | Round-trip để đọc 200 000 dòng | Bộ nhớ mỗi lần |
|---|---|---|
| Nhỏ | Nhiều, chậm | Ít |
| Lớn | Ít, nhanh | Nhiều |

Với H2 nhúng, `getFetchSize()` trả về 0 và không có round-trip nào để tiết kiệm. Đây chỉ là **gợi ý**: mỗi driver xử lý khác nhau, và một số driver chỉ đọc dần khi thỏa điều kiện riêng. Đọc tài liệu driver bạn dùng trước khi dựa vào nó để tiết kiệm bộ nhớ.

---

## 4.3 Phân trang với OFFSET

Giao diện hiển thị từng trang, không phải toàn bộ bảng:

```sql
SELECT id, msg FROM log_line ORDER BY id LIMIT ? OFFSET ?
```

```text
page LIMIT 3 OFFSET 10 -> ids [11, 12, 13]
```

Luôn có `ORDER BY`: không có nó, cơ sở dữ liệu không hứa thứ tự nào, các trang có thể trùng hoặc sót dòng.

---

## 4.4 Phân trang theo khóa

`OFFSET 990000` buộc cơ sở dữ liệu đi qua và bỏ đi 990 000 dòng. Thay vào đó, nhớ khóa cuối cùng của trang trước:

```sql
SELECT id, msg FROM log_line WHERE id > ? ORDER BY id LIMIT ?
```

Kết quả thật trên bảng 1 000 000 dòng, `id` là khóa chính:

```text
start=10 OFFSET -> [11, 12, 13] 0.12 ms | WHERE id > ? -> [11, 12, 13] 0.15 ms
start=990000 OFFSET -> [990001, 990002, 990003] 84.51 ms | WHERE id > ? -> [990001, 990002, 990003] 0.25 ms
```

Trang đầu hai cách như nhau. Trang sâu, phân trang theo khóa vẫn nhanh vì nhảy thẳng tới vị trí nhờ chỉ mục. Đổi lại, không nhảy được tới "trang 500" tùy ý, chỉ đi tới trang kế. Hợp với cuộn vô hạn và xuất dữ liệu theo đợt.

---

## 4.5 Timeout truy vấn

Một câu truy vấn quá nặng có thể chạy mãi, giữ kết nối và làm request treo. Đặt giới hạn bằng giây:

```java
st.setQueryTimeout(1);
```

Kết quả thật với câu truy vấn nặng có chủ đích:

```text
setQueryTimeout(1): after 1010 ms JdbcSQLTimeoutException SQLState=57014
```

Đặt timeout hợp lý cho truy vấn từ request người dùng. Báo cáo chạy nền có thể cần timeout dài hơn.

---

## 4.6 Chỉ lấy cột cần thiết

`SELECT *` lấy cả các cột lớn như mô tả dài, ảnh, JSON mà màn hình không dùng tới, tốn băng thông và bộ nhớ ở mọi dòng. Liệt kê đúng các cột cần, đồng thời code đọc theo nhãn cũng rõ ràng hơn.

---

## 4.7 Câu hỏi ôn tập

1. Vì sao nên xử lý từng dòng thay vì gom vào `List`?
2. `fetchSize` là gì? Trong thí nghiệm, tăng từ 10 lên 1000 thì thời gian thay đổi thế nào?
3. Vì sao phân trang phải có `ORDER BY`?
4. Vì sao `OFFSET` lớn chậm? Phân trang theo khóa khắc phục thế nào và đánh đổi gì?
5. Đặt timeout cho truy vấn bằng method nào? Lỗi trả về SQLState gì trong H2?
6. Vì sao không nên dùng `SELECT *` trong code ứng dụng?
