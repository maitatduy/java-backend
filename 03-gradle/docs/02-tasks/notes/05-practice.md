# 5. Thực hành

## Mục lục

1. [Cấu trúc thư mục gợi ý](#51-cấu-trúc-thư-mục-gợi-ý)
2. [Nội dung từng dự án](#52-nội-dung-từng-dự-án)
3. [Lỗi thường gặp](#53-lỗi-thường-gặp)
4. [Thử nhanh với dòng lệnh](#54-thử-nhanh-với-dòng-lệnh)
5. [Bài tập](#55-bài-tập)
6. [Tự kiểm tra](#56-tự-kiểm-tra)

---

## 5.1 Cấu trúc thư mục gợi ý

```text
03-gradle/practice/
├── 00-introduction/
├── 01-build-scripts/
└── 02-tasks/
    ├── theory/
    │   ├── task-basics/             register, doFirst, doLast, group
    │   ├── task-graph/              dependsOn, finalizedBy, mustRunAfter, onlyIf
    │   ├── incremental/             upper, stamp, noDecl, task class Greet
    │   └── task-types/              Copy, Sync, Zip, Delete, Exec
    │       ├── settings.gradle.kts
    │       ├── build.gradle.kts
    │       └── src/
    └── exercises/
        ├── ex01-hello-tasks/
        ├── ex02-action-order/
        ├── ex03-task-graph/
        ├── ex04-cleanup-finalizer/
        ├── ex05-skip-tasks/
        ├── ex06-up-to-date/
        ├── ex07-task-class/
        ├── ex08-process-resources/
        ├── ex09-hook-into-build/
        └── ex10-find-bug/
```

---

## 5.2 Nội dung từng dự án

| Dự án | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `task-basics` | Ghi chú 1 | Thứ tự action, `gradle tasks` theo nhóm, `register` và `create` |
| `task-graph` | Ghi chú 2 | Thứ tự in của mọi quan hệ, `SKIPPED`, `--dry-run` |
| `incremental` | Ghi chú 3 | Bảng năm tình huống chạy lại, đọc lý do bằng `--info` |
| `task-types` | Ghi chú 4 | `expand`, `rename`, `Sync` xóa file thừa, `Exec` lỗi |

Dự án `task-graph`, đã chạy thử, nên đặt `org.gradle.console=plain` trong `gradle.properties`:

```kotlin
tasks.register("compile") { doLast { println("compile") } }

tasks.register("pack") {
    dependsOn("compile")
    doFirst { println("pack first") }
    doLast { println("pack last") }
}

tasks.register("cleanupTmp") { doLast { println("cleanupTmp") } }

tasks.register("integ") {
    finalizedBy("cleanupTmp")
    doLast { println("integ") }
}

tasks.register("a") { doLast { println("a") } }
tasks.register("b") {
    mustRunAfter("a")
    doLast { println("b") }
}
```

```text
gradle pack          compile, pack first, pack last
gradle integ         integ, cleanupTmp
gradle b a           a, b
gradle b             b
```

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| Nội dung `println` in ra ở mọi lệnh, kể cả `help` | Đặt ngoài `doLast` | Chuyển vào `doLast` |
| `'fun create(...)' is deprecated` | Dùng `tasks.create` | Đổi sang `tasks.register` |
| `cannot serialize Gradle script object references` | Lambda dùng biến cấp script | Gán sang biến cục bộ trong khối cấu hình |
| `Invocation of 'Task.project' ... unsupported` | Dùng `project` trong `doLast` | Đọc ra biến trước |
| Task tự viết không hiện trong `gradle tasks` | Chưa đặt `group` | Đặt `group` hoặc dùng `--all` |
| `gradle clean` chạy task lạ | Không có task `clean`, tên bị hiểu là viết tắt | Thêm plugin `base` hoặc đổi tên task |
| Task luôn chạy, không bao giờ `UP-TO-DATE` | Không khai báo `outputs` | Khai báo `inputs`, `outputs` |
| Task `UP-TO-DATE` dù đầu vào đã đổi | Khai báo thiếu đầu vào | Thêm `inputs.property`, `inputs.file` |
| `Process 'command ...' finished with non-zero exit value` | Lệnh ngoài trả mã lỗi | Sửa lệnh hoặc `isIgnoreExitValue = true` |
| `mustRunAfter` không làm task kia chạy | `mustRunAfter` chỉ sắp thứ tự | Dùng `dependsOn` nếu cần kéo theo |

---

## 5.4 Thử nhanh với dòng lệnh

```text
gradle tasks
gradle tasks --all
gradle help --task pack
gradle pack --dry-run
gradle pack -x compile
gradle upper --info
gradle upper --rerun
gradle build --rerun-tasks
gradle build --continue
gradle maybe -PskipIt --info
```

---

## 5.5 Bài tập

1. **Task đầu tiên**: tạo task `hello` nhóm `demo`, mô tả `Say hello`, in `Hello Gradle`. Kiểm tra bằng `gradle tasks` và `gradle help --task hello`.

2. **Thứ tự action**: một task có hai `doFirst` và hai `doLast` khai báo xen kẽ. Đoán thứ tự in trước khi chạy, rồi kiểm tra. Thêm `doLast` cho task đó từ một khối `tasks.named` ở cuối file.

3. **Đồ thị task**: tạo `generate`, `compile`, `test`, `pack`, `publish` với quan hệ `dependsOn` hợp lý. Gọi `gradle publish --dry-run` và vẽ đồ thị. Gọi `gradle publish -x test` và so sánh.

4. **Dọn dẹp**: tạo `startServer`, `integrationTest`, `stopServer`. `stopServer` phải chạy sau `integrationTest` kể cả khi test lỗi. Chứng minh bằng một lần cho `integrationTest` ném `GradleException`.

5. **Bỏ qua task**: task `deploy` chỉ chạy khi có `-Penv=prod`. Thử với `onlyIf`, `enabled` và `-x`, ghi lại output với `--info` của mỗi cách.

6. **UP-TO-DATE**: task `report` đọc mọi file `.txt` trong `src` và ghi tổng số dòng vào `build/report.txt`. Kiểm tra năm tình huống trong ghi chú 3, thêm tình huống `touch` một file.

7. **Task class**: viết task class `Checksum` có `@InputFile source`, `@OutputFile target`, ghi SHA-256 của `source` vào `target`. Đăng ký hai task dùng class này cho hai file khác nhau.

8. **Xử lý resource**: task `Copy` sao chép `src/templates/*.properties` sang `build/config`, thay `${env}` và `${version}` bằng giá trị từ project property, đổi đuôi thành `.conf`. Đổi `-Penv=` và kiểm tra task chạy lại.

9. **Gắn vào vòng đời**: với dự án có plugin `java`, gắn task `printVersion` vào `assemble` và task `lintTodo` tìm chữ `TODO` trong `src/main/java` vào `check`. `lintTodo` báo lỗi nếu tìm thấy.

10. **Tìm bug**: build sau có năm vấn đề, hãy tìm và sửa:

```kotlin
val stage = providers.gradleProperty("stage").getOrElse("dev")

tasks.create("bundle") {
    println("Bundling for $stage")
    doLast {
        file("build/bundle.txt").writeText("stage=$stage version=${project.version}")
    }
}

tasks.register("release") {
    mustRunAfter("bundle")
    doLast { println("released") }
}
```

Biết rằng dự án bật configuration cache, người dùng muốn `gradle release` luôn tạo bundle trước, và đổi `-Pstage=` phải tạo lại bundle.

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Đăng ký task, `doFirst`, `doLast`, nhóm, mô tả, `register` và `create`.
- `dependsOn`, `finalizedBy`, `mustRunAfter`, `shouldRunAfter`, `onlyIf`, `enabled`, `-x`.
- Task vòng đời `assemble`, `check`, `build` và cách gắn task tự viết.
- Incremental build: khai báo đầu vào, đầu ra, đọc lý do chạy lại, `--rerun`.
- Task class với annotation, các kiểu `Copy`, `Sync`, `Zip`, `Delete`, `Exec`.
