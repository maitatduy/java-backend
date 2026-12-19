# Notes: Chuẩn hóa

Ghi chú chi tiết cho phần 12-normalization của module SQL, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Bất thường và phụ thuộc hàm](01-anomalies-and-dependencies.md) | Bảng phẳng, bất thường khi sửa, chèn, xóa, phụ thuộc hàm, kiểm tra bằng SQL, khóa ứng viên |
| 2 | [Dạng chuẩn 1 và dạng chuẩn 2](02-1nf-and-2nf.md) | Giá trị nguyên tử, nhóm cột lặp lại, phụ thuộc một phần |
| 3 | [Dạng chuẩn 3 và BCNF](03-3nf-and-bcnf.md) | Phụ thuộc bắc cầu, tách hoàn chỉnh, tách không mất thông tin, BCNF và cái giá của nó |
| 4 | [Phi chuẩn hóa](04-denormalization.md) | Ảnh chụp và dư thừa, cột tính sẵn, dữ liệu lệch, cách đồng bộ, khi nào nên dùng |
| 5 | [Thực hành](05-practice.md) | Cấu trúc thư mục, các bài thực hành, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Bất thường, 1NF và 2NF, mục 1 đến 12 |
| `images/02-page.png` | 3NF, BCNF và phi chuẩn hóa, mục 13 đến 24 |

## Kiến thức cần có

- [Gộp nhóm](../../05-aggregation/notes/README.md): `GROUP BY`, `HAVING`, `COUNT(DISTINCT ...)` để kiểm tra phụ thuộc hàm.
- [Truy vấn con và CTE](../../07-subqueries-and-ctes/notes/README.md): `EXCEPT` để kiểm tra tách không mất thông tin.
- [Mô hình dữ liệu](../../11-data-modeling/notes/README.md): thực thể, quan hệ, khóa.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Tạo bảng `order_flat` như ghi chú 1, tự gây ra ba bất thường, rồi tự tách về 3NF trước khi đọc ghi chú 3.
4. Với mỗi bảng bạn thiết kế, viết ra các phụ thuộc hàm và kiểm tra chúng có xuất phát từ khóa không.
