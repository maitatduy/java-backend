# 5. Thực hành

## Mục lục

1. [Cấu trúc thư mục gợi ý](#51-cấu-trúc-thư-mục-gợi-ý)
2. [Nội dung từng dự án](#52-nội-dung-từng-dự-án)
3. [Lỗi thường gặp](#53-lỗi-thường-gặp)
4. [Thử nhanh với dòng lệnh](#54-thử-nhanh-với-dòng-lệnh)
5. [Bài tập](#55-bài-tập)
6. [Tự kiểm tra](#56-tự-kiểm-tra)

---

## 5.1 Cấu trúc thư mục gợi ý

```text
04-junit/practice/
├── 00-introduction/
├── 01-assertions/
├── 02-lifecycle-and-organization/
└── 03-parameterized-tests/
    ├── theory/
    │   ├── validators/              EmailValidator, PasswordValidator với mọi loại nguồn
    │   │   └── src/test/resources/emails.csv
    │   └── shipping-fee/            ShippingFee với @CsvSource và @MethodSource
    └── exercises/
        ├── ex01-value-source/
        ├── ex02-null-and-empty/
        ├── ex03-enum-source/
        ├── ex04-csv-source/
        ├── ex05-csv-quoting/
        ├── ex06-csv-file/
        ├── ex07-method-source/
        ├── ex08-repeated/
        ├── ex09-dynamic/
        └── ex10-find-bug/
```

---

## 5.2 Nội dung từng dự án

| Dự án | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `validators` | Ghi chú 1, 2 | `@ValueSource`, `@NullAndEmptySource`, `@CsvFileSource`, tên hiển thị |
| `shipping-fee` | Ghi chú 2, 3 | Bảng phí theo cân nặng và vùng, đối tượng `Address` qua `@MethodSource` |

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `You must configure at least one arguments source` | Thiếu nguồn dữ liệu | Thêm `@ValueSource`, `@CsvSource` |
| `No ParameterResolver registered for parameter` | Nguồn ít cột hơn số tham số | Thêm cột hoặc bớt tham số |
| `Failed to convert String "abc" to type int` | Dữ liệu không chuyển được kiểu | Sửa dữ liệu hoặc kiểu tham số |
| Giá trị có dấu phẩy bị tách đôi | Thiếu dấu nháy đơn | `'Nguyen, An'` hoặc đổi `delimiter` |
| Nhận `null` thay vì chuỗi rỗng | Bỏ trống ô CSV | Viết `''` |
| `@MethodSource` báo không tìm thấy phương thức | Sai tên hoặc phương thức không static | Sửa tên, thêm `static` |
| `@CsvFileSource` không tìm thấy file | Sai đường dẫn classpath | File ở `src/test/resources`, đường dẫn bắt đầu bằng `/` |
| Dòng tiêu đề bị coi là dữ liệu | Thiếu `numLinesToSkip` | `numLinesToSkip = 1` |

---

## 5.4 Thử nhanh với dòng lệnh

```text
mvn test -Dtest=EmailValidatorTest
mvn test -Dtest='ShippingFeeTest#fee*'
java -jar junit-platform-console-standalone-6.1.3.jar execute -cp out --select-method=ParamTest#even(int)
```

---

## 5.5 Bài tập

1. **ValueSource**: gộp năm test `isPrime` thành một test với số nguyên tố, và một test với hợp số.

2. **Null và rỗng**: viết `PasswordValidator`. Test null, rỗng, dấu cách, quá ngắn đều không hợp lệ.

3. **EnumSource**: với enum `OrderStatus`, kiểm tra mọi trạng thái trừ `CANCELLED` đều chuyển được sang trạng thái tiếp theo.

4. **CsvSource**: viết bảng phí ship theo cân nặng gồm cột cân nặng, vùng, phí mong đợi. Đặt tên hiển thị dễ đọc.

5. **Dấu nháy**: tạo dữ liệu có tên chứa dấu phẩy, chuỗi rỗng, null. In ra để thấy giá trị thật nhận được.

6. **CsvFileSource**: chuyển bảng ở bài 4 sang file CSV, có dòng tiêu đề và chú thích.

7. **MethodSource**: test tổng tiền đơn hàng với đối tượng `Order` có danh sách `Item`. Dùng `Arguments.of`.

8. **RepeatedTest**: viết hàm sinh mã OTP 6 chữ số. Lặp 100 lần kiểm tra độ dài và chỉ có chữ số.

9. **Test động**: tạo thư mục có vài file `.json`. Mỗi file sinh một `DynamicTest` kiểm tra file đọc được.

10. **Tìm bug**: lớp test sau có năm vấn đề, hãy tìm và sửa:

```java
class FeeTest {
    Stream<Arguments> fees() {
        return Stream.of(Arguments.of(1, "HN", 20), Arguments.of(5, "HCM", 50));
    }

    @Test
    @ValueSource(ints = {1, 2, 3})
    void positive(int kg) { assertTrue(fee.of(kg, "HN") > 0); }

    @ParameterizedTest
    @CsvSource({"Ha Noi, Viet Nam, 20", "Da Nang, 30"})
    void byCity(String city, int expected) { assertEquals(expected, fee.city(city)); }

    @ParameterizedTest
    @MethodSource("fee")
    void table(int kg, String region, int expected) { assertEquals(expected, fee.of(kg, region)); }

    @ParameterizedTest
    @CsvFileSource(resources = "fees.csv")
    void fromFile(int kg, String region, int expected) { assertEquals(expected, fee.of(kg, region)); }
}
```

Biết rằng file `fees.csv` nằm ở `src/test/resources` và có dòng tiêu đề.

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- `@ParameterizedTest`, `@ValueSource`, null và rỗng, `@EnumSource`, chuyển kiểu.
- `@CsvSource`, tên hiển thị, dấu nháy, text block, `@CsvFileSource`.
- `@MethodSource`, `Arguments`, tên mặc định, chọn nguồn phù hợp.
- `@RepeatedTest`, `@TestFactory`, khác biệt về vòng đời.
