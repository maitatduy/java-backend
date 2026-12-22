# Notes: Controller REST

Ghi chú chi tiết cho phần 01-rest-controllers, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [HTTP và REST](01-http-and-rest.md) | Cấu trúc request và response, phương thức, mã trạng thái, các nguyên tắc REST |
| 2 | [Controller và mapping](02-controllers-and-mapping.md) | `@RestController` và `@Controller`, `@RequestMapping`, đường dẫn cố định và biến, 404, 405, 406 |
| 3 | [Lấy dữ liệu từ request](03-request-data.md) | `@PathVariable`, `@RequestParam`, `@RequestHeader`, `@RequestBody`, các lỗi 400 và 415 |
| 4 | [Trả về response](04-responses.md) | Đối tượng trả về, `ResponseEntity`, 201 kèm `Location`, 204, 404, `@ResponseStatus` |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các file nên viết, cách chạy, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | HTTP, REST và mapping, mục 1 đến 13 |
| `images/02-page.png` | Request và response, mục 14 đến 25 |

## Kiến thức cần có

- Đã xong [phần 00](../../00-introduction/notes/README.md), chạy được `GET /hello`.
- Java record, `List`, `Map`, `Optional`.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc ghi chú 1 với `curl -v` mở sẵn, tự xem từng dòng của request và response.
3. Ở ghi chú 2 và 3, mỗi annotation viết một endpoint nhỏ, rồi cố ý gọi sai để thấy 400, 404, 405, 415.
4. Ở ghi chú 4, với mỗi endpoint tự hỏi: thành công thì trả mã nào, không tìm thấy thì trả mã nào.
5. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
