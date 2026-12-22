# Notes: Tài liệu API, client và vận hành

Ghi chú chi tiết cho phần 07-docs-and-clients, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [OpenAPI và springdoc](01-openapi-springdoc.md) | Đặc tả OpenAPI, springdoc tự sinh tài liệu, Swagger UI, annotation mô tả, lọc đường dẫn |
| 2 | [RestClient](02-restclient.md) | Gọi API khác từ Spring Boot, xử lý 4xx, `onStatus`, `exchange`, timeout |
| 3 | [CORS](03-cors.md) | Chính sách cùng nguồn, preflight, cấu hình CORS toàn cục, những lỗi hay gặp |
| 4 | [Đưa API ra môi trường thật](04-production.md) | Actuator, nén response, tắt tài liệu, timeout, tắt máy nhẹ nhàng, danh sách kiểm tra |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các file nên viết, cách chạy, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Tài liệu API và RestClient, mục 1 đến 14 |
| `images/02-page.png` | CORS và môi trường thật, mục 15 đến 26 |

## Kiến thức cần có

- Đã xong [phần 06](../../06-testing-rest-apis/notes/README.md): `RestClient` trong test, `@SpringBootTest`.
- [Phần 05](../../05-api-design/notes/README.md): thiết kế endpoint, mã trạng thái, header `ETag`, `Location`.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Ở ghi chú 1, mở Swagger UI trong trình duyệt và gọi thử API ngay trên trang.
3. Ở ghi chú 2, cho một endpoint ngủ vài giây để thấy client chờ mãi khi không có timeout.
4. Ghi chú 3 dễ hiểu nhất khi thử bằng `curl` với header `Origin`, rồi mới thử trong trình duyệt.
5. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
