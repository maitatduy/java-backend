# Notes: Sửa dữ liệu

Ghi chú chi tiết cho phần 03-modifying-data của module SQL, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [INSERT](01-insert.md) | Nhiều dòng, `INSERT ... SELECT`, câu lệnh là nguyên tử, lấy lại khóa vừa sinh |
| 2 | [UPDATE và DELETE](02-update-and-delete.md) | Sửa nhiều cột, giá trị cũ trong `SET`, sửa theo bảng khác, xóa theo điều kiện, `NULL` trong `WHERE` |
| 3 | [Upsert và MERGE](03-upsert-and-merge.md) | `MERGE` chuẩn, `MERGE ... KEY` của H2, `ON CONFLICT`, `ON DUPLICATE KEY`, dòng nguồn trùng |
| 4 | [Sửa dữ liệu an toàn](04-safe-changes.md) | Xem trước bằng `SELECT`, bọc trong giao dịch, `TRUNCATE`, xóa theo lô, lấy lại dòng đã đổi |
| 5 | [Thực hành](05-practice.md) | Cấu trúc thư mục, các bài thực hành, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | INSERT, UPDATE, DELETE, mục 1 đến 13 |
| `images/02-page.png` | Upsert và sửa dữ liệu an toàn, mục 14 đến 25 |

## Kiến thức cần có

- [Ràng buộc](../../02-constraints/notes/README.md): khóa chính, khóa ngoại, `CHECK`.
- Bộ dữ liệu mẫu `shop.sql` trong [ghi chú nhập môn](../../00-introduction/notes/04-first-queries.md#47-script-bộ-dữ-liệu-mẫu).

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Nạp lại bộ dữ liệu mẫu trước mỗi thí nghiệm, vì các lệnh ở đây làm thay đổi dữ liệu.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
