# 4. Phi chuẩn hóa

## Mục lục

1. [Phi chuẩn hóa là gì](#41-phi-chuẩn-hóa-là-gì)
2. [Lưu ảnh chụp không phải phi chuẩn hóa](#42-lưu-ảnh-chụp-không-phải-phi-chuẩn-hóa)
3. [Cột tổng tiền tính sẵn](#43-cột-tổng-tiền-tính-sẵn)
4. [Dữ liệu bị lệch](#44-dữ-liệu-bị-lệch)
5. [Giữ dữ liệu dư thừa đồng bộ](#45-giữ-dữ-liệu-dư-thừa-đồng-bộ)
6. [Các dạng phi chuẩn hóa khác](#46-các-dạng-phi-chuẩn-hóa-khác)
7. [Khi nào nên phi chuẩn hóa](#47-khi-nào-nên-phi-chuẩn-hóa)
8. [Câu hỏi ôn tập](#48-câu-hỏi-ôn-tập)

---

## 4.1 Phi chuẩn hóa là gì

**Phi chuẩn hóa**, denormalization, là **cố ý** thêm dữ liệu dư thừa vào một thiết kế đã chuẩn hóa, để đọc nhanh hơn hoặc truy vấn đơn giản hơn. Chữ "cố ý" rất quan trọng: bảng phẳng `order_flat` ở ghi chú 1 là **chưa** chuẩn hóa, không phải phi chuẩn hóa.

Đánh đổi luôn giống nhau:

| Được | Mất |
|---|---|
| Đọc nhanh hơn, ít phép nối | Ghi phức tạp hơn, phải cập nhật nhiều nơi |
| Truy vấn báo cáo đơn giản | Nguy cơ dữ liệu lệch nhau |
| | Tốn chỗ hơn |

Quy trình đúng: **chuẩn hóa trước**, đo, rồi mới phi chuẩn hóa ở chỗ có số liệu chứng minh cần.

---

## 4.2 Lưu ảnh chụp không phải phi chuẩn hóa

`order_item.unit_price` trông như bản sao của `product.price`, nhưng không phải. Nó lưu **giá lúc mua**, một sự thật khác với **giá hiện tại**. Khi giá sản phẩm đổi, `unit_price` của đơn cũ **không được** đổi theo.

Tương tự: địa chỉ giao hàng lưu trong đơn, tên sản phẩm lưu trong hóa đơn, tỷ giá lưu trong giao dịch. Đây là dữ liệu **lịch sử**, đúng chuẩn hóa vì phụ thuộc hàm là `order_id, product_id → unit_price`, không phải `product_id → unit_price`.

Câu hỏi để phân biệt: nếu nguồn thay đổi, bản sao có **phải** đổi theo không? Có thì là dư thừa. Không thì là ảnh chụp.

---

## 4.3 Cột tổng tiền tính sẵn

Bảng `o` có 200 nghìn đơn của 5000 khách, bảng `oi` có 800 nghìn dòng đơn. Thêm cột `o.total` chứa tổng tiền, tính một lần:

```sql
UPDATE o SET total = (SELECT SUM(quantity * unit_price) FROM oi WHERE oi.order_id = o.id);
```

Doanh thu mọi khách, top 3. Thời gian thật, lần chạy đầu:

| Cách tính | Thời gian |
|---|---|
| Nối `o` với `oi`, cộng `quantity * unit_price` | 1602 ms |
| Cộng `o.total` | 103 ms |

Nhanh hơn khoảng 15 lần vì không phải đọc và nối 800 nghìn dòng. Với một khách cụ thể, chênh lệch nhỏ hơn nhiều: 97 ms so với 85 ms, vì phần tốn nhất là quét bảng `o` không có chỉ mục `customer_id`. Một chỉ mục đúng chỗ thường giúp nhiều hơn phi chuẩn hóa, nên luôn thử chỉ mục trước.

Chạy lại đúng câu đó lần hai chỉ mất 1 ms ở cả hai cách. H2 nhớ kết quả của câu vừa chạy khi dữ liệu chưa đổi. Khi đo, hãy so lần chạy đầu hoặc đổi giá trị trong câu.

---

## 4.4 Dữ liệu bị lệch

Một đoạn mã sửa số lượng mà quên cập nhật `total`. Kết quả thật:

```text
> UPDATE oi SET quantity = quantity + 1 WHERE order_id = 42 AND line = 1
rows affected: 1
> SELECT o.id, o.total, SUM(oi.quantity * oi.unit_price) AS real_total FROM o JOIN oi ON oi.order_id = o.id WHERE o.id = 42 GROUP BY o.id, o.total
ID | TOTAL     | REAL_TOTAL
---+-----------+-----------
42 | 224000.00 | 276000.00
(1 row)
```

Đơn 42 hiển thị 224 nghìn, khách phải trả 276 nghìn. Không có lỗi nào được báo. Đây chính là bất thường khi sửa ở ghi chú 1, giờ do ta tự gây ra.

Truy vấn kiểm tra độ lệch nên chạy định kỳ. Kết quả thật:

```text
> SELECT COUNT(*) AS drifted FROM o WHERE total <> (SELECT SUM(quantity * unit_price) FROM oi WHERE oi.order_id = o.id)
DRIFTED
-------
1
(1 row)
```

Câu kiểm tra này mất khoảng 1,1 giây trên dữ liệu thử, nên chạy vào giờ thấp điểm.

---

## 4.5 Giữ dữ liệu dư thừa đồng bộ

| Cách | Làm thế nào | Ưu điểm | Nhược điểm |
|---|---|---|---|
| Cùng giao dịch | Service sửa `oi` và `o.total` trong một `@Transactional` | Đơn giản, rõ ràng | Mọi đường ghi phải nhớ, kể cả script sửa tay |
| Trigger | Cơ sở dữ liệu tự cập nhật khi `oi` đổi | Không ai quên được | Logic ẩn, khó gỡ lỗi, chậm khi ghi nhiều |
| Tính lại theo lịch | Job chạy `UPDATE ... SET total = ...` mỗi đêm | Không ảnh hưởng ghi | Dữ liệu cũ tới lần chạy sau |
| Cột tính toán | `GENERATED ALWAYS AS` cho phép tính trong cùng dòng | Tự động, không lệch | Chỉ dùng được cột cùng dòng, không tổng nhiều dòng |

Cập nhật trong cùng giao dịch cần cẩn thận với đồng thời như phần 10: hai phiên cùng thêm dòng vào một đơn có thể gây mất cập nhật trên `total`. Dùng `UPDATE o SET total = total + ?` nguyên tử, hoặc tính lại toàn bộ từ `oi`.

---

## 4.6 Các dạng phi chuẩn hóa khác

| Dạng | Ví dụ | Ghi chú |
|---|---|---|
| Cột đếm | `post.comment_count` | Rất phổ biến, cập nhật nguyên tử `+ 1`, `- 1` |
| Sao chép cột qua bảng | `orders.customer_name` để danh sách đơn khỏi nối | Phải đồng bộ khi khách đổi tên, trừ khi đó là ảnh chụp |
| Bảng tổng hợp | `daily_revenue (day, revenue)` | Phục vụ báo cáo, tính lại định kỳ |
| Materialized view | `CREATE MATERIALIZED VIEW` của PostgreSQL | Như bảng tổng hợp nhưng do hệ quản trị quản lý, phần 10 |
| Cột JSON | Thuộc tính linh hoạt của sản phẩm | Phần 13 so sánh với EAV |
| Mô hình đọc riêng | Bảng hoặc hệ thống tìm kiếm chỉ để đọc, cập nhật qua sự kiện | Kiến trúc CQRS |

---

## 4.7 Khi nào nên phi chuẩn hóa

Nên cân nhắc khi:

- Đã có chỉ mục phù hợp, đã tối ưu truy vấn, mà vẫn chậm.
- Dữ liệu **đọc nhiều hơn ghi rất nhiều**: đếm lượt xem, đếm bình luận.
- Báo cáo trên dữ liệu lớn, chấp nhận trễ vài phút hoặc vài giờ.

Không nên khi:

- "Cho tiện", để khỏi viết `JOIN`. Dùng view ở phần 10 thay vào đó.
- Dữ liệu phải luôn chính xác tuyệt đối mà không có cơ chế đồng bộ chắc chắn.
- Chưa đo.

Ghi lại mọi chỗ phi chuẩn hóa trong tài liệu thiết kế: cột nào là bản sao của gì, ai cập nhật nó, câu kiểm tra độ lệch là gì.

---

## 4.8 Câu hỏi ôn tập

1. Phi chuẩn hóa khác bảng chưa chuẩn hóa thế nào?
2. Vì sao `order_item.unit_price` không phải phi chuẩn hóa?
3. Cột `total` giúp truy vấn nào nhanh hơn nhiều, truy vấn nào gần như không? Vì sao?
4. Viết câu SQL tìm các đơn có `total` lệch với tổng dòng đơn.
5. So sánh bốn cách giữ dữ liệu dư thừa đồng bộ.
6. Nêu ba trường hợp nên và ba trường hợp không nên phi chuẩn hóa.
