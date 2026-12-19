# 3. Chạy test

## Mục lục

1. [Cấu hình JUnit](#31-cấu-hình-junit)
2. [Đọc kết quả test](#32-đọc-kết-quả-test)
3. [Báo cáo](#33-báo-cáo)
4. [Chọn test để chạy](#34-chọn-test-để-chạy)
5. [Test và incremental build](#35-test-và-incremental-build)
6. [Test tích hợp với JVM Test Suite](#36-test-tích-hợp-với-jvm-test-suite)
7. [Câu hỏi ôn tập](#37-câu-hỏi-ôn-tập)

---

## 3.1 Cấu hình JUnit

```kotlin
dependencies {
    testImplementation(platform("org.junit:junit-bom:6.0.1"))
    testImplementation("org.junit.jupiter:junit-jupiter")
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
}

tasks.test {
    useJUnitPlatform()
}
```

Ba điểm hay quên:

- `useJUnitPlatform()`: thiếu dòng này, Gradle không tìm thấy test JUnit 5 trở lên.
- `junit-platform-launcher`: Gradle cần launcher lúc chạy test.
- BOM `junit-bom`: các module JUnit cùng một phiên bản.

Thiếu `useJUnitPlatform()`, kết quả thật với Gradle 9.9:

```text
> There are test sources present and no filters are applied, but the test task did not discover
  any tests to execute. This is likely due to a misconfiguration.
```

Gradle cũ hơn im lặng báo `BUILD SUCCESSFUL` mà không chạy test nào, lỗi rất khó phát hiện.

---

## 3.2 Đọc kết quả test

Mặc định Gradle **không in** test nào đã chạy, chỉ báo khi lỗi. Bật log:

```kotlin
tasks.test {
    useJUnitPlatform()
    testLogging {
        events("passed", "skipped", "failed")
    }
}
```

Một test sai, một test `@Disabled`, kết quả thật:

```text
CalcTest > addWrong() FAILED
    org.opentest4j.AssertionFailedError at CalcTest.java:6
CalcTest > add() PASSED
CalcTest > slow() PASSED
CalcTest > later() SKIPPED
4 tests completed, 1 failed, 1 skipped
> Task :test FAILED
> There were failing tests. See the report at: file:///.../build/reports/tests/test/index.html
```

Dòng lỗi mặc định chỉ có tên exception và vị trí. Muốn thấy cả thông báo:

```kotlin
testLogging {
    events("passed", "skipped", "failed")
    exceptionFormat = org.gradle.api.tasks.testing.logging.TestExceptionFormat.FULL
}
```

Kết quả thật:

```text
CalcTest > addWrong() FAILED
    org.opentest4j.AssertionFailedError: expected: <4> but was: <3>
```

---

## 3.3 Báo cáo

| Đường dẫn | Định dạng | Dùng cho |
|---|---|---|
| `build/reports/tests/test/index.html` | HTML | Người đọc, mở bằng trình duyệt |
| `build/test-results/test/TEST-*.xml` | XML kiểu JUnit | CI hiển thị kết quả |

Kết quả thật:

```text
build/reports/tests/test: css  demo.CalcTest  index.html  js
build/test-results/test:  TEST-demo.CalcTest.xml  binary
```

Báo cáo HTML có từng class, từng test, thời gian chạy và stack trace đầy đủ. Mở báo cáo trước khi đọc log dài trên terminal.

---

## 3.4 Chọn test để chạy

| Lệnh | Chạy |
|---|---|
| `gradle test` | Mọi test |
| `gradle test --tests 'demo.CalcTest'` | Một class |
| `gradle test --tests 'demo.CalcTest.add'` | Một method |
| `gradle test --tests '*Service*'` | Theo mẫu tên |
| `gradle build -x test` | Build, bỏ qua test |

Kết quả thật với `--tests 'demo.CalcTest.add'`:

```text
CalcTest > add() PASSED
BUILD SUCCESSFUL in 7s
```

Mẫu không khớp test nào thì build **lỗi**, tránh tưởng nhầm là đã chạy:

```text
> No tests found for given includes: [*.CalcTest.nope](--tests filter)
```

Lọc theo tag của JUnit:

```kotlin
tasks.test {
    useJUnitPlatform {
        excludeTags("slow")
    }
}
```

Kết quả thật: test `slow()` gắn `@Tag("slow")` không chạy, còn `3 tests completed`.

---

## 3.5 Test và incremental build

`test` cũng là task có đầu vào, đầu ra:

- Không đổi code và test đã **pass**: lần sau `test` là `UP-TO-DATE`, không chạy lại. Kết quả thật: `> Task :test UP-TO-DATE`.
- Test **lỗi**: lần sau luôn chạy lại, kể cả khi không đổi gì. Kết quả thật: `> Task :test FAILED` ở mọi lần chạy.

Muốn ép chạy lại test đã pass: `gradle test --rerun`.

Hai cờ hay dùng trên CI:

- `--continue`: một project lỗi test vẫn chạy test của project khác, báo mọi lỗi một lần.
- `gradle build -x test` chỉ dùng khi cần gói nhanh, **không** dùng để vượt qua test lỗi.

---

## 3.6 Test tích hợp với JVM Test Suite

Test tích hợp chậm hơn, cần tách khỏi test đơn vị. Cách hiện đại là plugin JVM Test Suite, có sẵn trong plugin `java`:

```kotlin
testing {
    suites {
        register<JvmTestSuite>("integrationTest") {
            useJUnitJupiter("6.0.1")
            dependencies {
                implementation(project())
            }
            targets {
                all {
                    testTask.configure { shouldRunAfter(tasks.test) }
                }
            }
        }
    }
}

tasks.named("check") {
    dependsOn(testing.suites.named("integrationTest"))
}
```

| Dòng | Ý nghĩa |
|---|---|
| `register<JvmTestSuite>("integrationTest")` | Tạo source set `src/integrationTest/java` và task `integrationTest` |
| `useJUnitJupiter("6.0.1")` | Tự thêm JUnit, không cần khai báo thư viện riêng |
| `implementation(project())` | Test tích hợp dùng được code của `main` |
| `shouldRunAfter(tasks.test)` | Test đơn vị chạy trước |
| `check dependsOn` | `gradle build` chạy cả test tích hợp |

Kết quả thật, trích:

```text
> Task :test
> Task :compileIntegrationTestJava
> Task :integrationTestClasses
> Task :integrationTest
> Task :build
```

So với Maven: không cần plugin Failsafe hay quy ước tên `*IT`. Tên file test tích hợp tùy chọn, chỉ cần nằm trong `src/integrationTest/java`.

---

## 3.7 Câu hỏi ôn tập

1. Ba dòng cấu hình nào cần cho JUnit? Thiếu `useJUnitPlatform()` thì sao?
2. Bật log từng test và thông báo lỗi đầy đủ thế nào?
3. Báo cáo HTML và XML nằm ở đâu? Mỗi loại dùng cho ai?
4. Chạy một class, một method, theo mẫu tên thế nào? Mẫu không khớp test nào thì sao?
5. Loại test theo tag thế nào?
6. Vì sao test đã pass thì `UP-TO-DATE` còn test lỗi thì luôn chạy lại?
7. Tạo test tích hợp bằng JVM Test Suite thế nào? Khác Maven Failsafe ở điểm nào?
