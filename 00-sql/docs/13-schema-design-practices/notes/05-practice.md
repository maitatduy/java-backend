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

Đặt các file script của phần này trong thư mục `design`. Migration theo quy ước Flyway đặt ở `db/migration`:

```text
src/main/resources/
├── db/
│   └── migration/
│       ├── V1__create_customer.sql
│       ├── V2__add_customer_tier.sql
│       └── V3__add_customer_phone.sql
└── sql/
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
    ├── transactions/
    ├── modeling/
    ├── normalization/
    └── design/
        ├── theory/
        │   ├── money-time-enum.sql
        │   ├── soft-delete-audit.sql
        │   ├── hierarchies-eav.sql
        │   └── migrations.sql
        └── exercises/
            ├── ex01-split-bill.sql
            ├── ex02-time-range.sql
            ├── ex03-status-table.sql
            ├── ex04-soft-delete-unique.sql
            ├── ex05-price-history.sql
            ├── ex06-comment-tree.sql
            ├── ex07-product-attributes.sql
            ├── ex08-rename-column.sql
            ├── ex09-capstone.sql
            └── ex10-find-bug.sql
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `money-time-enum.sql` | Ghi chú 1 | `DOUBLE` và `DECIMAL`, làm tròn, múi giờ, khoảng nửa mở, ba cách lưu trạng thái |
| `soft-delete-audit.sql` | Ghi chú 2 | `deleted_at`, view, `UNIQUE` sai và đúng, bảng con, `ON UPDATE`, bảng lịch sử |
| `hierarchies-eav.sql` | Ghi chú 3 | Đường dẫn, di chuyển nhánh, bảng bao đóng, EAV so sánh chuỗi, JSON |
| `migrations.sql` | Ghi chú 4 | Thêm cột `NOT NULL` ba bước, đo trên bảng lớn, đổi tên làm hỏng view |

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| Tổng tiền lệch vài đồng | Dùng `DOUBLE`, hoặc làm tròn từng phần | `DECIMAL`, gán phần dư |
| Báo cáo thiếu đơn ngày cuối tháng | `BETWEEN` với ngày trên cột có giờ | Khoảng nửa mở |
| Giờ lệch 7 tiếng | Trộn múi giờ giữa máy chủ, JVM, cơ sở dữ liệu | Thống nhất UTC, đổi khi hiển thị |
| Trạng thái cũ sai nghĩa sau khi sửa enum Java | `EnumType.ORDINAL` | `EnumType.STRING` |
| Người dùng đã xóa vẫn hiện | Quên `deleted_at IS NULL` | View, `@SQLRestriction` |
| Không đăng ký lại được email đã xóa | `UNIQUE` trên mọi dòng | Ràng buộc chỉ dòng đang hoạt động |
| Lọc EAV theo số sai | So sánh chuỗi | Cột thật hoặc JSON có kiểu |
| Migration treo hệ thống | Thay đổi bảng lớn trong giờ cao điểm | Đo trước, theo lô, mở rộng rồi thu hẹp |
| Flyway báo checksum không khớp | Sửa file migration đã chạy | Thêm migration mới |

---

## 5.4 Thử nhanh với dòng lệnh

```text
java -cp h2-2.4.240.jar org.h2.tools.Shell -url jdbc:h2:mem:x -user sa -sql "SELECT CAST(0.1 AS DOUBLE PRECISION) + CAST(0.2 AS DOUBLE PRECISION), CAST(0.1 AS DECIMAL(10,2)) + CAST(0.2 AS DECIMAL(10,2))"
```

---

## 5.5 Bài tập

1. **Chia hóa đơn**: viết câu SQL chia một hóa đơn 1 000 000 đồng cho 3, 6, 7 người. Mọi phần là số nguyên đồng, tổng các phần đúng bằng hóa đơn.

2. **Khoảng thời gian**: bảng `login (user_id, logged_at TIMESTAMP WITH TIME ZONE)`. Viết truy vấn đếm lượt đăng nhập theo **ngày giờ Việt Nam** trong tháng 7 năm 2024.

3. **Bảng trạng thái**: chuyển cột `orders.status` của bộ dữ liệu mẫu sang bảng tra cứu, kèm cột `is_final`. Viết migration và truy vấn đếm đơn chưa ở trạng thái cuối.

4. **Xóa mềm đúng**: thêm xóa mềm cho bảng `customer` của bộ dữ liệu mẫu, giữ `email` duy nhất cho khách đang hoạt động. Viết view khách đang hoạt động.

5. **Lịch sử giá**: thiết kế bảng lịch sử giá có `valid_from`, `valid_to`. Viết truy vấn lấy giá của mỗi sản phẩm tại một thời điểm bất kỳ, dùng khoảng nửa mở.

6. **Cây bình luận**: thiết kế bảng bình luận có trả lời nhiều cấp. Viết truy vấn lấy toàn bộ cây của một bài viết theo thứ tự hiển thị, có độ sâu. Thử cả danh sách kề với CTE đệ quy và đường dẫn.

7. **Thuộc tính sản phẩm**: bàn phím, chuột, màn hình có thuộc tính khác nhau. Thiết kế với cột chung cho thuộc tính dùng để lọc và JSON cho phần còn lại. Giải thích thuộc tính nào nên là cột.

8. **Đổi tên an toàn**: viết chuỗi migration theo mẫu mở rộng rồi thu hẹp để đổi `customer.city` thành `customer.city_name`, kèm mô tả ứng dụng làm gì ở mỗi bước.

9. **Tổng hợp cả module**: thiết kế cơ sở dữ liệu cho hệ thống đặt vé xem phim gồm rạp, phòng, ghế, phim, suất chiếu, đơn đặt vé, thanh toán. Yêu cầu: sơ đồ ER, `CREATE TABLE` đạt 3NF, ràng buộc chặn đặt trùng ghế cùng suất, chỉ mục cho truy vấn "suất chiếu của phim X hôm nay", truy vấn doanh thu theo phim bằng hàm cửa sổ, kịch bản hai phiên cùng đặt một ghế và cách chống.

10. **Tìm bug**: bảng sau có năm vấn đề về thiết kế. Tìm và sửa:

```sql
CREATE TABLE payment (
    id         INT PRIMARY KEY,
    order_id   INT,
    amount     DOUBLE,
    status     INT,             -- 0 NEW, 1 PAID, 2 REFUNDED theo thứ tự enum Java
    paid_at    TIMESTAMP,       -- giờ máy chủ, máy chủ đặt ở nhiều nơi
    is_deleted BOOLEAN,
    UNIQUE (order_id, is_deleted)
);
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- `DECIMAL` và làm tròn, tiền tệ, `TIMESTAMP` có và không có múi giờ, khoảng nửa mở, ba cách lưu tập giá trị cố định.
- Xóa mềm và cái giá của nó, ràng buộc duy nhất cho dòng đang hoạt động, cột lưu vết, bảng lịch sử.
- Danh sách kề, đường dẫn, bảng bao đóng, EAV, cột JSON.
- Migration, Flyway, thêm cột `NOT NULL`, thay đổi trên bảng lớn, mở rộng rồi thu hẹp.
