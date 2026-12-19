# Notes: Bảng và kiểu dữ liệu

Ghi chú chi tiết cho phần 01-tables-and-data-types của module SQL, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Tạo, sửa, xóa bảng](01-create-alter-drop.md) | `CREATE TABLE`, `IF NOT EXISTS`, `ALTER TABLE`, `DROP TABLE`, sao chép bảng, `INFORMATION_SCHEMA` |
| 2 | [Kiểu số](02-numeric-types.md) | Số nguyên và tràn số, chia nguyên, `DECIMAL` và làm tròn, số thực dấu phẩy động, cột tự tăng, sequence |
| 3 | [Kiểu chuỗi, logic và các kiểu khác](03-text-and-boolean.md) | `CHAR` và `VARCHAR`, độ dài ký tự và byte, văn bản lớn, `BOOLEAN`, `ENUM`, `UUID` |
| 4 | [Kiểu ngày giờ](04-date-time-types.md) | `DATE`, `TIME`, `TIMESTAMP`, múi giờ, cộng trừ ngày, `EXTRACT`, lọc theo ngày đúng cách |
| 5 | [Thực hành](05-practice.md) | Cấu trúc thư mục, các bài thực hành, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Bảng và kiểu số, mục 1 đến 12 |
| `images/02-page.png` | Tự tăng, chuỗi, logic và ngày giờ, mục 13 đến 24 |

## Kiến thức cần có

- [Nhập môn SQL](../../00-introduction/notes/README.md): bảng, cột, chạy câu lệnh trên H2.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Chạy lại mọi câu SQL với H2, thử giá trị biên và quan sát lỗi.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
