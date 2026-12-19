# 1. Cấu trúc một test tốt

## Mục lục

1. [Arrange Act Assert](#11-arrange-act-assert)
2. [Một hành vi mỗi test](#12-một-hành-vi-mỗi-test)
3. [Đặt tên test](#13-đặt-tên-test)
4. [Nguyên tắc FIRST](#14-nguyên-tắc-first)
5. [Dấu hiệu test có vấn đề](#15-dấu-hiệu-test-có-vấn-đề)
6. [Câu hỏi ôn tập](#16-câu-hỏi-ôn-tập)

---

## 1.1 Arrange Act Assert

Mỗi test chia làm ba phần, cách nhau một dòng trống:

```java
@Test void memberGetsTenPercentOffOnBigOrder() {
    PriceCalculator calc = new PriceCalculator();      // Arrange: chuẩn bị

    int price = calc.finalPrice(200, true);            // Act: gọi đúng một hành động

    assertThat(price).isEqualTo(180);                  // Assert: kiểm tra kết quả
}
```

| Phần | Nội dung | Gợi ý |
|---|---|---|
| Arrange | Tạo đối tượng, dữ liệu, stub | Dài quá thì đưa vào phương thức hỗ trợ hoặc `@BeforeEach` |
| Act | Gọi code cần test | Thường đúng một dòng |
| Assert | Kiểm tra kết quả, `verify` | Kiểm tra hành vi, không kiểm tra cách cài đặt |

Phong cách **Given When Then** ở [Mockito](../../05-mockito/notes/04-spies-bdd-and-best-practices.md) là cùng ý tưởng với tên khác.

---

## 1.2 Một hành vi mỗi test

Test kiểm tra nhiều hành vi thì khi hỏng không biết hành vi nào sai, và assertion đầu tiên hỏng sẽ che các assertion sau.

| Không nên | Nên |
|---|---|
| `testFinalPrice` kiểm tra khách thường, thành viên, giá âm | Ba test, mỗi test một trường hợp |
| Act gọi ba hàm khác nhau | Mỗi test một Act |

Nhiều assertion về **cùng một kết quả** thì không sao, ví dụ kiểm tra các trường của một đối tượng bằng `assertAll` hoặc AssertJ.

---

## 1.3 Đặt tên test

Tên test là tài liệu. Khi hỏng, báo cáo chỉ hiện tên test.

| Kiểu | Ví dụ |
|---|---|
| Hành vi mong đợi | `memberGetsTenPercentOffOnBigOrder` |
| Điều kiện và kết quả | `finalPrice_negativePrice_throws` |
| `@DisplayName` | `"Thành viên được giảm 10% khi mua từ 100"` |

Tránh `test1`, `testFinalPrice`, `shouldWork`. Chọn một kiểu và dùng thống nhất trong dự án.

---

## 1.4 Nguyên tắc FIRST

| Chữ | Nghĩa | Vi phạm thường gặp |
|---|---|---|
| **F**ast | Nhanh, chạy cả bộ trong vài giây | Kết nối cơ sở dữ liệu thật, `Thread.sleep` |
| **I**ndependent | Không phụ thuộc test khác, thứ tự nào cũng qua | Biến `static` dùng chung, xem ghi chú 4 |
| **R**epeatable | Chạy ở đâu, lúc nào cũng cùng kết quả | `LocalDate.now()`, mạng, múi giờ |
| **S**elf-validating | Tự báo qua hoặc hỏng, không cần đọc log | Test chỉ in ra màn hình, không assert |
| **T**imely | Viết cùng lúc với code | Viết test sau khi code đã chạy trên production |

---

## 1.5 Dấu hiệu test có vấn đề

| Dấu hiệu | Vì sao có hại | Cách sửa |
|---|---|---|
| `if`, vòng lặp trong test | Test có thể sai mà không ai biết | Tách thành nhiều test hoặc dùng test tham số hóa |
| Test không có assertion | Luôn qua | Thêm assertion về kết quả |
| Tính kết quả mong đợi bằng cùng công thức với code | Sai cùng nhau | Ghi giá trị cụ thể: `180` thay vì `200 * 90 / 100` |
| Test phương thức `private` qua reflection | Gắn chặt cài đặt | Test qua phương thức `public` |
| `catch` ngoại lệ rồi bỏ qua | Che lỗi | `assertThrows` |
| Arrange dài hàng chục dòng | Khó đọc, lớp quá nhiều phụ thuộc | Phương thức tạo dữ liệu, xem lại thiết kế |

---

## 1.6 Câu hỏi ôn tập

1. Ba phần của Arrange Act Assert là gì? Phần Act thường dài bao nhiêu?
2. Vì sao mỗi test chỉ nên kiểm tra một hành vi?
3. Khi nào nhiều assertion trong một test là chấp nhận được?
4. Kể hai kiểu đặt tên test tốt.
5. Giải thích năm chữ của FIRST và một vi phạm cho mỗi chữ.
6. Vì sao không nên tính kết quả mong đợi bằng cùng công thức với code?
7. Làm gì khi muốn test một phương thức `private`?
