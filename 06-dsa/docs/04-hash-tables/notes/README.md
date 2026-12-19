# Notes: Bảng băm

Ghi chú chi tiết cho phần 04-hash-tables của module DSA, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Bảng băm hoạt động thế nào](01-how-hashing-works.md) | Hàm băm, bucket, xung đột, nối chuỗi, tự cài bảng băm, hệ số tải |
| 2 | [hashCode và equals](02-hashcode-and-equals.md) | Hợp đồng giữa hai method, thiếu `hashCode`, khóa bị sửa, `record` |
| 3 | [HashMap trong Java](03-hashmap-in-java.md) | Hằng số bên trong, tăng dung lượng, chuyển sang cây, thứ tự duyệt, API hữu ích |
| 4 | [Các mẫu dùng bảng băm](04-hashing-patterns.md) | Đếm tần suất, hai số có tổng, nhóm từ đảo chữ, cache LRU, đo thật |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các bài thực hành, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Cơ chế băm, hashCode và equals, mục 1 đến 10 |
| `images/02-page.png` | HashMap trong Java, các mẫu bài, mục 11 đến 20 |

## Kiến thức cần có

- [Mảng](../../01-arrays-and-strings/notes/01-arrays.md) và [danh sách liên kết](../../02-linked-lists/notes/01-singly-linked-list.md): bảng băm là mảng các danh sách liên kết.
- [Chi phí khấu hao](../../00-introduction/notes/03-analyzing-code.md).

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Tự cài bảng băm ở ghi chú 1 trước khi đọc về `HashMap`.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
