# Notes: Quan hệ giữa các entity

Ghi chú chi tiết cho phần 03-relationships, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [ManyToOne và OneToMany](01-many-to-one-and-one-to-many.md) | Khóa ngoại thành tham chiếu, `mappedBy`, DDL, `EAGER` mặc định của `@ManyToOne` |
| 2 | [Phía sở hữu](02-owning-side.md) | Chỉ một phía được ghi xuống CSDL, method trợ giúp giữ hai phía đồng bộ |
| 3 | [Cascade và orphanRemoval](03-cascade-and-orphan-removal.md) | Lưu và xóa theo cha, xóa con bị bỏ rơi, `TransientObjectException`, xóa cha còn con |
| 4 | [Nạp lười và ManyToMany](04-lazy-and-many-to-many.md) | Proxy, `getId` không cần truy vấn, `LazyInitializationException`, `List` và `Set` trong `@ManyToMany` |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các file nên viết, cách chạy, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Ánh xạ quan hệ và phía sở hữu, mục 1 đến 18 |
| `images/02-page.png` | Cascade, nạp lười và ManyToMany, mục 19 đến 36 |

## Môi trường thử

Như [phần 00](../../00-introduction/notes/README.md). Phần lớn thí nghiệm dùng các entity `Category`, `Product`, `Customer`, `Order`, `OrderItem` của dữ liệu mẫu. Thí nghiệm về `EAGER` mặc định và `@ManyToMany` dùng ứng dụng riêng của phần 01.

## Kiến thức cần có

- [Phần 01](../../01-entity-mapping/notes/README.md): entity, khóa, `equals` và `hashCode`.
- [SQL phần 06](../../../../00-sql/docs/06-joins/notes/README.md): `JOIN`, khóa ngoại.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Ở ghi chú 1, vẽ sơ đồ bảng rồi vẽ sơ đồ entity, đối chiếu hai hình.
3. Ở ghi chú 2, chỉ thêm vào danh sách phía nghịch rồi kiểm tra CSDL.
4. Ở ghi chú 3, xóa một dòng chi tiết khỏi danh sách và đọc câu SQL.
5. Ở ghi chú 4, gọi `getName` của một proxy sau khi giao dịch đã đóng.
6. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
