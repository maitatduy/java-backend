# Notes: File I/O

Ghi chú chi tiết cho phần 24-file-io, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Tổng quan I/O](01-io-overview.md) | `java.io` và `java.nio.file`, luồng byte và luồng ký tự, decorator, bộ đệm, charset, try-with-resources |
| 2 | [Path và Files](02-path-and-files.md) | Tạo và ghép `Path`, đọc ghi file nhỏ, kiểm tra, tạo, sao chép, di chuyển, xóa, exception thường gặp |
| 3 | [Đọc ghi file lớn và nhị phân](03-large-and-binary-files.md) | `BufferedReader`, `Files.lines`, `BufferedWriter`, luồng byte, `transferTo`, xử lý CSV, bẫy mã hóa |
| 4 | [Thư mục và thực hành tốt](04-directories-and-best-practices.md) | `list`, `walk`, `find`, glob, tài nguyên trong classpath, path traversal, upload file trong Spring |
| 5 | [Thực hành](05-practice.md) | Các file nên viết, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Tổng quan, `Path` và `Files`, mục 1 đến 10 |
| `images/02-page.png` | File lớn, nhị phân, thư mục và thực hành tốt, mục 11 đến 20 |

## Kiến thức cần có trước

- [Exception](../../15-exceptions/notes/README.md): checked exception, try-with-resources.
- [Stream](../../21-streams/notes/README.md): `Files.lines`, `Files.walk` trả về stream.
- [String](../../07-strings/notes/README.md): `split`, `join`, `getBytes`.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Tạo một thư mục thử nghiệm, viết chương trình đọc, ghi, sao chép, liệt kê file trong đó.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
