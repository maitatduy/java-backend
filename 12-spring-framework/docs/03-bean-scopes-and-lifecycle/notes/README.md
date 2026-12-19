# Notes: Scope và vòng đời của bean

Ghi chú chi tiết cho phần 03-bean-scopes-and-lifecycle, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Scope của bean](01-bean-scopes.md) | singleton, prototype, scope web, lazy init, singleton và thread safety |
| 2 | [Phụ thuộc khác scope](02-scoped-dependencies.md) | Prototype trong singleton, ObjectProvider, scoped proxy, lookup method |
| 3 | [Callback vòng đời](03-lifecycle-callbacks.md) | Các giai đoạn vòng đời, @PostConstruct, @PreDestroy, ba cách callback, thứ tự |
| 4 | [Post processor](04-post-processors.md) | Aware interface, BeanPostProcessor, BeanFactoryPostProcessor, sự kiện của context |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các file nên viết, cách chạy, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Scope của bean, mục 1 đến 10 |
| `images/02-page.png` | Vòng đời và post processor, mục 11 đến 19 |

## Kiến thức cần có

- Đã xong phần 02-bean-configuration.
- Hiểu cơ bản về đa luồng: nhiều thread cùng sửa một biến sẽ gây sai dữ liệu.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Với mỗi scope, in `hashCode` của bean qua nhiều lần `getBean` để thấy khác biệt.
3. Ở ghi chú 3, thêm dòng in vào constructor, setter và mọi callback để tự vẽ lại thứ tự vòng đời.
4. Viết một `BeanPostProcessor` nhỏ in tên mọi bean, đó là cách tốt nhất để hiểu Spring xử lý annotation thế nào.
5. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
