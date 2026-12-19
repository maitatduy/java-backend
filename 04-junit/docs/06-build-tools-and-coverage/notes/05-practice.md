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
├── 03-parameterized-tests/
├── 04-conditions-and-extensions/
├── 05-mockito/
└── 06-build-tools-and-coverage/
    ├── theory/
    │   ├── maven-coverage/          pom.xml với Surefire, JaCoCo, ngưỡng 80%
    │   └── gradle-coverage/         build.gradle.kts với jacoco, lọc tag, testLogging
    └── exercises/
        ├── ex01-naming-rules/
        ├── ex02-select-tests/
        ├── ex03-tag-filter/
        ├── ex04-gradle-tags/
        ├── ex05-jacoco-report/
        ├── ex06-branch-coverage/
        ├── ex07-coverage-threshold/
        ├── ex08-assertion-free-test/
        ├── ex09-parallel/
        └── ex10-find-bug/
```

---

## 5.2 Nội dung từng dự án

| Dự án | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `maven-coverage` | Ghi chú 1, 3 | Quy tắc tên lớp, `-Dtest`, `-Dgroups`, JaCoCo ba goal, ngưỡng |
| `gradle-coverage` | Ghi chú 2, 3, 4 | `useJUnitPlatform`, `--tests`, `includeTags`, `jacocoTestCoverageVerification`, chạy song song |

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| Lớp có `@Test` nhưng Maven không chạy | Tên không khớp mẫu `*Test`, `Test*`, `*Tests`, `*TestCase` | Đổi tên lớp |
| Maven chạy ít test hơn Gradle | Gradle quét bytecode, Surefire theo tên | Thống nhất quy tắc tên |
| `No tests matching pattern ... were executed!` | `-Dtest` sai tên | Sửa mẫu, hoặc `-Dsurefire.failIfNoSpecifiedTests=false` |
| `> Task :test UP-TO-DATE`, không test nào chạy | Không có gì thay đổi | `gradle test --rerun` |
| Không thấy `System.out` trong Gradle | Mặc định không in | `testLogging { showStandardStreams = true }` |
| `mvn test` không kiểm tra ngưỡng | `check` gắn vào phase `verify` | `mvn verify` |
| Coverage không đổi sau khi xóa test | Dữ liệu cũ trong `target` | `mvn clean verify` |
| SonarQube không đọc được coverage | Thiếu báo cáo XML | `xml.required = true` trong Gradle |
| Coverage cao nhưng vẫn có bug | Test không có assertion đủ mạnh | Đọc lại test, dùng mutation testing |
| Test hỏng ngẫu nhiên sau khi bật song song | Test dùng chung trạng thái | `@ResourceLock`, `@Execution(SAME_THREAD)` |

---

## 5.4 Thử nhanh với dòng lệnh

```text
mvn test -Dtest='TaggedTest#fast*'
mvn test -Dgroups='slow & !db'
mvn clean verify
gradle test --tests 'shop.TaggedTest.fast*'
gradle test -Ptags=fast --rerun
gradle test jacocoTestCoverageVerification
```

---

## 5.5 Bài tập

1. **Quy tắc tên**: tạo năm lớp test với các tên `OrderTest`, `TestOrder`, `OrderTests`, `OrderCheck`, `OrderSpec`. Dự đoán lớp nào Maven chạy, rồi kiểm chứng. Làm lại với Gradle.

2. **Chọn test**: chạy một lớp, một phương thức, một nhóm phương thức theo mẫu bằng cả Maven và Gradle.

3. **Lọc tag Maven**: gắn tag `fast`, `slow`, `db` cho sáu test. Chạy `slow & !db`, rồi loại `db` bằng `-DexcludedGroups`.

4. **Lọc tag Gradle**: cấu hình để `gradle test -Ptags=...` và `-PexcludeTags=...` đều hoạt động.

5. **Báo cáo JaCoCo**: thêm JaCoCo vào Maven và Gradle, mở báo cáo HTML, chụp lại một dòng xanh, một dòng vàng, một dòng đỏ.

6. **Branch coverage**: với `PriceCalculator`, viết thêm test để đạt 100% branch. Đếm số test tối thiểu cần có.

7. **Ngưỡng**: đặt ngưỡng 80% INSTRUCTION và 70% BRANCH. Cho build hỏng, đọc thông báo, rồi viết test để build qua.

8. **Coverage không có assertion**: viết một test đạt 100% không có assertion. Sửa một phép tính trong code, xác nhận test vẫn qua. Viết lại test cho đúng.

9. **Song song**: tạo hai lớp, mỗi lớp ba test ngủ 300 ms. Đo thời gian với ba cách đặt `mode.default` và `mode.classes.default`.

10. **Tìm bug**: dự án sau có năm vấn đề, hãy tìm và sửa:

```kotlin
plugins { java; jacoco }
dependencies {
    testImplementation(platform("org.junit:junit-bom:6.1.3"))
    testImplementation("org.junit.jupiter:junit-jupiter")
}
tasks.test {
    testLogging { events("failed") }
}
tasks.jacocoTestCoverageVerification {
    violationRules { rule { limit { minimum = "1.00".toBigDecimal() } } }
}
```

Biết rằng: nhóm muốn SonarQube đọc coverage, và nhóm hay viết test cho getter chỉ để đạt ngưỡng.

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Surefire: quy tắc tên, `-Dtest`, `-Dgroups`, `-DskipTests` và `-Dmaven.test.skip`, báo cáo.
- Gradle: `useJUnitPlatform`, launcher, `--tests`, `includeTags`, `UP-TO-DATE`, `testLogging`.
- JaCoCo: bốn counter, dòng vàng, cấu hình Maven và Gradle, ngưỡng, `clean verify`.
- Coverage đo gì và không đo gì, mutation testing, chạy song song và cách giữ an toàn.
