# Notes: Bộ nhớ JVM và Garbage Collection

Ghi chú chi tiết cho phần 26-jvm-memory-and-gc, đi kèm bộ trang tóm tắt trong thư mục `images`.

Phần 00 đã giới thiệu kiến trúc JVM, stack và heap ở mức cơ bản. Phần này đi sâu vào cách JVM tổ chức bộ nhớ, cách garbage collector làm việc, và cách chẩn đoán lỗi bộ nhớ trong ứng dụng thật.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Các vùng nhớ của JVM](01-runtime-memory-areas.md) | Heap chia thế hệ, stack của thread, Metaspace, code cache, bộ nhớ ngoài heap, kích thước object |
| 2 | [Garbage Collection hoạt động thế nào](02-how-garbage-collection-works.md) | Object còn sống, GC root, giả thuyết thế hệ, Minor GC và Full GC, stop-the-world, các thuật toán thu gom |
| 3 | [Các bộ GC và kiểu tham chiếu](03-collectors-and-references.md) | Serial, Parallel, G1, ZGC, Shenandoah, chọn bộ GC, tham chiếu strong, soft, weak, phantom |
| 4 | [Tinh chỉnh và chẩn đoán](04-tuning-and-troubleshooting.md) | Tham số JVM, JVM trong container, các loại `OutOfMemoryError`, rò rỉ bộ nhớ, công cụ `jcmd`, `jstack`, heap dump |
| 5 | [Thực hành](05-practice.md) | Các file nên viết, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Vùng nhớ và cách GC hoạt động, mục 1 đến 10 |
| `images/02-page.png` | Bộ GC, tham chiếu, tinh chỉnh và chẩn đoán, mục 11 đến 20 |

## Kiến thức cần có trước

- [Kiến trúc JVM](../../00-introduction/notes/03-jvm-architecture.md) và [Stack, Heap](../../00-introduction/notes/04-stack-and-heap-memory.md) ở phần 00.
- [Vòng đời object](../../09-classes-and-objects/notes/04-object-lifecycle.md): tham chiếu, `null`, garbage collector cơ bản.
- [Multithreading](../../25-multithreading/notes/README.md): mỗi thread một stack, `ThreadLocal`.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Chạy chương trình với `-Xlog:gc` và một heap nhỏ để thấy GC hoạt động, rồi mở VisualVM quan sát.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
