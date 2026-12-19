# Notes: Java và test

Ghi chú chi tiết cho phần 04-java-and-testing của module Gradle, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Plugin java và source set](01-java-plugin-and-source-sets.md) | Plugin `java`, `java-library`, `application`, source set, thư mục quy ước, thêm thư mục mã nguồn |
| 2 | [Toolchain và biên dịch](02-toolchains-and-compilation.md) | Java toolchain, `javaToolchains`, tự tải JDK, tùy chọn trình biên dịch |
| 3 | [Chạy test](03-testing.md) | JUnit Platform, `testLogging`, báo cáo, `--tests`, tag, test tích hợp với JVM Test Suite |
| 4 | [Đóng gói và Spring Boot](04-packaging-and-spring-boot.md) | `jar`, manifest, sources jar, gói phân phối, plugin Spring Boot, `bootJar`, `bootRun` |
| 5 | [Thực hành](05-practice.md) | Cấu trúc thư mục, các dự án nên tạo, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Plugin java, source set, toolchain, mục 1 đến 10 |
| `images/02-page.png` | Test, đóng gói, Spring Boot, mục 11 đến 20 |

## Kiến thức cần có

- [Task vòng đời](../../02-tasks/notes/02-dependencies-and-ordering.md): `assemble`, `check`, `build`.
- [Configuration](../../03-dependencies/notes/01-configurations.md): `implementation`, `testImplementation`, `testRuntimeOnly`.
- [Platform](../../03-dependencies/notes/04-platforms-and-locking.md): `platform`, BOM.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Viết một class nhỏ có test JUnit, cố ý cho một test sai để đọc output và báo cáo HTML.
4. Tạo một dự án Spring Boot bằng Spring Initializr chọn Gradle Kotlin, đối chiếu từng dòng với ghi chú 4.
5. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
