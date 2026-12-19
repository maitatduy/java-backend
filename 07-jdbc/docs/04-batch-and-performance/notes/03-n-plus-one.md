# 3. Truy vấn N+1

## Mục lục

1. [N+1 là gì](#31-n1-là-gì)
2. [Đo thật](#32-đo-thật)
3. [Sửa bằng JOIN](#33-sửa-bằng-join)
4. [Sửa bằng IN](#34-sửa-bằng-in)
5. [Nhận diện N+1](#35-nhận-diện-n1)
6. [Câu hỏi ôn tập](#36-câu-hỏi-ôn-tập)

---

## 3.1 N+1 là gì

Hiển thị 2000 đơn hàng kèm tên khách hàng:

```java
ResultSet orders = st.executeQuery("SELECT id, customer_id, total FROM orders");   // 1 câu
while (orders.next()) {
    ps.setInt(1, orders.getInt("customer_id"));
    ResultSet c = ps.executeQuery();      // "SELECT name FROM customer WHERE id = ?": N câu
    ...
}
```

Một câu lấy danh sách, rồi **mỗi dòng** thêm một câu nữa. Tổng N+1 câu, N+1 round-trip. Với 10 dòng khi phát triển thì không ai để ý. Với 2000 dòng trên dữ liệu thật thì trang chậm hẳn.

---

## 3.2 Đo thật

Qua H2 TCP server, 1000 khách hàng, 2000 đơn hàng. Kết quả thật, hai lần chạy:

```text
2000 orders: N+1 queries=2001 266 ms, JOIN queries=1 8 ms, same data=true
2000 orders: N+1 queries=2001 334 ms, JOIN queries=1 6 ms, same data=true
```

Cùng một dữ liệu, `JOIN` nhanh hơn khoảng 30 tới 50 lần. Máy chủ cơ sở dữ liệu càng xa, chênh lệch càng lớn.

---

## 3.3 Sửa bằng JOIN

```sql
SELECT o.id, c.name, o.total
FROM orders o JOIN customer c ON c.id = o.customer_id
```

Một câu, một round-trip. Cơ sở dữ liệu ghép dữ liệu bằng chỉ mục, nhanh hơn nhiều so với ứng dụng tự ghép.

---

## 3.4 Sửa bằng IN

Khi dữ liệu nằm ở hai nơi khó `JOIN`, ví dụ trang đơn hàng đã phân trang 50 dòng:

```text
1. SELECT ... FROM orders ... LIMIT 50                       ◄─ 1 câu
2. gom các customer_id khác nhau: {7, 12, 31, ...}
3. SELECT id, name FROM customer WHERE id IN (?, ?, ?, ...)  ◄─ 1 câu
4. đưa vào Map<Integer, String>, tra cứu khi hiển thị
```

Hai câu thay vì 51. Cách sinh `IN (?, ?, ...)` đã có ở [phần 02](../../02-prepared-statements/notes/04-dynamic-sql.md).

---

## 3.5 Nhận diện N+1

| Dấu hiệu | Ở đâu |
|---|---|
| Câu truy vấn nằm trong vòng lặp duyệt kết quả của câu khác | Code |
| Log SQL lặp lại cùng một câu với tham số khác nhau, hàng trăm lần | Log |
| Thời gian trang tăng tuyến tính theo số dòng hiển thị | Đo hiệu năng |

N+1 cũng là vấn đề kinh điển khi dùng ORM: truy cập quan hệ lười tải trong vòng lặp sinh ra đúng mẫu này. Hiểu N+1 ở tầng JDBC giúp nhận ra nó khi đọc log của framework.

---

## 3.6 Câu hỏi ôn tập

1. Truy vấn N+1 là gì? Vì sao gọi là N+1?
2. Trong thí nghiệm, `JOIN` nhanh hơn N+1 bao nhiêu?
3. Sửa N+1 bằng `JOIN` thế nào?
4. Khi nào sửa bằng `IN` thay vì `JOIN`? Mô tả bốn bước.
5. Kể ba dấu hiệu nhận biết N+1.
6. Vì sao N+1 khó phát hiện khi phát triển?
