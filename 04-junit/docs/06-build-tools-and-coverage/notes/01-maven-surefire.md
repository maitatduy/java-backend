# 1. Maven Surefire

## Mục lục

1. [Surefire là gì](#11-surefire-là-gì)
2. [Quy tắc tên lớp test](#12-quy-tắc-tên-lớp-test)
3. [Chọn test để chạy](#13-chọn-test-để-chạy)
4. [Lọc theo tag](#14-lọc-theo-tag)
5. [Bỏ qua test](#15-bỏ-qua-test)
6. [Báo cáo](#16-báo-cáo)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Surefire là gì

`maven-surefire-plugin` chạy test ở phase `test`. Maven 3.10.2 dùng sẵn Surefire 3.6.1, không cần khai báo trong `pom.xml`. Surefire tự nhận ra JUnit Platform khi thấy `junit-jupiter` trong dependency.

```xml
<dependencyManagement><dependencies>
  <dependency>
    <groupId>org.junit</groupId><artifactId>junit-bom</artifactId>
    <version>6.1.3</version><type>pom</type><scope>import</scope>
  </dependency>
</dependencies></dependencyManagement>
<dependencies>
  <dependency>
    <groupId>org.junit.jupiter</groupId><artifactId>junit-jupiter</artifactId>
    <scope>test</scope>
  </dependency>
</dependencies>
```

Kết quả thật:

```text
[INFO] --- surefire:3.6.1:test (default-test) @ m1 ---
```

---

## 1.2 Quy tắc tên lớp test

Surefire chỉ chạy lớp có tên khớp mẫu mặc định:

| Mẫu | Ví dụ |
|---|---|
| `**/Test*.java` | `TestPrice` |
| `**/*Test.java` | `PriceCalculatorTest` |
| `**/*Tests.java` | `PriceCalculatorTests` |
| `**/*TestCase.java` | `PriceTestCase` |

Thử với sáu lớp trong `src/test/java`, kết quả thật:

```text
Tests run: 1, ... -- in shop.PriceCalculatorTest
Tests run: 1, ... -- in shop.PriceCalculatorTests
Tests run: 3, ... -- in shop.TaggedTest
Tests run: 1, ... -- in shop.TestPrice
Tests run: 6, Failures: 0, Errors: 0, Skipped: 0
```

`PriceCheck` và `PriceTestHelper` có `@Test` nhưng **không chạy**, không cảnh báo gì. Đặt tên lớp test kết thúc bằng `Test` để tránh bị bỏ sót.

---

## 1.3 Chọn test để chạy

| Lệnh | Chạy |
|---|---|
| `mvn test -Dtest=PriceCalculatorTest` | Một lớp |
| `mvn test -Dtest='TaggedTest#fast*'` | Phương thức khớp mẫu |
| `mvn test -Dtest='Price*'` | Các lớp khớp mẫu |
| `mvn test -Dtest=PriceCheck` | Chỉ định rõ thì chạy được cả lớp không theo quy tắc tên |

Kết quả thật của `-Dtest='TaggedTest#fast*'`:

```text
RAN fastOne
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0
```

Tên không khớp lớp nào, kết quả thật:

```text
No tests matching pattern "NoSuchTest" were executed!
(Set -Dsurefire.failIfNoSpecifiedTests=false to ignore this error.)
```

---

## 1.4 Lọc theo tag

| Lệnh | Chạy |
|---|---|
| `mvn test -Dgroups=slow` | Test có tag `slow` |
| `mvn test -DexcludedGroups=slow` | Trừ tag `slow` |
| `mvn test -Dgroups='slow & !db'` | Biểu thức tag |

Với `slowDb` có tag `slow` và `db`, `slowOne` có tag `slow`, `fastOne` có tag `fast`, kết quả thật:

```text
-Dgroups='slow & !db'      ->  RAN slowOne
-DexcludedGroups=slow      ->  RAN fastOne
```

Muốn cố định trong `pom.xml`, cấu hình `groups` hoặc `excludedGroups` của plugin Surefire.

---

## 1.5 Bỏ qua test

| Lệnh | Biên dịch test | Chạy test |
|---|---|---|
| `mvn package -DskipTests` | Có | Không |
| `mvn package -Dmaven.test.skip=true` | Không | Không |

Kết quả thật: cả hai in `Tests are skipped.`, riêng `maven.test.skip` còn in `Not compiling test sources`.

Bỏ qua test chỉ dùng khi thật cần, ví dụ build nhanh trên máy. Đừng đưa vào pipeline CI.

---

## 1.6 Báo cáo

Surefire ghi báo cáo vào `target/surefire-reports`:

```text
TEST-shop.PriceCalculatorTest.xml
shop.PriceCalculatorTest.txt
```

File XML có định dạng mà Jenkins, GitHub Actions, GitLab đều đọc được để hiển thị kết quả test. Surefire phân biệt **Failures** do assertion sai và **Errors** do ngoại lệ khác, như đã thấy ở [đọc kết quả test](../../00-introduction/notes/04-reading-test-results.md).

---

## 1.7 Câu hỏi ôn tập

1. Surefire chạy ở phase nào? Có cần khai báo trong `pom.xml` không?
2. Kể bốn mẫu tên lớp mặc định. Lớp `PriceCheck` có chạy không?
3. Chạy một phương thức bằng `-Dtest` thế nào?
4. `-Dtest` không khớp lớp nào thì sao?
5. `-Dgroups` và `-DexcludedGroups` khác nhau thế nào?
6. `-DskipTests` khác `-Dmaven.test.skip=true` thế nào?
7. Báo cáo Surefire nằm ở đâu? Ai đọc file XML?
