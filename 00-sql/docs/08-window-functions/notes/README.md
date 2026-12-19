# Notes: Hàm cửa sổ

Ghi chú chi tiết cho phần 08-window-functions của module SQL, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Hàm cửa sổ cơ bản](01-window-basics.md) | `OVER`, `PARTITION BY`, so với `GROUP BY`, tỷ lệ trên tổng, vị trí trong thứ tự xử lý, `WINDOW` |
| 2 | [Xếp hạng](02-ranking.md) | `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `NTILE`, xếp hạng trong từng nhóm, đồng hạng |
| 3 | [Tổng lũy kế và khung cửa sổ](03-running-totals-and-frames.md) | Tổng lũy kế, khung mặc định, `ROWS` và `RANGE`, trung bình trượt, `FIRST_VALUE`, `LAST_VALUE` |
| 4 | [LAG, LEAD và top N mỗi nhóm](04-lag-lead-and-top-n.md) | So với dòng trước và sau, top N mỗi nhóm, dòng mới nhất mỗi nhóm, xóa bản ghi trùng, gộp rồi mở cửa sổ |
| 5 | [Thực hành](05-practice.md) | Cấu trúc thư mục, các bài thực hành, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Cửa sổ và xếp hạng, mục 1 đến 12 |
| `images/02-page.png` | Khung, LAG và top N, mục 13 đến 24 |

## Kiến thức cần có

- [Gộp và nhóm](../../05-aggregation/notes/README.md): hàm gộp, `GROUP BY`, thứ tự xử lý.
- [Truy vấn con và CTE](../../07-subqueries-and-ctes/notes/README.md): bảng dẫn xuất, `WITH`.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Với mỗi hàm cửa sổ, tự hỏi ba câu: cửa sổ chia theo gì, sắp theo gì, khung gồm những dòng nào.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
