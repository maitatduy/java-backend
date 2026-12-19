# Notes: Chỉ mục và kế hoạch thực thi

Ghi chú chi tiết cho phần 09-indexes-and-query-plans của module SQL, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Chỉ mục hoạt động thế nào](01-how-indexes-work.md) | Quét cả bảng, cây B, tạo và xóa chỉ mục, đo trước và sau, chỉ mục có sẵn |
| 2 | [Chỉ mục ghép và chỉ mục unique](02-composite-and-unique.md) | Quy tắc cột bên trái, thứ tự cột, chỉ mục unique, chỉ mục cho khóa ngoại |
| 3 | [Đọc kế hoạch thực thi](03-explain.md) | `EXPLAIN`, `EXPLAIN ANALYZE`, đọc kế hoạch của H2, kế hoạch của phép nối |
| 4 | [Truy vấn dùng được chỉ mục và cái giá](04-sargable-and-cost.md) | Hàm trên cột, `LIKE` bắt đầu bằng `%`, độ chọn lọc thấp, chi phí ghi, khi nào nên tạo chỉ mục |
| 5 | [Thực hành](05-practice.md) | Cấu trúc thư mục, các bài thực hành, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Chỉ mục và chỉ mục ghép, mục 1 đến 12 |
| `images/02-page.png` | Kế hoạch thực thi và cái giá, mục 13 đến 23 |

## Kiến thức cần có

- [Ràng buộc](../../02-constraints/notes/README.md): khóa chính, `UNIQUE`, khóa ngoại.
- [Truy vấn cơ bản](../../04-querying-basics/notes/README.md): `WHERE`, `LIKE`, phân trang keyset.
- [Nối bảng](../../06-joins/notes/README.md): cách nối nhiều bảng.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Tự tạo bảng một triệu dòng như trong ghi chú, chạy `EXPLAIN` và đo thời gian trước và sau khi tạo chỉ mục.
4. Mọi số đo thời gian trong phần này phụ thuộc máy chạy. Hãy so sánh **tỷ lệ** giữa các cách, đừng so con số tuyệt đối.
