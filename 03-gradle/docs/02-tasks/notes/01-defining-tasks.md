# 1. Định nghĩa task

## Mục lục

1. [Task là gì](#11-task-là-gì)
2. [Đăng ký task](#12-đăng-ký-task)
3. [Action: doFirst và doLast](#13-action-dofirst-và-dolast)
4. [Nhóm và mô tả](#14-nhóm-và-mô-tả)
5. [register và create](#15-register-và-create)
6. [Gọi task từ dòng lệnh](#16-gọi-task-từ-dòng-lệnh)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Task là gì

**Task** là đơn vị công việc nhỏ nhất mà Gradle chạy. Mỗi task có:

| Thành phần | Ví dụ |
|---|---|
| Tên và đường dẫn | `compileJava`, `:app:compileJava` |
| Kiểu | `DefaultTask`, `Copy`, `Zip`, `JavaCompile`, `Test` |
| Danh sách action | Code chạy khi task thực thi |
| Đầu vào, đầu ra | File, thư mục, giá trị, ghi chú 3 |
| Quan hệ với task khác | `dependsOn`, `finalizedBy`, ghi chú 2 |

Plugin `java` đã tạo sẵn hàng chục task. Phần này học cách **tự viết** task, để hiểu cách task của plugin hoạt động và để thêm việc riêng vào build: sinh file, gọi lệnh ngoài, đóng gói.

---

## 1.2 Đăng ký task

```kotlin
tasks.register("compile") {
    doLast {
        println("compile")
    }
}
```

Chạy:

```text
gradle compile --console=plain

> Task :compile
compile
```

Khối `{ }` sau `register` là phần **cấu hình** task, chạy ở giai đoạn configuration. Chỉ code trong `doLast`, `doFirst` mới chạy ở giai đoạn execution.

Đăng ký task với một kiểu có sẵn, ghi chú 4:

```kotlin
tasks.register<Copy>("copyRes") {
    from("src")
    into(layout.buildDirectory.dir("out"))
}
```

`layout.buildDirectory` là thư mục `build` của project. Không viết cứng `"build/out"`, vì thư mục build có thể bị đổi.

---

## 1.3 Action: doFirst và doLast

Một task giữ một **danh sách action**. `doFirst` thêm vào đầu danh sách, `doLast` thêm vào cuối:

```kotlin
tasks.register("pack") {
    doFirst { println("pack first") }
    doLast { println("pack last 1") }
    doLast { println("pack last 2") }
}
```

Kết quả thật:

```text
> Task :pack
pack first
pack last 1
pack last 2
```

Dùng `doFirst`, `doLast` để **thêm** việc vào task có sẵn mà không phải viết lại:

```kotlin
tasks.named("jar") {
    doLast { println("jar xong") }
}
```

Nhắc lại từ phần 01: không dùng `project` bên trong `doLast` khi bật configuration cache. Đọc giá trị ra biến ở phần cấu hình trước.

Một bẫy tương tự: lambda trong task dùng biến khai báo ở **cấp script** cũng bị configuration cache từ chối. Kết quả thật khi `onlyIf { !skipIt }` dùng biến `skipIt` của script:

```text
Task `:maybe` of type `org.gradle.api.DefaultTask`: cannot serialize Gradle script object references
as these are not supported with the configuration cache.
```

Sửa bằng cách gán sang biến cục bộ trong khối cấu hình: `val skip = skipIt`, rồi dùng `skip` trong lambda.

---

## 1.4 Nhóm và mô tả

```kotlin
tasks.register("compile") {
    group = "demo"
    description = "fake compile"
    doLast { println("compile") }
}
```

`gradle tasks` chỉ liệt kê task **có nhóm**, chia theo nhóm. Kết quả thật:

```text
Demo tasks
----------
compile - fake compile
```

Task không có nhóm chỉ hiện với `gradle tasks --all`, trong mục `Other tasks`.

Xem chi tiết một task:

```text
gradle help --task compile

Path
     :compile (registered in build file 'build.gradle.kts')

Description
     fake compile

Group
     demo
```

Nhóm có sẵn hay dùng: `build`, `verification`, `documentation`, `distribution`, `application`, `help`.

---

## 1.5 register và create

| | `tasks.register` | `tasks.create` |
|---|---|---|
| Khi nào cấu hình | **Chỉ khi** task cần chạy hoặc được hỏi tới | Ngay lúc đọc script |
| Trả về | `TaskProvider`, tham chiếu lười | Task thật |
| Trạng thái ở Gradle 9.9 | Khuyên dùng | **Deprecated** |

Thử nghiệm: hai task cùng `println` ở phần cấu hình, chạy `gradle help`. Kết quả thật:

```text
w: .../build.gradle.kts:38:7: 'fun create(name: String, configuration: Action<in Task>): Task' is deprecated.
CONFIG eager2
```

Task đăng ký bằng `register` không in gì, vì `help` không cần đến nó. Task tạo bằng `create` bị cấu hình dù không dùng. Build lớn có hàng nghìn task, cấu hình lười giúp tiết kiệm đáng kể.

Tương tự, để cấu hình task có sẵn:

| Lười, nên dùng | Háo hức, tránh |
|---|---|
| `tasks.named("jar") { }` | `tasks.getByName("jar") { }` |
| `tasks.withType<Test>().configureEach { }` | `tasks.withType<Test> { }` trong Groovy cũ |

---

## 1.6 Gọi task từ dòng lệnh

```text
gradle compile pack              chạy nhiều task
gradle :app:test                 task của project app
gradle cJ                        viết tắt compileJava
gradle tasks --all               liệt kê mọi task
```

Viết tắt theo **camelCase**: mỗi chữ hoa là đầu một từ. `cJ` khớp `compileJava`, `cTJ` khớp `compileTestJava`.

Bẫy thật khi build **không có** plugin nào tạo task `clean`: gõ `gradle clean`, Gradle coi `clean` là tên viết tắt và chạy task `cleanupTmp` tự viết:

```text
gradle clean
> Task :cleanupTmp
```

Đặt tên task rõ ràng, không bắt đầu bằng tên của task phổ biến như `clean`, `build`, `test`.

---

## 1.7 Câu hỏi ôn tập

1. Một task gồm những thành phần nào?
2. Code trong khối `register { }` và trong `doLast { }` chạy ở giai đoạn nào?
3. `doFirst` và `doLast` thêm action vào vị trí nào? Thêm việc vào task `jar` có sẵn thế nào?
4. Vì sao lambda dùng biến cấp script bị configuration cache từ chối? Sửa thế nào?
5. Task không có `group` có hiện trong `gradle tasks` không?
6. `register` và `create` khác nhau thế nào? Chứng minh bằng thử nghiệm nào?
7. Vì sao `gradle clean` có thể chạy một task tên khác?
