# Notes: Ràng buộc

Ghi chú chi tiết cho phần 02-constraints của module SQL, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Khóa chính](01-primary-keys.md) | Vì sao bảng cần khóa chính, khóa nhiều cột, đặt tên ràng buộc |
| 2 | [NOT NULL, UNIQUE, CHECK, DEFAULT](02-not-null-unique-check-default.md) | `UNIQUE` và `NULL`, `UNIQUE` nhiều cột, `CHECK` và `NULL`, thêm ràng buộc vào bảng có dữ liệu |
| 3 | [Khóa ngoại](03-foreign-keys.md) | Dữ liệu mồ côi, hai mã lỗi, khóa ngoại rỗng, cột được trỏ tới phải duy nhất, chỉ mục |
| 4 | [Hành động tham chiếu](04-referential-actions.md) | `CASCADE`, `SET NULL`, `RESTRICT`, `ON UPDATE`, khóa ngoại tự trỏ, khi nào dùng gì |
| 5 | [Thực hành](05-practice.md) | Cấu trúc thư mục, các bài thực hành, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Khóa chính, UNIQUE, CHECK, DEFAULT, mục 1 đến 11 |
| `images/02-page.png` | Khóa ngoại và hành động tham chiếu, mục 12 đến 23 |

## Kiến thức cần có

- [Bảng và kiểu dữ liệu](../../01-tables-and-data-types/notes/README.md): `CREATE TABLE`, `ALTER TABLE`, kiểu số và chuỗi.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Với mỗi ràng buộc, cố tình chèn dữ liệu sai và đọc thông báo lỗi.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
