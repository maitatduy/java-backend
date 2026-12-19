# Notes: Đệ quy và quay lui

Ghi chú chi tiết cho phần 05-recursion-and-backtracking của module DSA, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Cơ bản về đệ quy](01-recursion-basics.md) | Trường hợp cơ sở, bước đệ quy, theo dõi lời gọi, cách suy nghĩ |
| 2 | [Call stack và giới hạn](02-call-stack-and-limits.md) | Khung stack, độ sâu tối đa, `-Xss`, Java không tối ưu đệ quy đuôi, đổi sang vòng lặp |
| 3 | [Chia để trị và ghi nhớ](03-divide-and-memoize.md) | Lũy thừa nhanh, tháp Hà Nội, đếm lời gọi, ghi nhớ kết quả |
| 4 | [Quay lui](04-backtracking.md) | Khuôn mẫu, tập con, hoán vị, tổ hợp, cắt nhánh, tám quân hậu |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các bài thực hành, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Đệ quy, call stack, chia để trị, mục 1 đến 10 |
| `images/02-page.png` | Quay lui, cắt nhánh, lỗi thường gặp, mục 11 đến 20 |

## Kiến thức cần có

- [Đệ quy và bộ nhớ](../../00-introduction/notes/03-analyzing-code.md) ở phần nhập môn.
- [Stack](../../03-stacks-and-queues/notes/01-stacks.md): call stack chính là một stack.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Với mỗi bài quay lui, vẽ cây lời gọi cho đầu vào nhỏ trước khi viết code.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
