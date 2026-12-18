# Notes: POM cơ bản

Ghi chú chi tiết cho phần 01-pom-basics của module Maven, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Cấu trúc pom.xml](01-pom-structure.md) | Các nhóm thẻ, `modelVersion`, thông tin dự án, `packaging`, thứ tự thẻ |
| 2 | [Tọa độ và phiên bản](02-coordinates-and-versioning.md) | `groupId`, `artifactId`, `version`, quy tắc đặt tên, SNAPSHOT và release, semantic versioning |
| 3 | [Properties](03-properties.md) | Biến tự định nghĩa, biến có sẵn, ghi đè bằng `-D`, cấu hình trình biên dịch, encoding |
| 4 | [Super POM và effective POM](04-super-pom-and-effective-pom.md) | Kế thừa ngầm, `help:effective-pom`, `help:evaluate`, lỗi kiểm tra POM |
| 5 | [Thực hành](05-practice.md) | Cấu trúc thư mục, các dự án nên tạo, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Cấu trúc POM, tọa độ, phiên bản, mục 1 đến 10 |
| `images/02-page.png` | Properties, trình biên dịch, Super POM, mục 11 đến 20 |

## Kiến thức cần có

- [Giới thiệu Maven](../../00-introduction/notes/README.md): cài đặt, cấu trúc thư mục chuẩn, `pom.xml` tối thiểu.
- Đọc được XML cơ bản: thẻ mở, thẻ đóng, thẻ lồng nhau.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Mở `pom.xml` của một dự án Spring Boot thật và gọi tên được từng thẻ.
4. Chạy `mvn help:effective-pom` để thấy những gì Maven ngầm thêm vào.
5. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
