# Notes: Nhập môn cấu trúc dữ liệu và giải thuật

Ghi chú chi tiết cho phần 00-introduction của module DSA, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [DSA là gì](01-what-is-dsa.md) | Cấu trúc dữ liệu, giải thuật, vì sao lập trình viên backend cần |
| 2 | [Ký hiệu Big-O](02-big-o.md) | Các bậc độ phức tạp thường gặp, quy tắc rút gọn |
| 3 | [Phân tích một đoạn code](03-analyzing-code.md) | Vòng lặp, chia đôi, đệ quy, bộ nhớ, trường hợp tốt và xấu, chi phí khấu hao |
| 4 | [Đo hiệu năng](04-measuring-performance.md) | `System.nanoTime`, khởi động JIT, thí nghiệm nhân đôi, JMH |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các bài thực hành, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | DSA là gì, Big-O, mục 1 đến 10 |
| `images/02-page.png` | Phân tích code, đo hiệu năng, mục 11 đến 20 |

## Kiến thức cần có

- Java cơ bản: vòng lặp, mảng, method, đệ quy đơn giản.
- Collections: `ArrayList`, `HashSet`, `HashMap`.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Mọi ví dụ là một file Java chạy được bằng `java TenFile.java` với Java 17 trở lên. Chạy lại để thấy số của máy bạn. Thời gian đo sẽ khác, nhưng tỉ lệ thì gần giống.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
