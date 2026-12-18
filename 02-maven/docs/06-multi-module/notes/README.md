# Notes: Dự án nhiều module

Ghi chú chi tiết cho phần 06-multi-module của module Maven, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Parent và aggregator](01-parent-and-aggregator.md) | Vì sao chia module, thẻ `modules`, thẻ `parent`, `relativePath`, kết hợp hai vai trò |
| 2 | [Kế thừa và cấu hình dùng chung](02-inheritance-and-shared-config.md) | Những gì được kế thừa, `dependencyManagement` và `pluginManagement` ở parent, phụ thuộc giữa module, `${revision}` |
| 3 | [Reactor và build một phần](03-reactor-and-partial-builds.md) | Thứ tự build, `-pl`, `-am`, `-amd`, `-rf`, vòng lặp phụ thuộc, build song song |
| 4 | [Thiết kế cấu trúc dự án](04-designing-project-structure.md) | Cách chia module cho backend, Spring Boot nhiều module, parent và BOM, những sai lầm hay gặp |
| 5 | [Thực hành](05-practice.md) | Cấu trúc thư mục, các dự án nên tạo, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Parent, aggregator, kế thừa, mục 1 đến 10 |
| `images/02-page.png` | Reactor, build một phần, thiết kế cấu trúc, mục 11 đến 20 |

## Kiến thức cần có

- [Super POM và kế thừa](../../01-pom-basics/notes/04-super-pom-and-effective-pom.md): cơ chế kế thừa POM.
- [dependencyManagement](../../02-dependencies/notes/04-dependency-management-and-bom.md): quản lý phiên bản tập trung.
- [Cấu hình plugin](../../05-plugins/notes/01-configuring-plugins.md): `pluginManagement`.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Tự dựng dự án ba module ở ghi chú 3, chạy các lệnh `-pl`, `-am`, `-amd` và quan sát danh sách module được build.
4. Cố ý tạo vòng lặp phụ thuộc giữa hai module để thấy lỗi.
5. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
