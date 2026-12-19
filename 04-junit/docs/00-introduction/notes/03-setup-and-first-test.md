# 3. Cài đặt và test đầu tiên

## Mục lục

1. [Cấu trúc thư mục](#31-cấu-trúc-thư-mục)
2. [Cài đặt với Maven](#32-cài-đặt-với-maven)
3. [Cài đặt với Gradle](#33-cài-đặt-với-gradle)
4. [Viết test đầu tiên](#34-viết-test-đầu-tiên)
5. [Chạy test](#35-chạy-test)
6. [Câu hỏi ôn tập](#36-câu-hỏi-ôn-tập)

---

## 3.1 Cấu trúc thư mục

```text
shop/
├── pom.xml
└── src/
    ├── main/java/shop/Calculator.java          code chính
    └── test/java/shop/CalculatorTest.java      test, cùng package
```

- Test nằm ở `src/test/java`, không đóng gói vào jar.
- Lớp test **cùng package** với lớp được test, nên dùng được thành viên mức package.
- Tên lớp test: tên lớp được test thêm hậu tố `Test`.

---

## 3.2 Cài đặt với Maven

```xml
<properties>
  <maven.compiler.release>17</maven.compiler.release>
</properties>

<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>org.junit</groupId>
      <artifactId>junit-bom</artifactId>
      <version>6.1.3</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>

<dependencies>
  <dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>
    <scope>test</scope>
  </dependency>
</dependencies>
```

- BOM quản lý phiên bản, nên `junit-jupiter` không ghi `<version>`.
- `junit-jupiter` kéo theo ba artifact: `junit-jupiter-api` và `junit-jupiter-params` scope `compile`, `junit-jupiter-engine` scope `runtime`.
- Maven 3.10.2 dùng sẵn Surefire 3.6.1, chạy JUnit Platform mà không cần cấu hình thêm.

---

## 3.3 Cài đặt với Gradle

```kotlin
dependencies {
    testImplementation(platform("org.junit:junit-bom:6.1.3"))
    testImplementation("org.junit.jupiter:junit-jupiter")
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
}

tasks.test {
    useJUnitPlatform()
}
```

Thiếu `useJUnitPlatform()`, Gradle không tìm thấy test Jupiter nào. Chi tiết ở module Gradle.

---

## 3.4 Viết test đầu tiên

```java
package shop;

public class Calculator {
    public int add(int a, int b) { return a + b; }
    public int divide(int a, int b) { return a / b; }
}
```

```java
package shop;

import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

class CalculatorTest {
    Calculator calc = new Calculator();

    @Test
    void addTwoNumbers() {
        assertEquals(5, calc.add(2, 3));
    }

    @Test
    void divideByZero() {
        ArithmeticException ex = assertThrows(ArithmeticException.class, () -> calc.divide(1, 0));
        assertEquals("/ by zero", ex.getMessage());
    }
}
```

| Thành phần | Ý nghĩa |
|---|---|
| `@Test` | Đánh dấu phương thức là một test |
| `assertEquals(expected, actual)` | Giá trị **mong đợi** đứng trước, giá trị **thật** đứng sau |
| `assertThrows` | Test qua khi đoạn code ném đúng loại ngoại lệ |
| Không `public` | Jupiter không yêu cầu lớp và phương thức test là `public` |
| `static import` | Gọi `assertEquals` thay vì `Assertions.assertEquals` |

Phương thức test trả về `void`, không có tham số, trừ các trường hợp đặc biệt ở phần 02 và 03.

---

## 3.5 Chạy test

| Cách chạy | Lệnh |
|---|---|
| Maven | `mvn test` |
| Gradle | `gradle test` |
| IDE | Nút chạy cạnh lớp hoặc phương thức test |
| Console launcher | `java -jar junit-platform-console-standalone-6.1.3.jar execute -cp out --scan-classpath` |

Console launcher là một jar chứa sẵn JUnit, chạy được không cần Maven hay Gradle. Tiện để thử nhanh. Các ví dụ trong module này dùng nó với `--details-theme=ascii` để in cây kết quả.

Kết quả thật với Maven khi mọi test qua:

```text
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.251 s -- in shop.PriceCalculatorTest
```

---

## 3.6 Câu hỏi ôn tập

1. Test đặt ở thư mục nào? Vì sao lớp test cùng package với lớp được test?
2. Vì sao dùng `junit-bom`? Khai báo trong Maven thế nào?
3. Gradle cần thêm dòng nào để chạy test Jupiter?
4. Trong `assertEquals`, tham số nào đứng trước?
5. Jupiter có yêu cầu lớp test `public` không?
6. Kể bốn cách chạy test.
