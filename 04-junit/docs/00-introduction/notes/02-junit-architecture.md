# 2. Kiến trúc JUnit 6

## Mục lục

1. [Lịch sử ngắn](#21-lịch-sử-ngắn)
2. [Ba thành phần](#22-ba-thành-phần)
3. [Engine Vintage](#23-engine-vintage)
4. [Phiên bản và yêu cầu Java](#24-phiên-bản-và-yêu-cầu-java)
5. [Các thư viện đi kèm](#25-các-thư-viện-đi-kèm)
6. [Câu hỏi ôn tập](#26-câu-hỏi-ôn-tập)

---

## 2.1 Lịch sử ngắn

| Phiên bản | Đặc điểm |
|---|---|
| JUnit 4 | Một file jar, `org.junit.Test`, `@Before`, `@RunWith` |
| JUnit 5 | Tách thành Platform, Jupiter, Vintage. Package `org.junit.jupiter.api` |
| JUnit 6 | Giữ kiến trúc của JUnit 5, mọi phần dùng chung một số phiên bản, yêu cầu Java 17 |

Code test viết cho JUnit 5 dùng `org.junit.jupiter.api` vẫn chạy trên JUnit 6. Tài liệu này dùng **JUnit 6.1.3**, bản ổn định mới nhất trên Maven Central lúc viết.

---

## 2.2 Ba thành phần

```text
IDE, Maven Surefire, Gradle, console launcher
                  |
           JUnit Platform          khởi chạy, tìm test, báo kết quả
             /         \
   Jupiter engine    Vintage engine    engine khác
   (test mới)        (test JUnit 4)
```

| Thành phần | Vai trò | Artifact chính |
|---|---|---|
| **Platform** | Nền chung: tìm test, chạy engine, báo kết quả cho IDE và công cụ build | `junit-platform-launcher` |
| **Jupiter** | API để viết test: `@Test`, `Assertions`, extension, và engine chạy chúng | `junit-jupiter` |
| **Vintage** | Engine chạy test JUnit 3 và 4 cũ trên Platform | `junit-vintage-engine` |

Lợi ích của việc tách: IDE và công cụ build chỉ cần nói chuyện với Platform. Muốn dùng framework test khác, chỉ cần một engine mới.

Kết quả thật khi chạy bằng console launcher, cây kết quả cho thấy rõ các engine:

```text
+-- JUnit Platform Suite [OK]
+-- JUnit Jupiter [OK]
| '-- CalculatorTest [OK]
|   +-- addTwoNumbers() [OK]
'-- JUnit Vintage [OK]
```

---

## 2.3 Engine Vintage

Chạy một test JUnit 4 dùng `org.junit.Test` qua JUnit 6, kết quả thật:

```text
(1) [INFO] The JUnit Vintage engine is deprecated and should only be used temporarily
while migrating tests to JUnit Jupiter or another testing framework with native JUnit Platform support.

'-- JUnit Vintage [OK]
  '-- OldTest [OK]
    '-- legacy [OK]
```

Vintage chỉ dùng **tạm thời** khi chuyển dự án cũ. Dự án mới không thêm Vintage.

Nhận biết code JUnit 4 trong dự án cũ:

| JUnit 4 | Jupiter |
|---|---|
| `org.junit.Test` | `org.junit.jupiter.api.Test` |
| `@Before`, `@After` | `@BeforeEach`, `@AfterEach` |
| `@BeforeClass`, `@AfterClass` | `@BeforeAll`, `@AfterAll` |
| `@Ignore` | `@Disabled` |
| `@RunWith`, `@Rule` | `@ExtendWith` |
| Lớp và phương thức phải `public` | Không cần `public` |

---

## 2.4 Phiên bản và yêu cầu Java

- JUnit 6 yêu cầu **Java 17** trở lên.
- Platform, Jupiter, Vintage cùng số phiên bản 6.1.3. Dùng **BOM** `org.junit:junit-bom` để khỏi ghi phiên bản từng artifact.
- Phiên bản mới có thể có bản thử nghiệm như `6.2.0-M1`. Dự án thật dùng bản ổn định.

---

## 2.5 Các thư viện đi kèm

JUnit lo việc chạy test. Hai thư viện hay dùng thêm:

| Thư viện | Vai trò | Phần học |
|---|---|---|
| AssertJ 3.27.7 | Assertion dạng chuỗi, thông báo lỗi chi tiết | Phần 01 |
| Mockito 5.25.0 | Tạo đối tượng giả để tách lớp đang test khỏi phụ thuộc | Phần 05 |

---

## 2.6 Câu hỏi ôn tập

1. JUnit 6 khác JUnit 5 ở điểm nào? Code JUnit 5 có chạy trên JUnit 6 không?
2. Ba thành phần Platform, Jupiter, Vintage làm gì?
3. Vì sao tách Platform riêng có lợi cho IDE và công cụ build?
4. Khi nào cần Vintage? JUnit 6 cảnh báo gì về Vintage?
5. Kể năm khác biệt giữa annotation JUnit 4 và Jupiter.
6. JUnit 6 yêu cầu Java bao nhiêu? BOM giúp gì?
