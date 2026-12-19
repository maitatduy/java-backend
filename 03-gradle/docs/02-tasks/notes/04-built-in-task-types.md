# 4. Các kiểu task có sẵn

## Mục lục

1. [Vì sao dùng kiểu có sẵn](#41-vì-sao-dùng-kiểu-có-sẵn)
2. [Copy](#42-copy)
3. [Sync](#43-sync)
4. [Zip và Tar](#44-zip-và-tar)
5. [Delete](#45-delete)
6. [Exec](#46-exec)
7. [Cấu hình mọi task cùng kiểu](#47-cấu-hình-mọi-task-cùng-kiểu)
8. [Câu hỏi ôn tập](#48-câu-hỏi-ôn-tập)

---

## 4.1 Vì sao dùng kiểu có sẵn

Có thể tự viết `doLast` copy file bằng Java, nhưng kiểu có sẵn đã:

- Khai báo đầu vào, đầu ra, nên có `UP-TO-DATE` miễn phí.
- Xử lý đường dẫn trên mọi hệ điều hành.
- Có sẵn lọc, đổi tên, thay biến.

| Kiểu | Việc |
|---|---|
| `Copy` | Sao chép file |
| `Sync` | Sao chép và xóa file thừa ở đích |
| `Zip`, `Tar`, `Jar` | Đóng gói |
| `Delete` | Xóa |
| `Exec` | Chạy lệnh ngoài |
| `JavaExec` | Chạy một class Java có `main` |

---

## 4.2 Copy

```kotlin
tasks.register<Copy>("copyRes") {
    from("src")
    into(layout.buildDirectory.dir("out"))
    include("*.txt")
}
```

Kết quả thật: lần đầu chạy, `build/out` có `a.txt`, `b.txt`. Lần hai `UP-TO-DATE`. Sửa `src/b.txt` thì chạy lại.

Thay biến và đổi tên:

```kotlin
tasks.register<Copy>("processProps") {
    from("src") { include("*.properties") }
    into(layout.buildDirectory.dir("props"))
    val props = mapOf("name" to "shop", "version" to "1.0.0")
    inputs.properties(props)
    expand(props)
    rename("app.properties", "application.properties")
}
```

File nguồn `src/app.properties`:

```properties
app.name=${name}
app.version=${version}
```

Kết quả thật, `build/props/application.properties`:

```properties
app.name=shop
app.version=1.0.0
```

`expand` tương đương resource filtering của Maven. Nhớ `inputs.properties(props)` để đổi giá trị thì task chạy lại.

Các hàm hay dùng: `include`, `exclude`, `rename`, `expand`, `filter`, `duplicatesStrategy`.

---

## 4.3 Sync

```kotlin
tasks.register<Sync>("syncRes") {
    from("src")
    into(layout.buildDirectory.dir("sync"))
}
```

Giống `Copy` nhưng **xóa** file ở đích không có trong nguồn. Thử nghiệm: tạo sẵn `build/sync/stale.txt` rồi chạy, kết quả thật chỉ còn `a.txt`, `app.properties`, `b.txt`.

Dùng khi thư mục đích phải **khớp đúng** nguồn, ví dụ thư mục triển khai.

---

## 4.4 Zip và Tar

```kotlin
tasks.register<Zip>("zipRes") {
    from("src")
    archiveFileName = "res.zip"
    destinationDirectory = layout.buildDirectory.dir("dist")
}
```

Kết quả thật: `build/dist/res.zip`.

Mặc định tên file ghép từ `archiveBaseName`, `archiveVersion`, `archiveClassifier`, `archiveExtension`. Task `jar` của plugin `java` cũng là một kiểu con của `Zip`:

```kotlin
tasks.jar {
    archiveBaseName = "shop"
    manifest {
        attributes("Main-Class" to "com.backend.App")
    }
}
```

---

## 4.5 Delete

```kotlin
tasks.register<Delete>("wipe") {
    delete(layout.buildDirectory)
}
```

Plugin `java`, qua plugin `base`, tạo sẵn task `clean` kiểu `Delete` xóa thư mục `build`. Build không có plugin nào thì không có `clean`, nhớ bẫy viết tắt ở ghi chú 1.

---

## 4.6 Exec

```kotlin
tasks.register<Exec>("javaVer") {
    commandLine("java", "-version")
}
```

Kết quả thật:

```text
> Task :javaVer
openjdk version "17.0.20.1" 2026-08-18
```

Lệnh trả về mã lỗi khác 0 thì task thất bại. Kết quả thật với `java -badflag`:

```text
> Process 'command 'java'' finished with non-zero exit value 1
```

Bỏ qua mã lỗi khi cần: `isIgnoreExitValue = true`. Kết quả thật: `BUILD SUCCESSFUL`.

| Thuộc tính | Tác dụng |
|---|---|
| `commandLine(...)` | Lệnh và tham số |
| `workingDir` | Thư mục chạy |
| `environment("K", "V")` | Biến môi trường |
| `isIgnoreExitValue` | Không lỗi khi mã khác 0 |
| `standardOutput` | Nơi nhận output |

Lưu ý đa nền tảng: trên Windows, lệnh như `npm` là file `npm.cmd`. Dùng `commandLine("cmd", "/c", "npm", "install")` hoặc kiểm tra hệ điều hành.

`Exec` không khai báo đầu ra nên luôn chạy. Muốn `UP-TO-DATE`, tự thêm `inputs`, `outputs`.

---

## 4.7 Cấu hình mọi task cùng kiểu

```kotlin
tasks.withType<JavaCompile>().configureEach {
    options.encoding = "UTF-8"
    options.compilerArgs.add("-parameters")
}

tasks.withType<Test>().configureEach {
    useJUnitPlatform()
    maxParallelForks = 2
}
```

`withType` áp dụng cho task đã có **và** task tạo sau. `configureEach` giữ cấu hình lười: chỉ chạy khi task được dùng.

---

## 4.8 Câu hỏi ôn tập

1. Dùng kiểu task có sẵn được lợi gì so với tự viết `doLast`?
2. Viết task `Copy` có `include`, `rename`, `expand`. Vì sao cần `inputs.properties`?
3. `Copy` và `Sync` khác nhau thế nào?
4. Tên file của task `Zip` ghép từ những thuộc tính nào? `jar` có liên quan gì đến `Zip`?
5. Task `clean` đến từ đâu?
6. `Exec` thất bại khi nào? Bỏ qua mã lỗi thế nào? Lưu ý gì trên Windows?
7. `withType<JavaCompile>().configureEach` dùng để làm gì?
