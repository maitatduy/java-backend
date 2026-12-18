# Notes: Giới thiệu Maven

Ghi chú chi tiết cho phần 00-introduction của module Maven, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Build tool là gì](01-what-is-a-build-tool.md) | Build thủ công bằng `javac`, vấn đề quản lý thư viện, Maven giải quyết gì, so sánh với Ant và Gradle |
| 2 | [Cài đặt Maven](02-installing-maven.md) | JDK, tải và giải nén, biến môi trường, `mvn -v`, Maven trong IntelliJ |
| 3 | [Cấu trúc thư mục chuẩn](03-standard-directory-layout.md) | Convention over configuration, `src/main/java`, `src/test/java`, `resources`, `target` |
| 4 | [Dự án đầu tiên và Maven Wrapper](04-first-project-and-wrapper.md) | Archetype, `pom.xml` tối thiểu, `mvn package`, đọc log build, `mvnw` |
| 5 | [Thực hành](05-practice.md) | Cấu trúc thư mục, các dự án nên tạo, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Build tool, cài đặt, cấu trúc thư mục, mục 1 đến 10 |
| `images/02-page.png` | Dự án đầu tiên, đọc log build, Maven Wrapper, mục 11 đến 20 |

## Kiến thức cần có

- Java Core: package, class, method `main`.
- Đã từng biên dịch bằng `javac` và chạy bằng `java` ở phần 00 của Java Core.
- Dùng được terminal: `cd`, `ls` hoặc `dir`, biến môi trường.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Cài Maven và tạo được dự án đầu tiên trước khi sang phần 01.
4. Chạy từng lệnh trong terminal, không chỉ bấm nút trong IDE, để hiểu IDE đang làm gì thay bạn.
5. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
