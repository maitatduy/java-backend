# Notes: AOP trong Spring

Ghi chú chi tiết cho phần 05-aop, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Khái niệm AOP](01-aop-concepts.md) | Logic cắt ngang, thuật ngữ, bật AOP, aspect đầu tiên, JoinPoint |
| 2 | [Các loại advice](02-advice-types.md) | @Before, @AfterReturning, @AfterThrowing, @After, @Around, thứ tự nhiều aspect |
| 3 | [Biểu thức pointcut](03-pointcut-expressions.md) | execution, within, @annotation, bean, args, ghép điều kiện, @Pointcut, annotation tự định nghĩa |
| 4 | [Proxy và giới hạn](04-proxies-and-limitations.md) | JDK proxy và CGLIB, self-invocation, giới hạn, AOP có sẵn trong Spring |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các file nên viết, cách chạy, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Khái niệm AOP và các loại advice, mục 1 đến 9 |
| `images/02-page.png` | Pointcut, proxy và giới hạn, mục 10 đến 20 |

## Kiến thức cần có

- Đã xong phần 03, đặc biệt mục `BeanPostProcessor` trả về proxy.
- Hiểu interface, kế thừa, annotation và reflection cơ bản trong Java.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Viết một aspect log đơn giản và chạy được trước khi đọc chi tiết các loại advice.
3. Ở ghi chú 3, mỗi loại biểu thức pointcut thử ít nhất một lần, cố ý viết sai để thấy advice không chạy.
4. Ghi chú 4 là phần quan trọng nhất cho phỏng vấn: tự tái hiện lỗi self-invocation và in tên class của proxy.
5. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
