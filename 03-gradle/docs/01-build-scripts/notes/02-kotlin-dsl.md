# 2. Kotlin DSL

## Mục lục

1. [Kotlin tối thiểu để đọc build script](#21-kotlin-tối-thiểu-để-đọc-build-script)
2. [Lambda có receiver](#22-lambda-có-receiver)
3. [Gán property](#23-gán-property)
4. [Truy cập task và extension](#24-truy-cập-task-và-extension)
5. [So sánh với Groovy DSL](#25-so-sánh-với-groovy-dsl)
6. [Lỗi biên dịch script](#26-lỗi-biên-dịch-script)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 Kotlin tối thiểu để đọc build script

Không cần học Kotlin đầy đủ. Đủ dùng với bảng sau, đặt cạnh Java:

| Kotlin | Java | Ghi chú |
|---|---|---|
| `val name = "app"` | `final var name = "app";` | Không gán lại được |
| `var count = 0` | `var count = 0;` | Gán lại được |
| `val port: Int = 8080` | `final int port = 8080;` | Kiểu đặt sau tên |
| `"v=$version"`, `"v=${project.version}"` | `"v=" + version` | Chuỗi có biến |
| `listOf("a", "b")` | `List.of("a", "b")` | Danh sách |
| `mapOf("k" to "v")` | `Map.of("k", "v")` | Map |
| `if (ci) "ci" else "local"` | `ci ? "ci" : "local"` | `if` trả về giá trị |
| `fun greet(n: String) = "Hi $n"` | `String greet(String n) { return "Hi " + n; }` | Hàm |
| Không có dấu `;` cuối dòng | Có | |
| Không có từ khóa `new` | `new File("a")` | `File("a")` |

Hai ký hiệu hay gặp:

- `x?.y`: gọi `y` nếu `x` khác `null`.
- `x ?: "mặc định"`: dùng giá trị mặc định nếu `x` là `null`.

---

## 2.2 Lambda có receiver

Mọi khối `{ }` trong build script là **lambda**. Khi hàm nhận lambda làm tham số cuối, Kotlin cho viết lambda ra ngoài ngoặc, và bỏ luôn ngoặc nếu không còn tham số nào:

```kotlin
dependencies({ implementation("...") })     viết đầy đủ
dependencies() { implementation("...") }    lambda ra ngoài ngoặc
dependencies { implementation("...") }      bỏ ngoặc trống
```

Bên trong lambda, `this` là một đối tượng khác, gọi là **receiver**:

| Khối | `this` bên trong | Vì vậy gọi được |
|---|---|---|
| `dependencies { }` | `DependencyHandlerScope` | `implementation(...)`, `testImplementation(...)` |
| `repositories { }` | `RepositoryHandler` | `mavenCentral()`, `maven(...)` |
| `java { }` | `JavaPluginExtension` | `toolchain { }`, `withSourcesJar()` |
| `tasks.register("x") { }` | Task `x` | `doLast { }`, `dependsOn(...)`, `group` |

Đây là lý do cùng một từ `implementation` chỉ dùng được trong `dependencies`, không dùng được ở chỗ khác.

Hệ quả cần nhớ: bên trong `tasks.register("info") { }`, gọi `extra["buildBy"]` là đọc extra của **task**, không phải của project. Kết quả thật:

```text
Could not create task ':info'.
> Cannot get property 'buildBy' on extra properties extension as it does not exist
```

Sửa bằng `project.extra["buildBy"]`, đọc ở giai đoạn cấu hình, bên ngoài `doLast`.

---

## 2.3 Gán property

Từ Gradle 8.2, property kiểu lazy được gán bằng dấu `=`:

```kotlin
application {
    mainClass = "com.backend.App"
}

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(17)
    }
}
```

Cách viết cũ, vẫn gặp trong tài liệu và dự án cũ:

```kotlin
application {
    mainClass.set("com.backend.App")
}
```

Hai cách tương đương. Dự án mới dùng `=` cho gọn.

`mainClass` có kiểu `Property<String>`, không phải `String`. Đây là **lazy property**: giá trị chỉ được đọc khi cần, cho phép property này phụ thuộc property khác mà chưa cần biết giá trị. Học kỹ ở phần 02.

---

## 2.4 Truy cập task và extension

Plugin sinh ra **accessor** có kiểu cho task và extension của nó:

```kotlin
// accessor có kiểu, IDE gợi ý được
tasks.test {
    useJUnitPlatform()
}

tasks.jar {
    archiveBaseName = "shop"
}

// cách tổng quát, dùng khi không có accessor
tasks.named<Test>("test") {
    useJUnitPlatform()
}

tasks.withType<JavaCompile>().configureEach {
    options.encoding = "UTF-8"
}
```

| Cú pháp | Dùng khi |
|---|---|
| `tasks.test { }` | Task do plugin trong khối `plugins` tạo ra |
| `tasks.named<Test>("test") { }` | Task tạo ở chỗ khác, hoặc plugin áp dụng bằng `apply` |
| `tasks.withType<JavaCompile>().configureEach { }` | Cấu hình **mọi** task cùng kiểu |

Accessor chỉ có với plugin khai báo trong khối `plugins { }`. Xem danh sách accessor hiện có: `gradle kotlinDslAccessorsReport`.

---

## 2.5 So sánh với Groovy DSL

| | Kotlin DSL `build.gradle.kts` | Groovy DSL `build.gradle` |
|---|---|---|
| Áp dụng plugin | `id("java")` hoặc `java` | `id 'java'` |
| Chuỗi | Nháy kép `"..."` | Nháy đơn hoặc kép |
| Gọi hàm | `implementation("g:a:v")` | `implementation 'g:a:v'` |
| Gán | `version = "1.0"` | `version = '1.0'` |
| Gán property lazy | `mainClass = "App"` | `mainClass = 'App'` |
| Kiểm tra lỗi | **Lúc biên dịch**, IDE báo đỏ | Lúc chạy |
| Tốc độ lần đầu | Chậm hơn, phải biên dịch Kotlin | Nhanh hơn |

Cùng một build bằng Groovy, đã chạy thử:

```groovy
plugins { id 'java' }
repositories { mavenCentral() }
dependencies { implementation 'com.google.guava:guava:33.7.2-jre' }
version = '2.0'
tasks.register('hi') {
    def v = project.version
    doLast { println "v=${v}" }
}
```

Kết quả: `v=2.0`. Lý do đọc `project.version` ra biến trước `doLast` được giải thích ở mục 2.6.

Tài liệu cũ trên mạng thường viết Groovy. Chuyển sang Kotlin: thêm ngoặc tròn khi gọi hàm, đổi nháy đơn thành nháy kép, `=` cho property.

---

## 2.6 Lỗi biên dịch script

Kotlin DSL biên dịch build script **trước khi chạy**. Gõ sai `implementation`, kết quả thật:

```text
e: file:///.../p1/build.gradle.kts:4:5: Unresolved reference 'implementaton'.

FAILURE: Build failed with an exception.

* What went wrong:
Script compilation error:
```

Đọc dòng bắt đầu bằng `e:`: tên file, **dòng 4, cột 5**, và lý do.

Lỗi hay gặp:

| Thông báo | Nguyên nhân |
|---|---|
| `Unresolved reference 'implementation'` | Gõ sai, hoặc chưa áp dụng plugin `java` nên chưa có configuration này |
| `Unresolved reference 'application'` | Thiếu plugin `application` |
| `Type mismatch` | Gán sai kiểu, ví dụ số cho property chuỗi |
| `Val cannot be reassigned` | Gán lại biến `val` |

Một lỗi không phải lỗi biên dịch nhưng rất hay gặp: dùng `project` **bên trong** `doLast` khi bật configuration cache. Dự án sinh bằng `gradle init` bật sẵn cache này trong `gradle.properties`. Kết quả thật:

```text
> Invocation of 'Task.project' by task ':bad' at execution time is unsupported with the configuration cache.
```

Cách đúng: đọc giá trị ra biến ở giai đoạn cấu hình, chỉ dùng biến trong `doLast`:

```kotlin
// sai
tasks.register("bad") { doLast { println("v=${project.version}") } }

// đúng
tasks.register("good") {
    val v = project.version
    doLast { println("v=$v") }
}
```

Trong IntelliJ, các lỗi này hiện đỏ ngay khi gõ, sau khi đã **Reload Gradle Project**.

---

## 2.7 Câu hỏi ôn tập

1. Viết lại bằng Kotlin: biến bất biến, chuỗi có biến, danh sách, map, toán tử ba ngôi của Java.
2. Vì sao viết được `dependencies { }` thay vì `dependencies({ })`?
3. Receiver là gì? Vì sao `implementation` chỉ dùng được trong `dependencies`?
4. Vì sao `extra["x"]` trong khối task không đọc được extra của project?
5. `mainClass = "App"` và `mainClass.set("App")` khác nhau không?
6. `tasks.test { }`, `tasks.named<Test>("test") { }`, `tasks.withType<Test>().configureEach { }` dùng khi nào?
7. Chuyển một đoạn Groovy DSL sang Kotlin DSL cần đổi những gì?
8. Đọc thông báo `Unresolved reference` thế nào để tìm dòng lỗi?
9. Vì sao không nên gọi `project` bên trong `doLast`?
