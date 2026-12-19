# 3. Incremental build

## Mục lục

1. [Ý tưởng](#31-ý-tưởng)
2. [Khai báo inputs và outputs](#32-khai-báo-inputs-và-outputs)
3. [Khi nào task chạy lại](#33-khi-nào-task-chạy-lại)
4. [Đọc lý do chạy lại](#34-đọc-lý-do-chạy-lại)
5. [Task không khai báo đầu ra](#35-task-không-khai-báo-đầu-ra)
6. [Task class tự viết](#36-task-class-tự-viết)
7. [Câu hỏi ôn tập](#37-câu-hỏi-ôn-tập)

---

## 3.1 Ý tưởng

Trước khi chạy một task, Gradle so **dấu vân tay** của đầu vào và đầu ra với lần chạy trước:

```text
đầu vào giống lần trước  và  đầu ra còn nguyên  ->  UP-TO-DATE, bỏ qua
khác bất kỳ điều gì                              ->  chạy lại
```

Đây là lý do `gradle build` lần hai chỉ mất vài giây. Maven không có cơ chế này cho mọi plugin, nên `mvn package` lần hai vẫn chạy lại nhiều bước.

Điều kiện: task phải **khai báo** đầu vào và đầu ra. Task của plugin `java` đã khai báo sẵn. Task tự viết phải tự khai báo.

---

## 3.2 Khai báo inputs và outputs

```kotlin
tasks.register("upper") {
    val inF = file("src/a.txt")
    val outF = layout.buildDirectory.file("upper.txt")
    inputs.file(inF)
    outputs.file(outF)
    doLast {
        outF.get().asFile.writeText(inF.readText().uppercase())
        println("upper ran")
    }
}
```

| Hàm | Khai báo |
|---|---|
| `inputs.file(...)`, `inputs.files(...)` | File đầu vào |
| `inputs.dir(...)` | Cả thư mục đầu vào |
| `inputs.property("name", value)` | Giá trị đầu vào: phiên bản, cờ |
| `inputs.properties(map)` | Nhiều giá trị |
| `outputs.file(...)`, `outputs.dir(...)` | File, thư mục đầu ra |

Đầu vào là giá trị cũng quan trọng như file:

```kotlin
tasks.register("stamp") {
    val ver = providers.gradleProperty("ver").orElse("1")
    val outF = layout.buildDirectory.file("stamp.txt")
    inputs.property("ver", ver)
    outputs.file(outF)
    doLast { outF.get().asFile.writeText(ver.get()) }
}
```

---

## 3.3 Khi nào task chạy lại

Thử nghiệm với task `upper`, kết quả thật:

| Lần | Thay đổi | Kết quả |
|---|---|---|
| 1 | Chạy lần đầu | `> Task :upper`, `upper ran` |
| 2 | Không đổi gì | `> Task :upper UP-TO-DATE` |
| 3 | Sửa nội dung `src/a.txt` | Chạy lại |
| 4 | Xóa `build/upper.txt` | Chạy lại |
| 5 | Thêm `--rerun` | Chạy lại dù không đổi |

Với task `stamp`:

| Lệnh | Kết quả |
|---|---|
| `gradle stamp` | Chạy, `stamp ran 1` |
| `gradle stamp` | `UP-TO-DATE` |
| `gradle stamp -Pver=2` | Chạy lại, `stamp ran 2` |

Gradle so **nội dung** file, không so thời gian sửa. Thử nghiệm: `touch src/a.txt` chỉ đổi thời gian sửa, kết quả thật vẫn `UP-TO-DATE`.

| Cờ | Tác dụng |
|---|---|
| `--rerun` | Chạy lại **các task được gọi** trên dòng lệnh |
| `--rerun-tasks` | Chạy lại **mọi** task trong đồ thị, kể cả `compileJava` |

---

## 3.4 Đọc lý do chạy lại

```text
gradle stamp -Pver=3 --info

Task ':stamp' is not up-to-date because:
  Value of input property 'ver' has changed for task ':stamp'
```

Các lý do thường gặp:

- `Input property 'x' file ... has changed.`
- `Output property 'x' file ... has been removed.`
- `No history is available.`: lần đầu chạy, hoặc vừa xóa `.gradle`.
- `Task has not declared any outputs despite executing actions.`

Khi build chậm bất thường, chạy `--info` cho task nghi ngờ và đọc dòng `is not up-to-date because`.

---

## 3.5 Task không khai báo đầu ra

```kotlin
tasks.register("noDecl") { doLast { println("noDecl ran") } }
```

Chạy hai lần, kết quả thật: cả hai lần đều in `noDecl ran`, không bao giờ `UP-TO-DATE`.

| Khai báo | Hành vi |
|---|---|
| Không có `outputs` | Luôn chạy |
| Có `outputs`, không có `inputs` | `UP-TO-DATE` khi đầu ra còn nguyên |
| Có cả hai | Đầy đủ incremental build |

Task chỉ in thông tin, gọi API hay deploy thì luôn chạy là đúng. Task sinh file thì nên khai báo đầy đủ.

Sai lầm hay gặp: khai báo thiếu đầu vào. Task sẽ `UP-TO-DATE` dù đầu vào thật đã đổi, cho ra file cũ: lỗi khó phát hiện hơn nhiều so với build chậm.

---

## 3.6 Task class tự viết

Khi task phức tạp hoặc dùng lại nhiều lần, viết thành **class**. Đầu vào, đầu ra khai báo bằng annotation:

```kotlin
abstract class Greet : DefaultTask() {
    @get:Input
    abstract val who: Property<String>

    @get:OutputFile
    abstract val out: RegularFileProperty

    @TaskAction
    fun run() {
        val text = "Hello ${who.get()}"
        out.get().asFile.writeText(text)
        println(text)
    }
}

tasks.register<Greet>("greet") {
    who = "Gradle"
    out = layout.buildDirectory.file("greet.txt")
}
```

Kết quả thật: lần đầu `Hello Gradle`, lần hai `> Task :greet UP-TO-DATE`.

| Annotation | Ý nghĩa |
|---|---|
| `@get:Input` | Giá trị đầu vào |
| `@get:InputFile`, `@get:InputFiles`, `@get:InputDirectory` | File đầu vào |
| `@get:OutputFile`, `@get:OutputDirectory` | Đầu ra |
| `@get:Internal` | Không phải đầu vào, không so sánh |
| `@TaskAction` | Hàm chạy khi thực thi |

Class để `abstract`, property để `abstract val`: Gradle tự tạo phần cài đặt. Task class thật thường đặt trong `buildSrc` hoặc plugin riêng, phần 05.

---

## 3.7 Câu hỏi ôn tập

1. Gradle quyết định `UP-TO-DATE` dựa trên gì?
2. Kể các hàm khai báo đầu vào, đầu ra. Vì sao cần khai báo cả giá trị như phiên bản?
3. Năm tình huống trong thử nghiệm `upper` cho kết quả gì?
4. Sửa ngày giờ file mà không đổi nội dung thì task có chạy lại không?
5. `--rerun` và `--rerun-tasks` khác nhau thế nào?
6. Đọc lý do task chạy lại bằng cách nào?
7. Task không khai báo đầu ra thì sao? Khai báo thiếu đầu vào nguy hiểm thế nào?
8. Viết task class với `@Input`, `@OutputFile`, `@TaskAction`.
