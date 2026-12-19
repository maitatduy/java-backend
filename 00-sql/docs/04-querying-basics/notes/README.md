# Notes: Truy vấn cơ bản

Ghi chú chi tiết cho phần 04-querying-basics của module SQL, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [SELECT và WHERE](01-select-and-where.md) | Chọn cột, biểu thức, bí danh, `DISTINCT`, toán tử so sánh, `AND` và `OR`, `IN`, `BETWEEN`, `LIKE` |
| 2 | [NULL và logic ba trị](02-null-and-three-valued-logic.md) | Bảng chân trị, `IS NULL`, `<>` bỏ sót `NULL`, `IS DISTINCT FROM`, `COALESCE`, `NULLIF` |
| 3 | [Sắp xếp và phân trang](03-sorting-and-paging.md) | `ORDER BY`, vị trí của `NULL`, sắp xếp tiếng Việt, `FETCH FIRST`, `OFFSET`, phân trang keyset |
| 4 | [Biểu thức và hàm](04-expressions-and-functions.md) | `CASE`, hàm chuỗi, `CAST`, hàm số, thứ tự xử lý logic của câu truy vấn |
| 5 | [Thực hành](05-practice.md) | Cấu trúc thư mục, các bài thực hành, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | SELECT, WHERE và NULL, mục 1 đến 12 |
| `images/02-page.png` | Sắp xếp, phân trang và hàm, mục 13 đến 24 |

## Kiến thức cần có

- [Nhập môn SQL](../../00-introduction/notes/README.md) và bộ dữ liệu mẫu `shop.sql`.
- [Kiểu dữ liệu](../../01-tables-and-data-types/notes/README.md): số, chuỗi, ngày giờ.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Nạp bộ dữ liệu mẫu, chạy lại mọi truy vấn, đoán kết quả trước khi chạy.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
