# Notes: Ánh xạ entity

Ghi chú chi tiết cho phần 01-entity-mapping, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Cột và kiểu dữ liệu](01-columns-and-types.md) | Đặt tên cột, kiểu Java ứng với kiểu SQL, giá trị mặc định, `@Transient`, `@Lob`, ngày giờ |
| 2 | [Enum và converter](02-enums-and-converters.md) | `ORDINAL` và `STRING`, thêm giá trị vào giữa enum, `AttributeConverter` |
| 3 | [Embeddable và auditing](03-embeddables-and-auditing.md) | `@Embeddable`, `@AttributeOverride`, thời điểm tạo và sửa, người tạo và sửa |
| 4 | [Khóa và so sánh entity](04-ids-and-equality.md) | Sequence và `allocationSize`, `equals` và `hashCode` khi khóa do CSDL sinh |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các file nên viết, cách chạy, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Cột, kiểu, enum và converter, mục 1 đến 16 |
| `images/02-page.png` | Embeddable, auditing và khóa, mục 17 đến 35 |

## Môi trường thử

Như [phần 00](../../00-introduction/notes/README.md). Các thí nghiệm của phần này dùng một ứng dụng riêng với các entity `Ticket`, `Shop`, `Tag`, `Label`, để không đụng tới dữ liệu mẫu.

## Kiến thức cần có

- [Phần 00](../../00-introduction/notes/README.md): entity tối thiểu, DDL tự sinh, `JpaRepository`.
- [SQL phần 01](../../../../00-sql/docs/01-tables-and-data-types/notes/README.md): kiểu dữ liệu SQL.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Ở ghi chú 1, bật log DDL và đối chiếu từng trường với từng cột.
3. Ở ghi chú 2, tự tái hiện lỗi thêm giá trị vào giữa enum.
4. Ở ghi chú 3, đổi người dùng hiện tại giữa lúc tạo và lúc sửa.
5. Ở ghi chú 4, cho entity vào `HashSet` rồi lưu nó.
6. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
