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
└── 00-introduction/
    ├── theory/
    │   ├── calculator-maven/        Calculator và CalculatorTest với Maven
    │   └── calculator-console/      cùng code, chạy bằng console launcher
    └── exercises/
        ├── ex01-first-test/
        ├── ex02-expected-actual/
        ├── ex03-assert-throws/
        ├── ex04-read-failure/
        ├── ex05-failure-vs-error/
        ├── ex06-console-launcher/
        ├── ex07-junit4-to-jupiter/
        ├── ex08-string-utils/
        ├── ex09-test-pyramid/
        └── ex10-find-bug/
```

---

## 5.2 Nội dung từng dự án

| Dự án | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `calculator-maven` | Ghi chú 3, 4 | BOM, `junit-jupiter`, test qua, test hỏng, `mvn test` |
| `calculator-console` | Ghi chú 2, 3 | Biên dịch bằng `javac`, chạy bằng console launcher, đọc cây kết quả |

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `package org.junit.jupiter.api does not exist` ở `src/test/java` | Thiếu phụ thuộc | Thêm `junit-jupiter` scope `test` |
| `package org.junit.jupiter.api does not exist` ở `src/main/java` | Lớp test đặt nhầm vào code chính, nơi không thấy thư viện scope `test` | Chuyển sang `src/test/java` |
| Thông báo `expected: <5> but was: <6>` đọc ngược nghĩa | Đảo thứ tự tham số | `assertEquals(expected, actual)` |
| Import nhầm `org.junit.Test` | Dùng annotation JUnit 4 | `org.junit.jupiter.api.Test` |
| Test JUnit 4 chạy với cảnh báo Vintage deprecated | Dự án còn test cũ | Chuyển sang Jupiter |
| Gradle báo không tìm thấy test | Thiếu `useJUnitPlatform()` | Thêm vào `tasks.test` |

---

## 5.4 Thử nhanh với dòng lệnh

```text
mvn test
mvn test -Dtest=CalculatorTest
javac -d out -cp junit-platform-console-standalone-6.1.3.jar *.java
java -jar junit-platform-console-standalone-6.1.3.jar execute -cp out --scan-classpath --details-theme=ascii
```

---

## 5.5 Bài tập

1. **Test đầu tiên**: tạo dự án Maven có `Calculator` với `add`, `subtract`, `multiply`. Viết mỗi phương thức một test.

2. **Expected và actual**: cố tình viết `assertEquals(calc.add(2, 3), 6)`. Đọc thông báo lỗi, giải thích vì sao gây nhầm lẫn, rồi sửa.

3. **Ngoại lệ**: thêm `divide`, viết test chia cho 0 bằng `assertThrows` và kiểm tra thông báo ngoại lệ.

4. **Đọc lỗi**: viết một test hỏng vì assertion, một test hỏng vì `NullPointerException`. Chỉ ra dòng nào trong stack trace là của bạn.

5. **Failure và error**: chạy bài 4 bằng Maven, ghi lại dòng `Tests run` và hai phần `Failures`, `Errors`.

6. **Console launcher**: tải `junit-platform-console-standalone`, biên dịch và chạy test bằng `javac`, `java` không qua Maven.

7. **Chuyển từ JUnit 4**: cho lớp test dùng `org.junit.Test`, `@Before`, `@Ignore`. Viết lại bằng Jupiter.

8. **StringUtils**: viết `reverse`, `isPalindrome`, `countVowels` và đủ test cho chuỗi rỗng, chuỗi một ký tự, chuỗi có dấu cách.

9. **Kim tự tháp**: với một ứng dụng bán hàng, liệt kê ba ví dụ test cho mỗi tầng unit, integration, end-to-end.

10. **Tìm bug**: lớp test sau có năm vấn đề, hãy tìm và sửa:

```java
import org.junit.Test;
import static org.junit.jupiter.api.Assertions.*;

class CalculatorTest {
    Calculator calc = new Calculator();

    @Test
    void add() {
        System.out.println(calc.add(2, 3));
    }

    @Test
    void divide() {
        assertEquals(calc.divide(10, 2), 5);
    }

    @Test
    void divideByZero() {
        try {
            calc.divide(1, 0);
        } catch (ArithmeticException e) {
        }
    }

    void subtract() {
        assertEquals(1, calc.subtract(3, 2));
    }
}
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Vì sao cần kiểm thử tự động, FIRST, kim tự tháp kiểm thử.
- Platform, Jupiter, Vintage, yêu cầu Java 17 của JUnit 6.
- Cài JUnit với Maven và Gradle bằng BOM.
- Viết test với `@Test`, `assertEquals`, `assertThrows`.
- Đọc trạng thái test, phân biệt failure và error, đọc stack trace.
