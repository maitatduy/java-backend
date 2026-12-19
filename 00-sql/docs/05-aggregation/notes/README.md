# Notes: Gộp và nhóm dữ liệu

Ghi chú chi tiết cho phần 05-aggregation của module SQL, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Hàm gộp](01-aggregate-functions.md) | `COUNT` ba dạng, `SUM`, `AVG`, `MIN`, `MAX`, hàm gộp bỏ qua `NULL`, tập rỗng |
| 2 | [GROUP BY](02-group-by.md) | Gom nhóm, quy tắc cột trong `SELECT`, nhóm theo biểu thức, nhóm `NULL`, nhóm nhiều cột |
| 3 | [HAVING và thứ tự xử lý](03-having-and-query-order.md) | Lọc nhóm, `WHERE` và `HAVING`, lọc sớm, nhóm đông nhất |
| 4 | [Gộp có điều kiện và tổng phụ](04-conditional-aggregation.md) | `FILTER`, `SUM(CASE)`, xoay bảng, tỷ lệ phần trăm, `STRING_AGG`, `ROLLUP` và cách thay thế trên H2 |
| 5 | [Thực hành](05-practice.md) | Cấu trúc thư mục, các bài thực hành, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Hàm gộp và GROUP BY, mục 1 đến 12 |
| `images/02-page.png` | HAVING và gộp có điều kiện, mục 13 đến 24 |

## Kiến thức cần có

- [Truy vấn cơ bản](../../04-querying-basics/notes/README.md): `WHERE`, `NULL`, `CASE`, thứ tự xử lý logic.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Với mỗi báo cáo, đoán số nhóm và giá trị từng nhóm trước khi chạy.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
