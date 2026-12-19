# Notes: Mô hình dữ liệu

Ghi chú chi tiết cho phần 11-data-modeling của module SQL, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Thực thể và sơ đồ ER](01-entities-and-er.md) | Ba mức thiết kế, thực thể, thuộc tính, quan hệ, bản số, ký hiệu chân chim, quy trình thiết kế |
| 2 | [Quan hệ một một và một nhiều](02-one-to-one-and-one-to-many.md) | Khóa ngoại ở bên nhiều, bắt buộc hay tùy chọn, xóa bên một, tự tham chiếu, hai cách làm 1-1 |
| 3 | [Quan hệ nhiều nhiều](03-many-to-many.md) | Bảng trung gian, khóa ghép, thuộc tính của quan hệ, chỉ mục chiều ngược, phản mẫu danh sách trong cột |
| 4 | [Chọn khóa và quy ước đặt tên](04-keys-and-naming.md) | Khóa tự nhiên và thay thế, số tự tăng và UUID, từ khóa, snake_case, quy ước đặt tên |
| 5 | [Thực hành](05-practice.md) | Cấu trúc thư mục, các bài thực hành, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Sơ đồ ER, 1-N và 1-1, mục 1 đến 11 |
| `images/02-page.png` | Nhiều nhiều, khóa và đặt tên, mục 12 đến 22 |

## Kiến thức cần có

- [Bảng và kiểu dữ liệu](../../01-tables-and-data-types/notes/README.md): chọn kiểu cho từng cột.
- [Ràng buộc](../../02-constraints/notes/README.md): khóa chính, khóa ngoại, `ON DELETE`.
- [Nối bảng](../../06-joins/notes/README.md): truy vấn qua nhiều bảng.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Với mỗi bài tập, vẽ sơ đồ ER trên giấy **trước**, rồi mới viết `CREATE TABLE`.
4. Sau khi tạo bảng, viết thử các câu `SELECT` mà ứng dụng sẽ cần. Câu nào khó viết là dấu hiệu nên xem lại thiết kế.
