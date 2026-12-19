# 2. Gradle test task

## Mục lục

1. [Cấu hình](#21-cấu-hình)
2. [Gradle chạy mọi lớp có test](#22-gradle-chạy-mọi-lớp-có-test)
3. [Chọn test với --tests](#23-chọn-test-với---tests)
4. [Lọc theo tag](#24-lọc-theo-tag)
5. [Log và báo cáo](#25-log-và-báo-cáo)
6. [So sánh với Maven](#26-so-sánh-với-maven)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 Cấu hình

```kotlin
plugins { java }
repositories { mavenCentral() }
dependencies {
    testImplementation(platform("org.junit:junit-bom:6.1.3"))
    testImplementation("org.junit.jupiter:junit-jupiter")
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
}
tasks.test {
    useJUnitPlatform()
}
```

| Dòng | Lý do |
|---|---|
| `platform("org.junit:junit-bom:6.1.3")` | BOM quản lý phiên bản các artifact JUnit |
| `junit-platform-launcher` | Gradle cần launcher khi chạy test |
| `useJUnitPlatform()` | Bắt buộc, task `test` của Gradle không tự dùng JUnit Platform |

Chạy: `gradle test`, hoặc `./gradlew test` với wrapper.

---

## 2.2 Gradle chạy mọi lớp có test

Khác Surefire, Gradle **quét bytecode** để tìm lớp có test, không dựa vào tên lớp. Lớp `PriceCheck` có `@Test` bị Surefire bỏ qua, nhưng Gradle vẫn chạy.

Hệ quả: cùng một dự án, chuyển từ Maven sang Gradle có thể chạy **nhiều test hơn**. Đặt tên theo quy tắc `...Test` thì hai công cụ cho kết quả giống nhau.

---

## 2.3 Chọn test với --tests

| Lệnh | Chạy |
|---|---|
| `gradle test --tests 'shop.TaggedTest'` | Một lớp |
| `gradle test --tests 'shop.TaggedTest.fast*'` | Phương thức khớp mẫu |
| `gradle test --tests '*Price*'` | Các lớp khớp mẫu |

Gradle dùng dấu chấm trước tên phương thức, Maven dùng dấu `#`.

Kết quả thật của `--tests 'shop.TaggedTest'`:

```text
TaggedTest > slowOne() PASSED
TaggedTest > fastOne() PASSED
TaggedTest > slowDb() PASSED
```

---

## 2.4 Lọc theo tag

```kotlin
tasks.test {
    useJUnitPlatform {
        val tags = providers.gradleProperty("tags").orNull
        if (tags != null) includeTags(tags)
    }
}
```

Kết quả thật của `gradle test -Ptags=fast --rerun`:

```text
TaggedTest > fastOne() PASSED
```

- `includeTags`, `excludeTags` nhận tên tag hoặc biểu thức tag.
- Gradle không có sẵn cờ như `-Dgroups` của Maven, nên đọc từ property `-P`.
- Gradle coi bộ lọc tag là input của task: đổi `-Ptags=fast` sang `-Ptags=slow` thì task chạy lại.
- Chạy lại **đúng** lệnh cũ mà không đổi gì, kết quả thật: `> Task :test UP-TO-DATE`, không test nào chạy. `--rerun` buộc task chạy lại.

---

## 2.5 Log và báo cáo

Mặc định Gradle chỉ in test hỏng. Muốn thấy nhiều hơn:

```kotlin
tasks.test {
    useJUnitPlatform()
    testLogging {
        events("passed", "skipped", "failed")
        showStandardStreams = true
    }
}
```

`showStandardStreams` in cả `System.out` của test, kết quả thật:

```text
SlowTest > a() STANDARD_OUT
    a on ForkJoinPool-1-worker-4
```

| Báo cáo | Vị trí |
|---|---|
| HTML | `build/reports/tests/test/index.html` |
| XML cho CI | `build/test-results/test/TEST-shop.TaggedTest.xml` |

---

## 2.6 So sánh với Maven

| | Maven Surefire | Gradle |
|---|---|---|
| Tìm lớp test | Theo mẫu tên | Quét bytecode |
| Bật JUnit Platform | Tự động | `useJUnitPlatform()` |
| Chọn phương thức | `-Dtest='Lop#ten'` | `--tests 'goi.Lop.ten'` |
| Lọc tag | `-Dgroups`, `-DexcludedGroups` | `includeTags`, `excludeTags` |
| Bỏ qua test | `-DskipTests` | `-x test` |
| Báo cáo XML | `target/surefire-reports` | `build/test-results/test` |

---

## 2.7 Câu hỏi ôn tập

1. Ba dòng cấu hình nào cần cho JUnit trong Gradle? Vì sao cần `useJUnitPlatform()`?
2. Gradle tìm lớp test thế nào, khác Surefire ra sao?
3. Viết lệnh Gradle chạy các phương thức bắt đầu bằng `fast` trong `TaggedTest`.
4. Khi nào Gradle báo `:test UP-TO-DATE`? Khi nào cần `--rerun`?
5. Lọc tag trong Gradle thế nào?
6. Muốn thấy `System.out` của test thì cấu hình gì?
7. Báo cáo HTML và XML của Gradle nằm ở đâu?
