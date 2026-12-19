# 5. Thực hành

## Mục lục

1. [Cấu trúc thư mục gợi ý](#51-cấu-trúc-thư-mục-gợi-ý)
2. [Nội dung từng file](#52-nội-dung-từng-file)
3. [Lỗi thường gặp](#53-lỗi-thường-gặp)
4. [Thử nhanh với dòng lệnh](#54-thử-nhanh-với-dòng-lệnh)
5. [Bài tập](#55-bài-tập)
6. [Tự kiểm tra](#56-tự-kiểm-tra)

---

## 5.1 Cấu trúc thư mục gợi ý

Đặt các file script của phần này trong thư mục `transactions`. Các kịch bản hai phiên chia thành hai file `-a` và `-b`, chạy xen kẽ theo chú thích số bước:

```text
src/main/resources/sql/
├── shop.sql
├── introduction/
├── datatypes/
├── constraints/
├── dml/
├── querying/
├── aggregation/
├── joins/
├── subqueries/
├── window/
├── indexes/
└── transactions/
    ├── theory/
    │   ├── views.sql
    │   ├── transfer.sql
    │   ├── dirty-read-a.sql
    │   ├── dirty-read-b.sql
    │   ├── lost-update-a.sql
    │   ├── lost-update-b.sql
    │   ├── write-skew-a.sql
    │   ├── write-skew-b.sql
    │   └── locks.sql
    └── exercises/
        ├── ex01-report-view.sql
        ├── ex02-public-view.sql
        ├── ex03-transfer.sql
        ├── ex04-zero-rows.sql
        ├── ex05-repeatable-read.sql
        ├── ex06-stock-race.sql
        ├── ex07-optimistic.sql
        ├── ex08-job-queue.sql
        ├── ex09-deadlock.sql
        └── ex10-find-bug.sql
```

Chương trình bế tắc hai luồng ở ghi chú 4 đặt trong mã Java, ví dụ `src/main/java/.../transactions/DeadlockDemo.java`.

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `views.sql` | Ghi chú 1 | `v_order_total`, view luôn mới, lỗi khi sửa qua view, phụ thuộc khi xóa bảng |
| `transfer.sql` | Ghi chú 2 | Chuyển tiền, lỗi `CHECK`, `UPDATE` 0 dòng, `SAVEPOINT` |
| `dirty-read-*.sql` | Ghi chú 3 | Đọc bẩn ở `READ UNCOMMITTED`, đọc không lặp lại và `REPEATABLE READ` |
| `lost-update-*.sql` | Ghi chú 3 | Mất cập nhật khi đọc rồi ghi đè, lỗi `40001` ở `REPEATABLE READ` |
| `write-skew-*.sql` | Ghi chú 3 | Lệch ghi với bác sĩ trực, sửa bằng `FOR UPDATE` |
| `locks.sql` | Ghi chú 4 | Khóa dòng, cập nhật nguyên tử, `FOR UPDATE`, `SKIP LOCKED`, cột `version` |

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| Thay đổi không được lưu | Tắt tự xác nhận nhưng quên `COMMIT` | Luôn kết thúc giao dịch |
| Tiền biến mất mà không có lỗi | `UPDATE` khớp 0 dòng vẫn `COMMIT` | Kiểm tra số dòng bị ảnh hưởng |
| Số tồn kho sai khi nhiều người mua | Đọc vào Java, tính, ghi đè | Cập nhật nguyên tử hoặc `FOR UPDATE` |
| Lỗi `HYT00` hoặc hết giờ chờ khóa | Giao dịch khác giữ khóa lâu | Rút ngắn giao dịch, tìm phiên bị bỏ quên |
| Lỗi `40001` | Bế tắc hoặc lỗi tuần tự hóa | Chạy lại cả giao dịch |
| `UPDATE` qua view báo `HYC00` trên H2 | H2 không hỗ trợ sửa qua view | Ghi thẳng vào bảng |
| `ALTER TABLE` treo | Có giao dịch đang mở trên bảng | Đóng giao dịch, đặt thời gian chờ ngắn |

---

## 5.4 Thử nhanh với dòng lệnh

H2 Shell chỉ có một phiên, đủ để thử view, `COMMIT`, `ROLLBACK` và `SAVEPOINT`. Thí nghiệm hai phiên cần hai cửa sổ H2 Console trỏ tới cùng một cơ sở dữ liệu dạng file hoặc dạng server.

```text
java -cp h2-2.4.240.jar org.h2.tools.Shell -url jdbc:h2:mem:x -user sa -sql "CREATE TABLE a (id INT PRIMARY KEY, b INT); INSERT INTO a VALUES (1, 100); SET AUTOCOMMIT FALSE; UPDATE a SET b = 0; ROLLBACK; SELECT * FROM a"
```

---

## 5.5 Bài tập

1. **View báo cáo**: tạo view `v_product_sales` gồm mã sản phẩm, tên, số lượng đã bán, doanh thu, không tính đơn `CANCELLED`. Dùng nó để tìm sản phẩm bán chạy nhất.

2. **View công khai**: tạo view `v_customer_public` không có cột email. Viết lệnh `GRANT` cho người dùng `report_user` chỉ đọc view đó.

3. **Chuyển tiền**: viết kịch bản chuyển 200 từ An sang Bình trong một giao dịch. Sau đó thử chuyển 5000 và quan sát lỗi `CHECK`.

4. **Không có lỗi vẫn sai**: viết lại bài 3 với tài khoản đích không tồn tại. Viết đoạn Java kiểm tra số dòng bị ảnh hưởng và `ROLLBACK`.

5. **Báo cáo nhất quán**: hai phiên. Phiên B tính tổng số dư hai lần trong một giao dịch, giữa hai lần phiên A chuyển tiền và `COMMIT`. So sánh kết quả ở `READ COMMITTED` và `REPEATABLE READ`.

6. **Tranh mua**: sản phẩm còn 1 cái. Hai phiên cùng mua bằng cách đọc `stock`, kiểm tra lớn hơn 0, rồi ghi `stock = 0`. Chứng minh cả hai đều mua được. Sửa bằng `UPDATE ... SET stock = stock - 1 WHERE id = ? AND stock > 0`.

7. **Khóa lạc quan**: thêm cột `version` cho `product`. Viết kịch bản hai phiên sửa giá, phiên sau nhận 0 dòng.

8. **Hàng đợi**: tạo bảng `job` 10 dòng. Hai phiên cùng lấy 3 việc bằng `FOR UPDATE SKIP LOCKED`. Chứng minh hai phiên lấy các việc khác nhau.

9. **Bế tắc**: viết kịch bản hai phiên gây bế tắc trên hai dòng của `product`. Ghi lại mã lỗi. Sửa bằng cách khóa theo thứ tự `id`.

10. **Tìm bug**: một bạn viết chức năng đặt hàng. Đoạn sau có năm vấn đề. Tìm và sửa:

```java
@Transactional
public void placeOrder(int productId, int qty) {
    Product p = jdbc.queryForObject(
        "SELECT * FROM product WHERE id = ?", mapper, productId);
    if (p.stock() < qty) throw new OutOfStockException();
    paymentClient.charge(p.price() * qty);          // gọi API bên ngoài
    jdbc.update("UPDATE product SET stock = " + (p.stock() - qty)
        + " WHERE id = " + productId);
    jdbc.update("INSERT INTO orders (customer_id, status) VALUES (?, 'NEW')", currentCustomerId());
    try {
        emailService.sendConfirmation();
    } catch (Exception e) {
        jdbc.update("ROLLBACK");
    }
}
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- View là gì, view luôn mới, giới hạn khi sửa qua view, materialized view.
- ACID, tự xác nhận, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, kiểm tra số dòng bị ảnh hưởng.
- Năm hiện tượng bất thường, bốn mức cô lập, mặc định của PostgreSQL và MySQL, MVCC.
- Khóa dòng, cập nhật nguyên tử, khóa bi quan và lạc quan, `SKIP LOCKED`, bế tắc và cách tránh, xử lý `40001`.
