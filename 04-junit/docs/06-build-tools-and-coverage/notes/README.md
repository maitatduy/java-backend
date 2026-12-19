# Notes: Build tool và coverage

Ghi chú chi tiết cho phần 06-build-tools-and-coverage của module JUnit, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Maven Surefire](01-maven-surefire.md) | Quy tắc tên lớp test, chọn test, lọc tag, báo cáo |
| 2 | [Gradle test task](02-gradle-test-task.md) | `useJUnitPlatform`, `--tests`, lọc tag, log, báo cáo |
| 3 | [Đo coverage với JaCoCo](03-jacoco.md) | Các counter, cấu hình Maven và Gradle, ngưỡng tối thiểu |
| 4 | [Cạm bẫy coverage và chạy song song](04-coverage-pitfalls-and-parallel.md) | Coverage 100% không có nghĩa là đúng, chạy test song song |
| 5 | [Thực hành](05-practice.md) | Cấu trúc thư mục, các dự án nên tạo, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Maven và Gradle chạy test, mục 1 đến 10 |
| `images/02-page.png` | Coverage và chạy song song, mục 11 đến 20 |

## Kiến thức cần có

- [Plugin Maven](../../../../02-maven/docs/05-plugins/notes/README.md): plugin, execution, goal.
- [Bắt đầu với JUnit](../../00-introduction/notes/README.md): cách chạy test và đọc kết quả.
- [Tag](../../02-lifecycle-and-organization/notes/04-tags-disabled-and-order.md): `@Tag` và biểu thức tag.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Thêm JaCoCo vào một dự án của bạn, mở báo cáo HTML và tìm các nhánh chưa được test.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
