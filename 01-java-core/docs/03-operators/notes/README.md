# Notes: Toán tử trong Java

Ghi chú chi tiết cho phần 03-operators, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Toán tử số học và gán](01-arithmetic-and-assignment.md) | Cộng trừ nhân chia, chia nguyên, chia lấy dư, nối chuỗi, tăng giảm, gán kết hợp |
| 2 | [So sánh và logic](02-comparison-and-logical.md) | Toán tử so sánh, so sánh số thực, logic, short-circuit, ba ngôi, instanceof |
| 3 | [Toán tử bit](03-bitwise-operators.md) | AND, OR, XOR, NOT, dịch bit, ứng dụng thực tế |
| 4 | [Độ ưu tiên và thứ tự tính](04-precedence-and-evaluation.md) | Bảng ưu tiên, tính kết hợp, thứ tự tính toán hạng, các bẫy thường gặp |
| 5 | [Thực hành](05-practice.md) | Các file nên viết, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Số học, gán, so sánh và logic, mục 1 đến 10 |
| `images/02-page.png` | Ba ngôi, toán tử bit và độ ưu tiên, mục 11 đến 20 |

## Kiến thức cần có trước

- [Biến](../../01-variables/notes/README.md): khai báo, gán giá trị.
- [Kiểu dữ liệu](../../02-data-types/notes/README.md): kiểu primitive, ép kiểu, nâng kiểu trong biểu thức.

Toán tử luôn làm việc trên giá trị có kiểu, nên phần nâng kiểu và chia nguyên ở bài kiểu dữ liệu sẽ được dùng lại nhiều lần ở đây.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Đoán kết quả của mỗi ví dụ trước, sau đó chạy thử trong `jshell` để kiểm tra.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
