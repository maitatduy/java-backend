# 2. Phụ thuộc và thứ tự

## Mục lục

1. [dependsOn](#21-dependson)
2. [finalizedBy](#22-finalizedby)
3. [mustRunAfter và shouldRunAfter](#23-mustrunafter-và-shouldrunafter)
4. [Bỏ qua task: onlyIf và enabled](#24-bỏ-qua-task-onlyif-và-enabled)
5. [Task vòng đời của plugin java](#25-task-vòng-đời-của-plugin-java)
6. [Xem đồ thị trước khi chạy](#26-xem-đồ-thị-trước-khi-chạy)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 dependsOn

```kotlin
tasks.register("compile") { doLast { println("compile") } }

tasks.register("pack") {
    dependsOn("compile")
    doLast { println("pack") }
}
```

Gọi `gradle pack`, kết quả thật:

```text
> Task :compile
compile
> Task :pack
pack
```

`dependsOn` nghĩa là: muốn chạy `pack` thì **phải** chạy `compile` trước. Gọi `pack` sẽ kéo theo `compile` vào đồ thị, dù không gọi trực tiếp.

Có thể truyền tên, `TaskProvider` hoặc nhiều task:

```kotlin
val compile = tasks.register("compile") { }
tasks.register("pack") {
    dependsOn(compile, "generate")
}
```

Mỗi task chỉ chạy **tối đa một lần** trong một lần build, dù nhiều task cùng phụ thuộc vào nó.

---

## 2.2 finalizedBy

`finalizedBy` khai báo task **dọn dẹp** chạy sau, kể cả khi task chính thất bại:

```kotlin
tasks.register("cleanupTmp") { doLast { println("cleanupTmp") } }

tasks.register("integ") {
    finalizedBy("cleanupTmp")
    doLast {
        println("integ")
        throw GradleException("integ failed")
    }
}
```

Kết quả thật:

```text
> Task :integ FAILED
integ
> Task :cleanupTmp
cleanupTmp
Execution failed for task ':integ'
> integ failed
```

Dùng cho: tắt server sau test tích hợp, dừng container Docker, xóa file tạm, sinh báo cáo. Plugin `jacoco` dùng cách này để sinh báo cáo độ phủ sau `test`.

---

## 2.3 mustRunAfter và shouldRunAfter

Hai cách này **chỉ sắp thứ tự**, không kéo task vào đồ thị:

```kotlin
tasks.register("a") { doLast { println("a") } }
tasks.register("b") {
    mustRunAfter("a")
    doLast { println("b") }
}
```

Kết quả thật:

```text
gradle b a              gradle b
> Task :a               > Task :b
> Task :b
```

- Gọi cả hai, dù gõ `b` trước, `a` vẫn chạy trước.
- Gọi riêng `b`, task `a` **không** chạy.

| Quan hệ | Kéo task vào đồ thị | Thứ tự |
|---|---|---|
| `dependsOn` | Có | Bắt buộc |
| `finalizedBy` | Có, chạy sau | Sau, kể cả khi lỗi |
| `mustRunAfter` | Không | Bắt buộc, nếu cả hai cùng chạy |
| `shouldRunAfter` | Không | Ưu tiên, Gradle được bỏ qua nếu tạo vòng hoặc chạy song song |

Ví dụ thực tế: `integrationTest` nên `mustRunAfter("test")`, để test nhanh báo lỗi trước khi chạy test chậm.

---

## 2.4 Bỏ qua task: onlyIf và enabled

```kotlin
val skipIt = providers.gradleProperty("skipIt").isPresent

tasks.register("maybe") {
    val skip = skipIt
    onlyIf("skipIt not set") { !skip }
    doLast { println("maybe ran") }
}

tasks.register("off") {
    enabled = false
    doLast { println("off") }
}
```

Kết quả thật với `--info`:

```text
gradle maybe -PskipIt --info
> Task :maybe SKIPPED
Skipping task ':maybe' as task onlyIf 'skipIt not set' is false.

gradle off --info
> Task :off SKIPPED
Skipping task ':off' as task onlyIf 'Task is enabled' is false.
```

| Cách | Khi nào quyết định | Dùng khi |
|---|---|---|
| `onlyIf { }` | Ngay trước khi chạy task | Điều kiện phụ thuộc giá trị lúc chạy |
| `enabled = false` | Lúc cấu hình | Tắt hẳn một task |
| `-x task` | Dòng lệnh | Tạm loại task khỏi đồ thị, không hiện dòng nào |

Task bị bỏ qua vẫn **có mặt** trong đồ thị nên các task phụ thuộc vào nó vẫn chạy.

---

## 2.5 Task vòng đời của plugin java

Plugin `java` có các **task vòng đời**: không làm gì, chỉ gom task khác qua `dependsOn`:

| Task vòng đời | Gom |
|---|---|
| `assemble` | `jar` và các gói khác |
| `check` | `test` và các task kiểm tra |
| `build` | `assemble` và `check` |
| `clean` | Không phải vòng đời, xóa thư mục `build` |

Gắn task tự viết vào vòng đời thay vì bắt người dùng nhớ gọi riêng:

```kotlin
val integrationTest = tasks.register("integrationTest") { ... }

tasks.named("check") {
    dependsOn(integrationTest)
}
```

Sau đó `gradle build` tự chạy `integrationTest`. Đây là cách Gradle thay cho việc gắn plugin vào phase của Maven.

---

## 2.6 Xem đồ thị trước khi chạy

```text
gradle pack --dry-run

:compile SKIPPED
:pack SKIPPED
```

`--dry-run` in các task sẽ chạy theo thứ tự, tất cả đánh dấu `SKIPPED`, không task nào chạy thật.

Loại `compile` khỏi đồ thị:

```text
gradle pack -x compile -q
pack first
pack last 1
pack last 2
```

`--continue`: khi một task lỗi, Gradle vẫn chạy các task **không phụ thuộc** task lỗi, rồi báo mọi lỗi cùng lúc. Hữu ích trên CI để thấy hết lỗi test của mọi project trong một lần.

---

## 2.7 Câu hỏi ôn tập

1. `dependsOn` làm gì? Một task được nhiều task phụ thuộc thì chạy mấy lần?
2. `finalizedBy` khác `dependsOn` thế nào? Task dọn dẹp có chạy khi task chính lỗi không?
3. `mustRunAfter` có kéo task vào đồ thị không? Chứng minh bằng thử nghiệm.
4. `mustRunAfter` và `shouldRunAfter` khác nhau thế nào?
5. `onlyIf`, `enabled = false`, `-x` khác nhau thế nào? Cái nào hiện `SKIPPED`?
6. Task vòng đời là gì? Gắn `integrationTest` vào `gradle build` thế nào?
7. `--dry-run` và `--continue` dùng khi nào?
