# 3. Plugin kiểm thử

## Mục lục

1. [Unit test và test tích hợp](#31-unit-test-và-test-tích-hợp)
2. [maven-surefire-plugin](#32-maven-surefire-plugin)
3. [Quy tắc đặt tên test](#33-quy-tắc-đặt-tên-test)
4. [Cấu hình surefire thường dùng](#34-cấu-hình-surefire-thường-dùng)
5. [maven-failsafe-plugin](#35-maven-failsafe-plugin)
6. [JaCoCo đo độ phủ test](#36-jacoco-đo-độ-phủ-test)
7. [Báo cáo test](#37-báo-cáo-test)
8. [Câu hỏi ôn tập](#38-câu-hỏi-ôn-tập)

---

## 3.1 Unit test và test tích hợp

| | Unit test | Test tích hợp |
|---|---|---|
| Kiểm tra | Một class, một method, tách khỏi bên ngoài | Nhiều thành phần cùng nhau, có database, HTTP |
| Tốc độ | Mili giây | Giây tới phút |
| Phụ thuộc | Mock | Database thật, Testcontainers, server đang chạy |
| Plugin | **surefire** | **failsafe** |
| Phase | `test` | `integration-test`, `verify` |
| Đặt tên | `*Test` | `*IT` |

Tách hai loại để chạy unit test thường xuyên, nhanh, còn test tích hợp chạy ít hơn, ví dụ trong CI.

---

## 3.2 maven-surefire-plugin

Chạy unit test ở phase `test`. Hỗ trợ JUnit 5, JUnit 4, TestNG: tự nhận ra qua thư viện có trên classpath test.

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-surefire-plugin</artifactId>
    <version>3.2.5</version>
</plugin>
```

Test hỏng thì build **dừng ở phase `test`**, không đóng gói:

```text
[ERROR] Tests run: 2, Failures: 1, Errors: 0, Skipped: 0
[ERROR] There are test failures.
[INFO] BUILD FAILURE
```

Lỗi cũ hay gặp: surefire 2.x đi kèm Maven cũ **không chạy** test JUnit 5, và kết quả là `Tests run: 0` mà không báo lỗi. Dùng surefire từ 2.22 trở lên, tốt nhất 3.x.

---

## 3.3 Quy tắc đặt tên test

Surefire mặc định chỉ chạy class có tên khớp:

```text
**/Test*.java
**/*Test.java
**/*Tests.java
**/*TestCase.java
```

Kết quả thật với bốn class test cùng dự án:

| Class | Surefire chạy? | Failsafe chạy? |
|---|---|---|
| `AppTest` | Có | Không |
| `OrderTests` | Có | Không |
| `OrderIT` | Không | **Có** |
| `OrderCheck` | **Không** | Không |

`OrderCheck` có `@Test` nhưng **không bao giờ chạy**, và Maven không cảnh báo gì. Đây là lỗi âm thầm rất hay gặp: test viết xong, tưởng đã chạy, thực ra chưa.

Đổi quy tắc nếu thật sự cần:

```xml
<configuration>
    <includes>
        <include>**/*Check.java</include>
    </includes>
</configuration>
```

---

## 3.4 Cấu hình surefire thường dùng

```xml
<configuration>
    <!-- loại trừ -->
    <excludes>
        <exclude>**/*SlowTest.java</exclude>
    </excludes>

    <!-- chỉ chạy test có @Tag("fast") của JUnit 5 -->
    <groups>fast</groups>
    <excludedGroups>slow</excludedGroups>

    <!-- system property cho test -->
    <systemPropertyVariables>
        <spring.profiles.active>test</spring.profiles.active>
    </systemPropertyVariables>

    <!-- tham số JVM chạy test -->
    <argLine>-Xmx512m -Duser.timezone=UTC</argLine>

    <!-- chạy lại test chập chờn tối đa 2 lần -->
    <rerunFailingTestsCount>2</rerunFailingTestsCount>
</configuration>
```

| Tham số | User property | Ý nghĩa |
|---|---|---|
| `skipTests` | `skipTests` | Bỏ chạy test |
| `test` | `test` | Chỉ chạy test khớp mẫu |
| `groups`, `excludedGroups` | `groups`, `excludedGroups` | Lọc theo `@Tag` |
| `failIfNoTests` | `failIfNoTests` | Báo lỗi nếu không có test nào |
| `testFailureIgnore` | `maven.test.failure.ignore` | Test hỏng vẫn build tiếp. Tránh dùng |

Chạy song song test JUnit 5 nên cấu hình qua `junit-platform.properties` của JUnit, không qua surefire.

---

## 3.5 maven-failsafe-plugin

Chạy test tích hợp. Phải khai báo `executions` vì không có binding mặc định:

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-failsafe-plugin</artifactId>
    <version>3.2.5</version>
    <executions>
        <execution>
            <goals>
                <goal>integration-test</goal>
                <goal>verify</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

Log thật của `mvn verify`:

```text
[INFO] --- surefire:3.2.5:test (default-test) @ mini ---
[INFO] --- jar:3.4.1:jar (default-jar) @ mini ---
[INFO] --- failsafe:3.2.5:integration-test (default) @ mini ---
[INFO] --- failsafe:3.2.5:verify (default) @ mini ---
```

Vì sao failsafe có **hai** goal?

| Goal | Phase | Việc |
|---|---|---|
| `integration-test` | `integration-test` | Chạy test, **không** dừng build khi hỏng |
| `verify` | `verify` | Kiểm tra kết quả, lúc này mới báo thất bại |

Lý do: phase `post-integration-test` nằm giữa hai goal, dùng để **dọn dẹp** như tắt server, xóa container. Nếu dừng ngay khi test hỏng, việc dọn dẹp không chạy và tài nguyên bị bỏ lại.

Hệ quả: chạy `mvn integration-test` thì test hỏng vẫn báo `BUILD SUCCESS`. Luôn dùng **`mvn verify`**.

Quy tắc tên mặc định của failsafe: `**/IT*.java`, `**/*IT.java`, `**/*ITCase.java`.

---

## 3.6 JaCoCo đo độ phủ test

**Độ phủ**, code coverage, là tỉ lệ dòng code được test chạy qua.

```xml
<plugin>
    <groupId>org.jacoco</groupId>
    <artifactId>jacoco-maven-plugin</artifactId>
    <version>0.8.12</version>
    <executions>
        <execution>
            <id>prepare</id>
            <goals><goal>prepare-agent</goal></goals>
        </execution>
        <execution>
            <id>report</id>
            <phase>verify</phase>
            <goals><goal>report</goal></goals>
        </execution>
        <execution>
            <id>check</id>
            <goals><goal>check</goal></goals>
            <configuration>
                <rules>
                    <rule>
                        <element>BUNDLE</element>
                        <limits>
                            <limit>
                                <counter>LINE</counter>
                                <value>COVEREDRATIO</value>
                                <minimum>0.80</minimum>
                            </limit>
                        </limits>
                    </rule>
                </rules>
            </configuration>
        </execution>
    </executions>
</plugin>
```

| Goal | Việc |
|---|---|
| `prepare-agent` | Gắn agent vào JVM chạy test, qua property `argLine` |
| `report` | Sinh báo cáo HTML ở `target/site/jacoco/index.html` |
| `check` | Build thất bại nếu độ phủ dưới ngưỡng |

Lưu ý: tự đặt `argLine` trong surefire sẽ **ghi đè** agent của JaCoCo, khiến báo cáo trống. Viết `<argLine>@{argLine} -Xmx512m</argLine>` để giữ lại.

Độ phủ cao không có nghĩa test tốt: test chạy qua code nhưng không kiểm tra kết quả vẫn được tính là phủ.

---

## 3.7 Báo cáo test

```text
target/
├── surefire-reports/
│   ├── com.backend.AppTest.txt                 tóm tắt
│   ├── TEST-com.backend.AppTest.xml            định dạng JUnit XML
│   └── com.backend.AppTest-output.txt          System.out của test, nếu cấu hình
└── failsafe-reports/
```

File XML được Jenkins, GitHub Actions, GitLab đọc để hiển thị kết quả test trên giao diện.

Báo cáo HTML dễ đọc:

```text
mvn surefire-report:report
```

---

## 3.8 Câu hỏi ôn tập

1. Unit test và test tích hợp khác nhau thế nào? Mỗi loại dùng plugin nào?
2. Surefire chạy class test có tên thế nào? Class `OrderCheck` có `@Test` có chạy không?
3. Vì sao surefire cũ chạy JUnit 5 lại báo `Tests run: 0`?
4. Lọc test theo `@Tag` bằng tham số nào?
5. Vì sao failsafe có hai goal? Vì sao phải dùng `mvn verify` chứ không `mvn integration-test`?
6. JaCoCo gồm những goal nào? Làm build thất bại khi độ phủ thấp thế nào?
7. Vì sao tự đặt `argLine` làm báo cáo JaCoCo trống?
8. Báo cáo test nằm ở đâu? CI đọc file nào?
