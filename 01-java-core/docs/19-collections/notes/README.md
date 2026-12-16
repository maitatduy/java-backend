# Notes: Collections Framework

Ghi chú chi tiết cho phần 19-collections, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Tổng quan Collections Framework](01-collections-overview.md) | Cây interface, `Collection` và `Map`, chọn cấu trúc nào, collection bất biến |
| 2 | [List](02-lists.md) | `ArrayList` bên trong, `LinkedList`, độ phức tạp, `Arrays.asList`, `List.of`, duyệt và `ConcurrentModificationException`, sắp xếp |
| 3 | [Set và Map](03-sets-and-maps.md) | `HashSet`, `TreeSet`, `HashMap` hoạt động thế nào, hợp đồng `equals` và `hashCode`, method hữu ích của `Map` |
| 4 | [Queue, Deque và tiện ích](04-queues-and-utilities.md) | `ArrayDeque`, `PriorityQueue`, ngăn xếp, class `Collections`, bản chỉ đọc và bản sao, collection cho nhiều thread |
| 5 | [Thực hành](05-practice.md) | Các file nên viết, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Tổng quan và List, mục 1 đến 10 |
| `images/02-page.png` | Set, Map, Queue và tiện ích, mục 11 đến 20 |

## Kiến thức cần có trước

- [Mảng](../../06-arrays/notes/README.md): so sánh với collection.
- [Trừu tượng và interface](../../13-abstraction-and-interfaces/notes/README.md): `Comparable`, `Comparator`.
- [Wrapper class](../../16-wrapper-classes/notes/README.md) và [generics](../../18-generics/notes/README.md).
- [Class và Object](../../09-classes-and-objects/notes/README.md): `equals` và `hashCode`.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Mở mã nguồn `ArrayList` và `HashMap` trong IDE, đọc method `add`, `grow`, `put`, `hash`.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
