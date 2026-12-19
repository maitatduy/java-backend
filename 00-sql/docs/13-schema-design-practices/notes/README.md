# Notes: Thực hành thiết kế lược đồ

Ghi chú chi tiết cho phần 13-schema-design-practices của module SQL, đi kèm bộ trang tóm tắt trong thư mục `images`. Đây là phần cuối của module.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Tiền, thời gian và tập giá trị cố định](01-money-time-enum.md) | `DECIMAL` và làm tròn, tiền tệ, múi giờ, khoảng nửa mở, `ENUM`, `CHECK`, bảng tra cứu |
| 2 | [Xóa mềm và lưu vết](02-soft-delete-and-audit.md) | `deleted_at`, lọc, xung đột `UNIQUE`, bảng con, `created_at`, `updated_at`, bảng lịch sử |
| 3 | [Cây phân cấp và thuộc tính linh hoạt](03-hierarchies-and-eav.md) | Danh sách kề, đường dẫn, bảng bao đóng, EAV, cột JSON |
| 4 | [Thay đổi lược đồ an toàn](04-migrations.md) | Flyway, thêm cột `NOT NULL`, bảng lớn, đổi tên, mở rộng rồi thu hẹp |
| 5 | [Thực hành](05-practice.md) | Cấu trúc thư mục, các bài thực hành, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Tiền, thời gian, xóa mềm, mục 1 đến 12 |
| `images/02-page.png` | Cây, EAV và migration, mục 13 đến 25 |

## Kiến thức cần có

- [Bảng và kiểu dữ liệu](../../01-tables-and-data-types/notes/README.md): `DECIMAL`, `TIMESTAMP`.
- [View và giao dịch](../../10-views-and-transactions/notes/README.md): view lọc dữ liệu, khóa khi sửa bảng lớn.
- [Mô hình dữ liệu](../../11-data-modeling/notes/README.md) và [chuẩn hóa](../../12-normalization/notes/README.md).

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Với mỗi bảng trong dự án của bạn, tự hỏi: tiền lưu kiểu gì, thời gian có múi giờ không, xóa thật hay xóa mềm, cần lịch sử không.
4. Làm bài tập tổng hợp ở cuối phần thực hành, dùng kiến thức của cả module.

## Tóm tắt cả module

| Phần | Chủ đề | Điều quan trọng nhất |
|---|---|---|
| 00 | [Giới thiệu](../../00-introduction/notes/README.md) | SQL là ngôn ngữ khai báo, bộ dữ liệu mẫu cửa hàng |
| 01 | [Bảng và kiểu dữ liệu](../../01-tables-and-data-types/notes/README.md) | Chọn kiểu đúng: `DECIMAL` cho tiền, `VARCHAR` có độ dài |
| 02 | [Ràng buộc](../../02-constraints/notes/README.md) | Để cơ sở dữ liệu chặn dữ liệu sai: khóa, `NOT NULL`, `CHECK` |
| 03 | [Thay đổi dữ liệu](../../03-modifying-data/notes/README.md) | Xem trước bằng `SELECT`, bọc trong giao dịch |
| 04 | [Truy vấn cơ bản](../../04-querying-basics/notes/README.md) | `NULL` và logic ba giá trị, phân trang keyset |
| 05 | [Gộp nhóm](../../05-aggregation/notes/README.md) | `GROUP BY`, `HAVING`, gộp có điều kiện |
| 06 | [Nối bảng](../../06-joins/notes/README.md) | `LEFT JOIN` giữ dòng không khớp, nhân dòng khi nối |
| 07 | [Truy vấn con và CTE](../../07-subqueries-and-ctes/notes/README.md) | `NOT EXISTS` thay `NOT IN`, CTE đệ quy |
| 08 | [Hàm cửa sổ](../../08-window-functions/notes/README.md) | Xếp hạng, tổng lũy kế, top N mỗi nhóm |
| 09 | [Chỉ mục](../../09-indexes-and-query-plans/notes/README.md) | Đo bằng `EXPLAIN ANALYZE`, điều kiện sargable |
| 10 | [View và giao dịch](../../10-views-and-transactions/notes/README.md) | Mức cô lập, mất cập nhật, khóa và bế tắc |
| 11 | [Mô hình dữ liệu](../../11-data-modeling/notes/README.md) | Bản số, khóa ngoại, bảng trung gian, khóa thay thế |
| 12 | [Chuẩn hóa](../../12-normalization/notes/README.md) | Mỗi sự thật một nơi, 3NF, phi chuẩn hóa có chủ đích |
| 13 | Thực hành thiết kế lược đồ | Tiền, thời gian, xóa mềm, cây, migration an toàn |

Mọi kết quả trong module chạy trên H2 2.4.240. Những chỗ hành vi của PostgreSQL hoặc MySQL khác H2 đã được ghi chú là theo tài liệu của hệ đó, chưa được chạy thử trong module này. Hãy chạy lại các thí nghiệm quan trọng trên hệ bạn dùng thật.
