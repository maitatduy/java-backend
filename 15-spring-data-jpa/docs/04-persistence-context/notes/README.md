# Notes: Persistence context

Ghi chú chi tiết cho phần 04-persistence-context, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Trạng thái của entity](01-entity-states.md) | Mới, được quản lý, tách rời, đã xóa, `merge` trả bản sao |
| 2 | [Bộ đệm cấp một](02-first-level-cache.md) | Một dòng một đối tượng trong một giao dịch, truy vấn JPQL vẫn chạy SQL |
| 3 | [Dirty checking và flush](03-dirty-checking-and-flush.md) | Tự phát hiện thay đổi, khi nào ghi xuống, `JdbcClient` không thấy thay đổi chưa flush, `readOnly` |
| 4 | [Khóa lạc quan và bi quan](04-locking.md) | `@Version` với JPA, `ObjectOptimisticLockingFailureException`, `@Lock` và `for update` |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các file nên viết, cách chạy, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Trạng thái và bộ đệm cấp một, mục 1 đến 17 |
| `images/02-page.png` | Dirty checking, flush và khóa, mục 18 đến 35 |

## Môi trường thử

Như [phần 00](../../00-introduction/notes/README.md), dùng dữ liệu mẫu. Giao dịch được mở bằng `TransactionTemplate` để thấy rõ ranh giới.

## Kiến thức cần có

- [Phần 00](../../00-introduction/notes/README.md) ghi chú 4: `save` với đối tượng mới và cũ, sửa trong và ngoài giao dịch.
- [Phần 03](../../03-relationships/notes/README.md): proxy và nạp lười.
- Module 14 Spring JDBC phần 04 và 05: `@Transactional`, khóa lạc quan bằng cột `version`.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Ở ghi chú 1, in `entityManager.contains(entity)` sau mỗi bước.
3. Ở ghi chú 2, đọc cùng một dòng hai lần trong một giao dịch và so sánh đối tượng bằng `==`.
4. Ở ghi chú 3, đọc câu SQL để thấy chính xác thời điểm `update` được gửi đi.
5. Ở ghi chú 4, chạy hai luồng cùng khóa một dòng.
6. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
