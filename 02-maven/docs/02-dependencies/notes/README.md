# Notes: Quản lý phụ thuộc

Ghi chú chi tiết cho phần 02-dependencies của module Maven, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Khai báo phụ thuộc](01-declaring-dependencies.md) | Thẻ `dependency`, tìm thư viện trên Maven Central, Maven giải quyết phụ thuộc thế nào, lỗi thiếu thư viện |
| 2 | [Scope](02-dependency-scopes.md) | `compile`, `provided`, `runtime`, `test`, `system`, `import`, scope ảnh hưởng classpath và lan truyền |
| 3 | [Phụ thuộc bắc cầu và xung đột](03-transitive-and-conflicts.md) | Cây phụ thuộc, nearest wins, first declaration, `exclusions`, `optional`, lỗi do xung đột phiên bản |
| 4 | [dependencyManagement và BOM](04-dependency-management-and-bom.md) | Quản lý phiên bản tập trung, BOM, Spring Boot BOM, `dependency:analyze`, cập nhật và bảo mật thư viện |
| 5 | [Thực hành](05-practice.md) | Cấu trúc thư mục, các dự án nên tạo, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Khai báo phụ thuộc và scope, mục 1 đến 10 |
| `images/02-page.png` | Phụ thuộc bắc cầu, xung đột, BOM, mục 11 đến 20 |

## Kiến thức cần có

- [POM cơ bản](../../01-pom-basics/notes/README.md): tọa độ GAV, properties, effective POM.
- Hiểu classpath và lỗi `NoClassDefFoundError` ở phần Java Core.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Với mỗi thay đổi trong `dependencies`, chạy `mvn dependency:tree` để thấy kết quả.
4. Tự tạo xung đột phiên bản như ghi chú 3 và quan sát Maven chọn bản nào.
5. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
