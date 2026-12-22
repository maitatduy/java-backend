# Notes: Thiết kế API

Ghi chú chi tiết cho phần 05-api-design, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Tài nguyên và URL](01-resources-and-urls.md) | Danh từ thay vì động từ, số nhiều, phân cấp, quy ước đặt tên, hành động không phải CRUD |
| 2 | [Phương thức, idempotency và mã trạng thái](02-methods-and-status.md) | An toàn và idempotent, POST và PUT, DELETE lặp lại, PUT và PATCH, JSON Merge Patch, HEAD và OPTIONS |
| 3 | [ETag và cập nhật đồng thời](03-etag-and-concurrency.md) | Mất cập nhật, `If-Match` và 412, `If-None-Match` và 304, `ShallowEtagHeaderFilter` |
| 4 | [Phân trang, lọc và phiên bản](04-pagination-and-versioning.md) | Phân trang theo trang và theo con trỏ, sắp xếp, lọc, versioning, thay đổi phá vỡ |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các file nên viết, cách chạy, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | URL, phương thức và PATCH, mục 1 đến 13 |
| `images/02-page.png` | ETag, phân trang và phiên bản, mục 14 đến 27 |

## Kiến thức cần có

- Đã xong [phần 04](../../04-exception-handling/notes/README.md): mã trạng thái lỗi, ProblemDetail.
- [Phần 01](../../01-rest-controllers/notes/README.md): các phương thức HTTP và `ResponseEntity`.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Ở ghi chú 1, lấy một API bạn từng viết và đặt lại toàn bộ URL theo quy tắc.
3. Ở ghi chú 2, gửi cùng một request hai lần với mỗi phương thức và quan sát trạng thái thay đổi thế nào.
4. Ghi chú 3 cần hai cửa sổ dòng lệnh: đóng vai hai người cùng sửa một sản phẩm.
5. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
