# Notes: Câu lệnh rẽ nhánh trong Java

Ghi chú chi tiết cho phần 04-conditional-statements, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Câu lệnh if](01-if-statement.md) | if, if else, else if, if lồng nhau, dangling else, ngoặc nhọn, bẫy dấu chấm phẩy |
| 2 | [Câu lệnh switch](02-switch-statement.md) | switch cổ điển, break, fall-through, kiểu dùng được, switch mũi tên |
| 3 | [Switch expression](03-switch-expression.md) | switch trả về giá trị, yield, bao quát mọi trường hợp, null, pattern matching |
| 4 | [Viết rẽ nhánh gọn gàng](04-clean-branching.md) | Guard clause, giảm if lồng nhau, chọn if hay switch, lỗi thường gặp |
| 5 | [Thực hành](05-practice.md) | Các file nên viết, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Câu lệnh if và các biến thể, mục 1 đến 10 |
| `images/02-page.png` | switch, switch expression và pattern matching, mục 11 đến 20 |

## Kiến thức cần có trước

- [Toán tử](../../03-operators/notes/README.md): toán tử so sánh, logic, short-circuit, ba ngôi.

Mọi điều kiện trong câu lệnh rẽ nhánh đều là biểu thức `boolean` được tạo ra từ các toán tử đó.

## Lưu ý về phiên bản Java

Dự án đang dùng **Java 17**. Bảng dưới cho biết tính năng nào chạy được:

| Tính năng | Có từ | Chạy được với Java 17 |
|---|---|---|
| switch với `String` | Java 7 | Có |
| switch mũi tên, switch expression, `yield` | Java 14 | Có |
| Pattern matching cho `instanceof` | Java 16 | Có |
| Pattern matching cho switch, `case null`, `when` | Java 21 | Không, cần nâng lên Java 21 |

Phần pattern matching cho switch vẫn được ghi lại để bạn biết, vì đây là cách viết phổ biến trong code Java hiện đại.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Chạy thử từng ví dụ, đặc biệt các ví dụ về fall-through và dangling else.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
