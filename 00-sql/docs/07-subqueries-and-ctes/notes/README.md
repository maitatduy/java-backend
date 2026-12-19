# Notes: Truy vấn con và CTE

Ghi chú chi tiết cho phần 07-subqueries-and-ctes của module SQL, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Truy vấn con](01-subqueries.md) | Truy vấn con vô hướng, `IN`, `ALL` và `ANY`, bảng dẫn xuất, truy vấn con tương quan |
| 2 | [EXISTS và bẫy NOT IN](02-exists-and-not-in.md) | `EXISTS`, `NOT EXISTS`, `NOT IN` gặp `NULL`, `IN` so với `JOIN`, nửa nối và phản nối |
| 3 | [Phép toán tập hợp](03-set-operations.md) | `UNION`, `UNION ALL`, `INTERSECT`, `EXCEPT`, quy tắc cột, `ORDER BY` |
| 4 | [CTE và CTE đệ quy](04-ctes-and-recursion.md) | `WITH`, nhiều CTE nối tiếp, duyệt cây xuống và lên, sinh dãy số và ngày, chu trình |
| 5 | [Thực hành](05-practice.md) | Cấu trúc thư mục, các bài thực hành, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Truy vấn con và EXISTS, mục 1 đến 11 |
| `images/02-page.png` | Tập hợp và CTE đệ quy, mục 12 đến 22 |

## Kiến thức cần có

- [Gộp và nhóm](../../05-aggregation/notes/README.md): hàm gộp, `GROUP BY`.
- [Nối bảng](../../06-joins/notes/README.md): `LEFT JOIN`, anti join, nhân dòng.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Chạy riêng truy vấn con trước, xem kết quả của nó, rồi mới chạy cả câu.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
