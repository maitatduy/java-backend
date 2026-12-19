# 3. Giải quyết xung đột

## Mục lục

1. [Xung đột phiên bản](#31-xung-đột-phiên-bản)
2. [Bản cao nhất thắng](#32-bản-cao-nhất-thắng)
3. [Đọc cây phụ thuộc](#33-đọc-cây-phụ-thuộc)
4. [dependencyInsight](#34-dependencyinsight)
5. [Ép phiên bản với strictly](#35-ép-phiên-bản-với-strictly)
6. [Constraint](#36-constraint)
7. [Loại phụ thuộc bắc cầu](#37-loại-phụ-thuộc-bắc-cầu)
8. [Báo lỗi khi có xung đột](#38-báo-lỗi-khi-có-xung-đột)
9. [Câu hỏi ôn tập](#39-câu-hỏi-ôn-tập)

---

## 3.1 Xung đột phiên bản

Thử nghiệm với các thư viện trong `~/.m2`:

```text
demo.lib:a:1.0  ->  demo.lib:log:1.0
demo.lib:c:1.0  ->  demo.lib:b:1.0  ->  demo.lib:log:2.0
```

Dự án phụ thuộc cả `a` và `c`. Classpath chỉ có thể chứa **một** phiên bản của `log`. Chọn bản nào?

---

## 3.2 Bản cao nhất thắng

```kotlin
dependencies {
    implementation("demo.lib:a:1.0")
    implementation("demo.lib:c:1.0")
}
```

Kết quả thật:

```text
+--- demo.lib:a:1.0
|    \--- demo.lib:log:1.0 -> 2.0
\--- demo.lib:c:1.0
     \--- demo.lib:b:1.0
          \--- demo.lib:log:2.0
```

Gradle chọn **bản cao nhất**: `2.0`. Ký hiệu `1.0 -> 2.0` nghĩa là "yêu cầu 1.0, thực tế dùng 2.0".

| | Maven | Gradle |
|---|---|---|
| Quy tắc | Gần gốc nhất thắng, cùng độ sâu thì khai báo trước thắng | Bản cao nhất thắng |
| Với ví dụ trên | `log:1.0`, vì ở độ sâu 2 | `log:2.0` |
| Ưu điểm | Dễ ép bằng cách khai báo trực tiếp | Thường an toàn vì bản mới tương thích ngược |
| Rủi ro | Có thể chọn bản cũ thiếu method mà thư viện khác cần | Có thể chọn bản mới đã bỏ method cũ |

Hệ quả khi chuyển từ Maven sang Gradle: cùng danh sách phụ thuộc có thể ra classpath **khác**. Luôn so sánh cây phụ thuộc sau khi chuyển.

---

## 3.3 Đọc cây phụ thuộc

```text
gradle dependencies --configuration compileClasspath
gradle :app:dependencies --configuration runtimeClasspath
```

| Ký hiệu | Nghĩa |
|---|---|
| `+---`, `\---` | Một nhánh của cây |
| `1.0 -> 2.0` | Yêu cầu 1.0, Gradle chọn 2.0 |
| `(*)` | Cây con đã in ở chỗ khác, không in lại |
| `(c)` | Constraint, không phải phụ thuộc thật |
| `FAILED` | Không tải được hoặc không giải quyết được |
| `{strictly 1.0}` | Phiên bản bị ép |
| `project ':lib'` | Phụ thuộc vào project khác trong build |

Thêm `--scan` để có báo cáo web tìm kiếm được, nhưng sẽ đẩy thông tin build lên máy chủ của Gradle. Chỉ dùng khi dự án cho phép.

---

## 3.4 dependencyInsight

Khi cây quá dài, hỏi riêng một thư viện:

```text
gradle dependencyInsight --dependency log --configuration compileClasspath
```

Kết quả thật, trích:

```text
demo.lib:log:2.0
   Selection reasons:
      - By conflict resolution: between versions 2.0 and 1.0

demo.lib:log:2.0
\--- demo.lib:b:1.0
     \--- demo.lib:c:1.0
          \--- compileClasspath

demo.lib:log:1.0 -> 2.0
+--- demo.lib:a:1.0
|    \--- compileClasspath
```

Đọc: bản được chọn, **lý do chọn**, và mọi đường dẫn từ gốc đến thư viện. Đây là công cụ đầu tiên cần dùng khi gặp `NoSuchMethodError` hoặc `ClassNotFoundException` lúc chạy.

---

## 3.5 Ép phiên bản với strictly

Muốn dùng `log:1.0` dù có thư viện cần 2.0:

```kotlin
dependencies {
    implementation("demo.lib:a:1.0")
    implementation("demo.lib:c:1.0")
    implementation("demo.lib:log") {
        version { strictly("1.0") }
    }
}
```

Kết quả thật:

```text
+--- demo.lib:a:1.0
|    \--- demo.lib:log:1.0
+--- demo.lib:c:1.0
|    \--- demo.lib:b:1.0
|         \--- demo.lib:log:2.0 -> 1.0
\--- demo.lib:log:{strictly 1.0} -> 1.0
```

Khác Maven: khai báo trực tiếp `implementation("demo.lib:log:1.0")` **không** đủ để hạ phiên bản. Kết quả thật:

```text
+--- demo.lib:c:1.0
|    --- demo.lib:b:1.0
|         --- demo.lib:log:2.0
--- demo.lib:log:1.0 -> 2.0
```

Gradle vẫn chọn bản cao nhất là 2.0. Phải dùng `strictly`.

Chỉ hạ phiên bản khi đã kiểm tra `b` chạy được với `log:1.0`. Nếu không, lỗi sẽ xuất hiện lúc chạy chứ không phải lúc build.

---

## 3.6 Constraint

**Constraint** đặt yêu cầu phiên bản cho một thư viện **nếu** nó xuất hiện, nhưng không tự thêm thư viện đó vào:

```kotlin
dependencies {
    implementation("demo.lib:a:1.0")
    constraints {
        implementation("demo.lib:log:2.0") {
            because("bug in 1.0")
        }
    }
}
```

Kết quả thật:

```text
+--- demo.lib:a:1.0
|    \--- demo.lib:log:1.0 -> 2.0
\--- demo.lib:log:2.0 (c)
```

`dependencyInsight` in cả lý do:

```text
   Selection reasons:
      - By constraint: bug in 1.0
      - By conflict resolution: between versions 2.0 and 1.0
```

Dùng constraint để **nâng** thư viện bắc cầu có lỗ hổng bảo mật, mà không phải khai báo nó như phụ thuộc trực tiếp. Tương đương đặt phiên bản trong `dependencyManagement` của Maven.

---

## 3.7 Loại phụ thuộc bắc cầu

```kotlin
dependencies {
    implementation("demo.lib:c:1.0") {
        exclude(group = "demo.lib", module = "log")
    }
}
```

Kết quả thật: `log` biến mất khỏi cây.

```text
\--- demo.lib:c:1.0
     \--- demo.lib:b:1.0
```

Loại cho cả project, ví dụ bỏ logging mặc định của Spring Boot để dùng Log4j2:

```kotlin
configurations.all {
    exclude(group = "org.springframework.boot", module = "spring-boot-starter-logging")
}
```

Cẩn thận: thư viện bị loại mà vẫn được gọi tới thì sẽ lỗi `ClassNotFoundException` lúc chạy.

---

## 3.8 Báo lỗi khi có xung đột

Mặc định Gradle tự giải quyết xung đột một cách im lặng. Muốn biết mọi xung đột để quyết định thủ công:

```kotlin
configurations.all {
    resolutionStrategy {
        failOnVersionConflict()
    }
}
```

Kết quả thật khi biên dịch:

```text
> Could not resolve all files for configuration ':compileClasspath'.
   > Could not resolve demo.lib:log:1.0.
     Required by:
         root project 'd1' > demo.lib:a:1.0
      > Conflict found for module 'demo.lib:log': between versions 2.0 and 1.0
```

Tương đương quy tắc `dependencyConvergence` của Maven Enforcer. Với dự án lớn có thể rất nhiều xung đột, nên thường chỉ bật tạm để kiểm tra.

---

## 3.9 Câu hỏi ôn tập

1. Gradle chọn phiên bản nào khi có xung đột? Khác Maven thế nào?
2. Ký hiệu `1.0 -> 2.0`, `(*)`, `(c)`, `FAILED` trong cây phụ thuộc nghĩa là gì?
3. `dependencyInsight` cho biết những gì? Dùng khi gặp lỗi gì?
4. Vì sao khai báo trực tiếp bản thấp hơn không hạ được phiên bản trong Gradle? Phải làm gì?
5. Constraint khác phụ thuộc thường thế nào? Dùng khi nào?
6. Loại phụ thuộc bắc cầu cho một thư viện và cho cả project thế nào?
7. `failOnVersionConflict` dùng để làm gì?
