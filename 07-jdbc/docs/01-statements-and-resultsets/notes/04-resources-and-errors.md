# 4. Tài nguyên và lỗi

## Mục lục

1. [Vòng đời của ba đối tượng](#41-vòng-đời-của-ba-đối-tượng)
2. [Dùng lại Statement đóng ResultSet cũ](#42-dùng-lại-statement-đóng-resultset-cũ)
3. [Không trả ResultSet ra ngoài method](#43-không-trả-resultset-ra-ngoài-method)
4. [Lỗi vi phạm ràng buộc](#44-lỗi-vi-phạm-ràng-buộc)
5. [Xử lý SQLException](#45-xử-lý-sqlexception)
6. [Câu hỏi ôn tập](#46-câu-hỏi-ôn-tập)

---

## 4.1 Vòng đời của ba đối tượng

```text
Connection ────────────────────────────────┐
   Statement ──────────────────────┐       │
      ResultSet ───────┐           │       │
      mở, đọc, đóng ───┘           │       │
   đóng Statement ─────────────────┘       │
đóng Connection ───────────────────────────┘
```

Kết quả thật khi đóng đối tượng cha trước rồi hỏi `isClosed()` của đối tượng con với H2:

```text
after Statement.close: rs.isClosed=true
after Connection.close: st.isClosed=false rs.isClosed=false
```

Đóng `Statement` thì `ResultSet` của nó đóng theo. Nhưng sau khi đóng `Connection`, H2 vẫn báo `Statement` và `ResultSet` chưa đóng. Vì vậy đừng trông chờ vào việc đóng dây chuyền: khai báo cả ba trong try-with-resources để mỗi đối tượng được đóng tường minh, sớm nhất có thể.

---

## 4.2 Dùng lại Statement đóng ResultSet cũ

Một `Statement` chỉ giữ **một** `ResultSet` mở tại một thời điểm. Chạy câu truy vấn mới trên cùng `Statement` thì `ResultSet` trước đó bị đóng. Kết quả thật:

```text
first ResultSet closed after reusing Statement: true
```

Lỗi hay gặp: duyệt danh sách đơn hàng, trong vòng lặp lại dùng chính `Statement` đó để truy vấn khách hàng. Kết quả thật khi làm như vậy, vòng lặp ngoài dừng ngay ở lần gọi `next()` kế tiếp:

```text
outer loop next(): The object is already closed [90007-240]
```

Cách sửa: dùng `Statement` riêng cho truy vấn bên trong, hoặc tốt hơn là `JOIN`, phần 04.

---

## 4.3 Không trả ResultSet ra ngoài method

```java
// SAI: kết nối đã đóng khi method trả về, ResultSet không đọc được nữa
ResultSet findAll() throws SQLException {
    try (Connection c = ds.getConnection(); Statement st = c.createStatement()) {
        return st.executeQuery("SELECT * FROM customer");
    }
}
```

`ResultSet` gắn với kết nối, nên phải đọc xong **bên trong** khối try. Đọc ra `List` các object rồi trả danh sách đó. Phần 06 gom việc này vào một row mapper.

---

## 4.4 Lỗi vi phạm ràng buộc

Ràng buộc trong bảng là tuyến phòng thủ cuối cùng cho dữ liệu đúng. Kết quả thật khi vi phạm:

```text
duplicate key: JdbcSQLIntegrityConstraintViolationException SQLState=23505 errorCode=23505
NOT NULL: SQLState=23502 errorCode=23502
CHECK violated: SQLState=23513
```

| SQLState | Ràng buộc | Ví dụ |
|---|---|---|
| `23505` | `PRIMARY KEY`, `UNIQUE` | Email đã tồn tại |
| `23502` | `NOT NULL` | Thiếu tên |
| `23513` | `CHECK` | Số dư âm |

Cả ba thuộc nhóm `23`, vi phạm toàn vẹn dữ liệu. Ba mã này lấy từ H2; các cơ sở dữ liệu khác có thể dùng mã riêng trong nhóm `23`, nên khi đổi cơ sở dữ liệu hãy chạy lại thí nghiệm.

---

## 4.5 Xử lý SQLException

`SQLException` là checked exception. Nguyên tắc:

| Nên | Không nên |
|---|---|
| Để exception đi lên, hoặc bọc thành exception có ý nghĩa nghiệp vụ, phần 06 | `catch` rồi chỉ `printStackTrace` và chạy tiếp |
| Ghi log kèm SQLState | Trả thông báo lỗi SQL gốc cho người dùng cuối |
| Phân loại theo SQLState | So sánh chuỗi `getMessage()` |

Thông báo lỗi SQL thường chứa tên bảng, tên cột, đôi khi cả dữ liệu. Đưa nó ra giao diện là để lộ cấu trúc cơ sở dữ liệu.

---

## 4.6 Câu hỏi ôn tập

1. Đóng `Statement` thì `ResultSet` của nó ra sao? Có nên trông chờ đóng dây chuyền từ `Connection` không?
2. Chạy truy vấn thứ hai trên cùng `Statement` thì `ResultSet` đầu tiên ra sao?
3. Vì sao không được trả `ResultSet` ra ngoài method?
4. Kể ba SQLState vi phạm ràng buộc trong H2 và ý nghĩa.
5. Vì sao không nên đưa thông báo lỗi SQL gốc cho người dùng?
6. Nên phân loại lỗi theo SQLState hay theo chuỗi thông báo?
