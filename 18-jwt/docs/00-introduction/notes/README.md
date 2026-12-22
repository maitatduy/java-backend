# Notes: Giới thiệu JWT

Ghi chú chi tiết cho phần 00-introduction, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Vì sao dùng token](01-why-tokens.md) | Session và token, không trạng thái, khi nào không nên dùng JWT |
| 2 | [Cấu trúc JWT](02-jwt-structure.md) | Ba phần, Base64URL, các claim chuẩn, payload ai cũng đọc được |
| 3 | [Thuật toán ký](03-signing-algorithms.md) | HS256 và RS256, khóa bí mật và cặp khóa, JWS và JWE |
| 4 | [Luồng Bearer](04-bearer-flow.md) | Lấy token, gửi header `Authorization`, resource server kiểm tra |
| 5 | [Thực hành](05-practice.md) | Cấu trúc code, các file nên viết, cách chạy, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Token và cấu trúc JWT, mục 1 đến 13 |
| `images/02-page.png` | Thuật toán ký và luồng Bearer, mục 14 đến 27 |

## Kiến thức cần có

- Module 17 Spring Security: chuỗi filter, `Authentication`, HTTP Basic, phân quyền.
- [Module 13](../../../../13-spring-boot-rest-api/docs/00-introduction/notes/README.md): xây REST API với Spring Boot.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Tự lấy một token, giải mã từng phần bằng công cụ dòng lệnh, rồi đọc lại ghi chú 2.
3. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
