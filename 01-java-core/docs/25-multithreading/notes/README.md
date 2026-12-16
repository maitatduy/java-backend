# Notes: Multithreading

Ghi chú chi tiết cho phần 25-multithreading, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Cơ bản về thread](01-thread-basics.md) | Process và thread, vì sao cần đa luồng, tạo thread, `start` và `run`, vòng đời, `join`, `sleep`, `interrupt`, daemon |
| 2 | [Đồng bộ hóa](02-synchronization.md) | Race condition, tính nguyên tử, `synchronized`, `volatile`, lớp `Atomic`, `ReentrantLock`, deadlock |
| 3 | [Executor và Future](03-executors-and-futures.md) | Thread pool, `ExecutorService`, `Callable`, `Future`, `shutdown`, `CompletableFuture`, `@Async` trong Spring |
| 4 | [Tiện ích đồng thời và thực hành tốt](04-concurrent-utilities-and-best-practices.md) | `ConcurrentHashMap`, `BlockingQueue`, `CountDownLatch`, `ThreadLocal`, bất biến, bean không trạng thái, virtual thread |
| 5 | [Thực hành](05-practice.md) | Các file nên viết, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Thread và đồng bộ hóa, mục 1 đến 10 |
| `images/02-page.png` | Executor, CompletableFuture, tiện ích đồng thời, mục 11 đến 20 |

## Kiến thức cần có trước

- [Exception](../../15-exceptions/notes/README.md): `InterruptedException`, `ExecutionException`.
- [Collections](../../19-collections/notes/README.md): collection nào không an toàn giữa thread.
- [Lambda và functional interface](../../20-lambdas-and-functional-interfaces/notes/README.md): `Runnable`, `Callable`, `Supplier`.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Chạy ví dụ race condition nhiều lần, quan sát kết quả thay đổi, rồi sửa bằng ba cách khác nhau.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
