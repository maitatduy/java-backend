# 3. Đo coverage với JaCoCo

## Mục lục

1. [Coverage là gì](#31-coverage-là-gì)
2. [Ví dụ dùng xuyên suốt](#32-ví-dụ-dùng-xuyên-suốt)
3. [JaCoCo với Maven](#33-jacoco-với-maven)
4. [JaCoCo với Gradle](#34-jacoco-với-gradle)
5. [Đọc các counter](#35-đọc-các-counter)
6. [Ngưỡng tối thiểu](#36-ngưỡng-tối-thiểu)
7. [Câu hỏi ôn tập](#37-câu-hỏi-ôn-tập)

---

## 3.1 Coverage là gì

Code coverage đo **phần code đã được chạy** khi chạy test. JaCoCo gắn một Java agent vào JVM chạy test, ghi lại lệnh bytecode nào đã chạy, rồi xuất báo cáo.

Coverage trả lời câu hỏi "code nào **chưa** có test nào chạy qua". Nó không trả lời "code đã được kiểm tra đúng chưa", xem ghi chú 4.

---

## 3.2 Ví dụ dùng xuyên suốt

```java
public class PriceCalculator {                                          // dòng 3
    public int finalPrice(int price, boolean member) {
        if (price < 0) throw new IllegalArgumentException("gia am");    // dòng 5
        if (member && price >= 100) return price * 90 / 100;            // dòng 6
        if (member) return price - 5;                                   // dòng 7
        return price;                                                   // dòng 8
    }
    public String label(int price) {
        if (price > 1000) return "dat";                                 // dòng 11
        return "re";                                                    // dòng 12
    }
}
```

Chỉ có hai test:

```java
@Test void memberBigOrder() { assertThat(calc.finalPrice(200, true)).isEqualTo(180); }
@Test void guest()          { assertThat(calc.finalPrice(50, false)).isEqualTo(50); }
```

---

## 3.3 JaCoCo với Maven

```xml
<plugin>
  <groupId>org.jacoco</groupId>
  <artifactId>jacoco-maven-plugin</artifactId>
  <version>0.8.16</version>
  <executions>
    <execution><id>prepare</id><goals><goal>prepare-agent</goal></goals></execution>
    <execution><id>report</id><phase>test</phase><goals><goal>report</goal></goals></execution>
  </executions>
</plugin>
```

| Goal | Việc |
|---|---|
| `prepare-agent` | Gắn agent vào JVM mà Surefire sẽ chạy |
| `report` | Đọc `target/jacoco.exec`, xuất báo cáo |
| `check` | So với ngưỡng, ghi chú 3.6 |

Báo cáo trong `target/site/jacoco`: `index.html`, `jacoco.xml`, `jacoco.csv`.

---

## 3.4 JaCoCo với Gradle

```kotlin
plugins { java; jacoco }

tasks.test {
    useJUnitPlatform()
    finalizedBy(tasks.jacocoTestReport)
}
tasks.jacocoTestReport {
    reports { xml.required = true }
}
```

- Plugin `jacoco` có sẵn trong Gradle. Gradle 9.9.4 dùng JaCoCo 0.8.15 mặc định, đổi bằng `jacoco { toolVersion = "0.8.16" }`.
- `finalizedBy` để chạy báo cáo ngay sau `test`.
- Báo cáo HTML trong `build/reports/jacoco/test/html`.
- Báo cáo XML cần cho công cụ như SonarQube, phải bật `xml.required`.

---

## 3.5 Đọc các counter

Hai cấu hình trên cho cùng kết quả, kết quả thật trong `jacoco.csv`:

```text
INSTRUCTION_MISSED,INSTRUCTION_COVERED,BRANCH_MISSED,BRANCH_COVERED,LINE_MISSED,LINE_COVERED,...,METHOD_MISSED,METHOD_COVERED
16,20,5,5,2,5,...,1,2
```

| Counter | Đếm | Kết quả |
|---|---|---|
| INSTRUCTION | Lệnh bytecode | 20 trên 36 |
| BRANCH | Nhánh của `if`, `switch` | 5 trên 10 |
| LINE | Dòng có ít nhất một lệnh đã chạy | 5 trên 7 |
| METHOD | Phương thức | 2 trên 3, `label` chưa được gọi |

Chi tiết từng dòng, kết quả thật trong `jacoco.xml`:

```text
<line nr="5" mi="5" ci="2" mb="1" cb="1"/>
<line nr="7" mi="4" ci="2" mb="1" cb="1"/>
<line nr="11" mi="5" ci="0" mb="2" cb="0"/>
```

`mi`, `ci` là lệnh bỏ sót và đã chạy, `mb`, `cb` là nhánh bỏ sót và đã chạy.

- Dòng 5: điều kiện đã chạy nhưng `throw` chưa bao giờ chạy. Báo cáo HTML tô **vàng**.
- Dòng 7: nhánh `member` mà giá dưới 100 chưa được test.
- Dòng 11: không chạy gì, tô **đỏ**.

Dòng 5 và 7 vẫn được tính là LINE covered. Vì vậy **branch coverage** cho thông tin tốt hơn line coverage.

---

## 3.6 Ngưỡng tối thiểu

Maven, thêm execution `check`:

```xml
<execution><id>check</id><goals><goal>check</goal></goals>
  <configuration><rules><rule><element>BUNDLE</element><limits><limit>
    <counter>INSTRUCTION</counter><value>COVEREDRATIO</value><minimum>0.80</minimum>
  </limit></limits></rule></rules></configuration>
</execution>
```

Kết quả thật của `mvn verify`:

```text
[WARNING] Rule violated for bundle m2: instructions covered ratio is 0.55, but expected minimum is 0.80
[ERROR] Failed to execute goal org.jacoco:jacoco-maven-plugin:0.8.16:check (check) on project m2: Coverage checks have not been met.
```

Gradle:

```kotlin
tasks.jacocoTestCoverageVerification {
    violationRules { rule { limit { minimum = "0.80".toBigDecimal() } } }
}
```

Kết quả thật của `gradle jacocoTestCoverageVerification`:

```text
Rule violated for bundle shop-test: instructions covered ratio is 0.55, but expected minimum is 0.80
```

Goal `check` mặc định gắn vào phase `verify`. Kết quả thật: `mvn test` chỉ chạy `prepare-agent` và `report` rồi `BUILD SUCCESS`, `mvn verify` mới chạy `check`.

Cẩn thận: không `clean` thì lớp test cũ trong `target/test-classes` và dữ liệu cũ trong `target/jacoco.exec` vẫn được dùng. Thử thật: xóa một test khỏi `src/test/java` rồi chạy `mvn verify`, ngưỡng vẫn qua; chạy `mvn clean verify` mới thấy `Rule violated`. Khi đo coverage, chạy `mvn clean verify`.

---

## 3.7 Câu hỏi ôn tập

1. JaCoCo đo coverage bằng cách nào?
2. Ba goal của `jacoco-maven-plugin` làm gì?
3. Cấu hình JaCoCo trong Gradle thế nào? Báo cáo nằm ở đâu?
4. Kể bốn counter. Counter nào cho thông tin tốt hơn line?
5. Dòng màu vàng trong báo cáo HTML nghĩa là gì?
6. Đặt ngưỡng 80% thế nào? `mvn test` có kiểm tra ngưỡng không?
7. Vì sao nên chạy `mvn clean verify` khi đo coverage?
