# Notes: Repository

Ghi chú chi tiết cho phần 03-repositories của module Maven, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Các loại repository](01-repository-types.md) | Local, Maven Central, remote, thứ tự tìm kiếm, kho release và snapshot, Nexus và Artifactory |
| 2 | [Local repository](02-local-repository.md) | Cấu trúc thư mục, các file đi kèm, `install`, dọn dẹp, chế độ offline |
| 3 | [Remote repository và mirror](03-remote-repositories-and-mirrors.md) | Khai báo kho trong POM, `pluginRepositories`, chính sách cập nhật, mirror, chặn kho HTTP |
| 4 | [settings.xml](04-settings-xml.md) | Vị trí, cấu trúc, `servers`, `mirrors`, `profiles`, `proxies`, mã hóa mật khẩu, dùng trong CI |
| 5 | [Thực hành](05-practice.md) | Cấu trúc thư mục, các dự án nên tạo, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Các loại repository và local repository, mục 1 đến 10 |
| `images/02-page.png` | Remote repository, mirror, settings.xml, mục 11 đến 20 |

## Kiến thức cần có

- [Quản lý phụ thuộc](../../02-dependencies/notes/README.md): Maven tải thư viện thế nào, lỗi tải đã bị cache.
- [Tọa độ và phiên bản](../../01-pom-basics/notes/02-coordinates-and-versioning.md): SNAPSHOT và release, tọa độ ánh xạ thành đường dẫn.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Mở thư mục `~/.m2/repository` và tìm lại các thư viện đã dùng ở phần 02.
4. Tạo `~/.m2/settings.xml` của riêng mình, dùng `mvn help:effective-settings` để kiểm tra.
5. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
