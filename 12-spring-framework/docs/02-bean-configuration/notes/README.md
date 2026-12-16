# Notes: Cấu hình bean

Ghi chú chi tiết cho phần 02-bean-configuration, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Cấu hình bằng XML](01-xml-configuration.md) | File beans.xml, constructor-arg, property, namespace context, khi nào còn gặp XML |
| 2 | [Component scanning](02-component-scanning.md) | Stereotype annotation, @ComponentScan, bộ lọc, tên bean |
| 3 | [Java config](03-java-configuration.md) | @Configuration, @Bean, proxy CGLIB, @Import, bean từ thư viện, chia cấu hình |
| 4 | [Autowiring và Qualifier](04-autowiring-and-qualifiers.md) | @Primary, @Qualifier, annotation qualifier tự định nghĩa, generic, chọn cách cấu hình |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các file nên viết, cách chạy, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Ba cách cấu hình, @Primary và @Qualifier, mục 1 đến 10 |
| `images/02-page.png` | Chọn bean và tổ chức cấu hình, mục 11 đến 20 |

## Kiến thức cần có

- Đã xong phần 01-ioc-and-di, hiểu constructor injection và cách container tìm bean.
- Đọc được file XML cơ bản.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Viết cùng một ứng dụng nhỏ bằng cả ba cách: XML, quét annotation, Java config. So sánh độ dài và độ rõ ràng.
3. Ở ghi chú 3, thử bỏ `@Configuration` để thấy object bị tạo hai lần.
4. Ở ghi chú 4, tạo hai bean cùng kiểu và thử lần lượt từng cách chọn bean.
5. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
