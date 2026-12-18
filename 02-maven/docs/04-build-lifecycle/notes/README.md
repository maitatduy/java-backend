# Notes: Vòng đời build

Ghi chú chi tiết cho phần 04-build-lifecycle của module Maven, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Lifecycle và phase](01-lifecycles-and-phases.md) | Ba lifecycle, các phase của `default`, gọi một phase chạy mọi phase trước nó |
| 2 | [Plugin, goal và binding](02-plugins-goals-and-bindings.md) | Plugin và goal, prefix, gọi goal trực tiếp, binding mặc định theo `packaging` |
| 3 | [Execution và binding tùy chỉnh](03-executions-and-custom-bindings.md) | Thẻ `executions`, gắn goal vào phase, thứ tự trong cùng phase, `default-cli`, bỏ qua execution |
| 4 | [Tham số dòng lệnh](04-command-line-options.md) | Kết hợp phase và goal, bỏ qua test, chạy một test, `-e`, `-X`, `-T`, `-rf`, lệnh dùng hằng ngày và trong CI |
| 5 | [Thực hành](05-practice.md) | Cấu trúc thư mục, các dự án nên tạo, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Lifecycle, phase, plugin và goal, mục 1 đến 10 |
| `images/02-page.png` | Execution, binding tùy chỉnh, tham số dòng lệnh, mục 11 đến 20 |

## Kiến thức cần có

- [Dự án đầu tiên](../../00-introduction/notes/04-first-project-and-wrapper.md): đọc log build, các lệnh dùng hằng ngày.
- [Super POM](../../01-pom-basics/notes/04-super-pom-and-effective-pom.md): phiên bản plugin mặc định.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Với mỗi lệnh `mvn`, đoán trước những dòng `---` sẽ xuất hiện trong log rồi chạy để kiểm chứng.
4. Gắn thử một goal vào một phase như ghi chú 3.
5. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
