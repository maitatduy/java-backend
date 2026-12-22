# Notes: Hiệu năng

Ghi chú chi tiết cho phần 05-performance, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Lỗi N+1](01-n-plus-one.md) | 13 câu SQL cho 12 đơn hàng, cách đo bằng `StatementInspector` và thống kê của Hibernate |
| 2 | [Fetch join và EntityGraph](02-fetch-join-and-entity-graph.md) | Một câu `join`, `@EntityGraph`, phân trang kèm fetch collection làm trong bộ nhớ |
| 3 | [Batch fetch](03-batch-fetch.md) | `default_batch_fetch_size`, `in (?,...)`, so sánh các cách nạp |
| 4 | [Ghi theo lô](04-batch-writes.md) | `jdbc.batch_size`, `IDENTITY` không gom lô được, `flush` và `clear` theo lô |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các file nên viết, cách chạy, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | N+1, fetch join và EntityGraph, mục 1 đến 17 |
| `images/02-page.png` | Batch fetch và ghi theo lô, mục 18 đến 33 |

## Môi trường thử

Như [phần 00](../../00-introduction/notes/README.md). Dữ liệu mẫu được thêm 10 khách hàng, mỗi khách một đơn hàng hai dòng chi tiết, tổng cộng 12 đơn hàng và 23 dòng chi tiết. Số câu SQL được đếm bằng `SqlCapture`, một `StatementInspector` ghi lại mọi câu Hibernate gửi đi.

## Kiến thức cần có

- [Phần 03](../../03-relationships/notes/README.md): nạp lười, proxy, `EAGER` mặc định.
- [Phần 04](../../04-persistence-context/notes/README.md): persistence context, flush.
- [Phần 02](../../02-queries/notes/README.md): JPQL, projection, phân trang.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Ở ghi chú 1, đếm câu SQL trước khi sửa bất cứ thứ gì.
3. Ở ghi chú 2 và 3, áp dụng từng cách rồi đếm lại.
4. Ở ghi chú 4, bật thống kê Hibernate và đọc dòng `JDBC batches`.
5. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
