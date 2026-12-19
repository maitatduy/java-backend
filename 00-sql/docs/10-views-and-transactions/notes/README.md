# Notes: View và giao dịch

Ghi chú chi tiết cho phần 10-views-and-transactions của module SQL, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [View](01-views.md) | Tạo và dùng view, view luôn mới, sửa dữ liệu qua view, phụ thuộc, hiệu năng |
| 2 | [Giao dịch và ACID](02-transactions-and-acid.md) | ACID, tự xác nhận, `COMMIT`, `ROLLBACK`, lỗi giữa chừng, `SAVEPOINT`, giao dịch trong Java |
| 3 | [Mức cô lập và các hiện tượng bất thường](03-isolation-levels.md) | Đọc bẩn, đọc không lặp lại, dòng ma, mất cập nhật, lệch ghi, bốn mức cô lập, MVCC |
| 4 | [Khóa và bế tắc](04-locks-and-deadlocks.md) | Khóa dòng, cập nhật nguyên tử, `FOR UPDATE`, `SKIP LOCKED`, khóa lạc quan, bế tắc |
| 5 | [Thực hành](05-practice.md) | Cấu trúc thư mục, các bài thực hành, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | View và giao dịch, mục 1 đến 12 |
| `images/02-page.png` | Mức cô lập và khóa, mục 13 đến 23 |

## Kiến thức cần có

- [Thay đổi dữ liệu](../../03-modifying-data/notes/README.md): `UPDATE`, `DELETE`, bọc thay đổi trong giao dịch.
- [Truy vấn con và CTE](../../07-subqueries-and-ctes/notes/README.md): view là CTE được lưu lại.
- [Chỉ mục](../../09-indexes-and-query-plans/notes/README.md): đọc kế hoạch của truy vấn trên view.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Ghi chú 3 và 4 cần **hai phiên** chạy song song. Mở hai cửa sổ H2 Console hoặc hai kết nối trong công cụ quản trị tới cùng một cơ sở dữ liệu, tắt tự xác nhận ở cả hai, rồi chạy từng câu theo đúng thứ tự `[A]` và `[B]`.
4. Mọi kết quả trong phần này chạy trên H2 2.4.240. Hành vi của các mức cô lập khác nhau giữa các hệ, những chỗ khác biệt đã được ghi rõ. Hãy chạy lại thí nghiệm trên hệ bạn dùng thật.
