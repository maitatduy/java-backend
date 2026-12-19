# Notes: Mockito

Ghi chú chi tiết cho phần 05-mockito của module JUnit, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Test double và mock](01-test-doubles-and-mocks.md) | Vì sao cần mock, các loại test double, `@Mock`, `@InjectMocks`, giới hạn |
| 2 | [Stubbing](02-stubbing.md) | `when`, `thenReturn`, `thenAnswer`, `thenThrow`, matcher, strict stubs |
| 3 | [Verification](03-verification.md) | `verify`, `times`, `never`, `ArgumentCaptor`, `InOrder` |
| 4 | [Spy, BDD và thực hành tốt](04-spies-bdd-and-best-practices.md) | `spy`, `doReturn`, `mockStatic`, `given`, khi nào không nên mock |
| 5 | [Thực hành](05-practice.md) | Cấu trúc thư mục, các dự án nên tạo, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Mock và stubbing, mục 1 đến 10 |
| `images/02-page.png` | Verification, spy, BDD, mục 11 đến 20 |

## Kiến thức cần có

- [Extension](../../04-conditions-and-extensions/notes/04-extensions.md): `MockitoExtension` là một extension.
- [Interface](../../../../01-java-core/docs/13-abstraction-and-interfaces/notes/README.md): lớp phụ thuộc vào interface thì dễ mock.
- [Lambda](../../../../01-java-core/docs/20-lambdas-and-functional-interfaces/notes/README.md): `thenAnswer`, `ArgumentMatcher`.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Viết `OrderService` phụ thuộc ba interface, test nó mà không có cơ sở dữ liệu, cổng thanh toán hay máy chủ email thật.
4. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
