# Notes: Nối bảng

Ghi chú chi tiết cho phần 06-joins của module SQL, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [INNER JOIN](01-inner-join.md) | Vì sao cần nối, `ON`, bí danh bảng, cột trùng tên, nối nhiều bảng, `USING` và `NATURAL JOIN` |
| 2 | [OUTER JOIN](02-outer-joins.md) | `LEFT JOIN`, đếm cả nhóm rỗng, tìm dòng không có cặp, `RIGHT JOIN`, `FULL JOIN` và cách thay thế trên H2 |
| 3 | [Tự nối và tích Descartes](03-self-and-cross-joins.md) | Tự nối cây danh mục, ghép cặp, `CROSS JOIN`, cú pháp nối kiểu cũ |
| 4 | [Bẫy khi nối bảng](04-join-pitfalls.md) | Nhân dòng, cộng sai khi nối hai bảng con, điều kiện trong `ON` và `WHERE`, `LEFT JOIN` bị biến thành `INNER` |
| 5 | [Thực hành](05-practice.md) | Cấu trúc thư mục, các bài thực hành, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | INNER và OUTER JOIN, mục 1 đến 12 |
| `images/02-page.png` | Tự nối và các bẫy khi nối, mục 13 đến 23 |

## Kiến thức cần có

- [Ràng buộc](../../02-constraints/notes/README.md): khóa chính, khóa ngoại.
- [Gộp và nhóm](../../05-aggregation/notes/README.md): `COUNT`, `SUM`, `GROUP BY`.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Trước mỗi phép nối, đoán số dòng kết quả rồi mới chạy. Số dòng sai là dấu hiệu đầu tiên của phép nối sai.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
