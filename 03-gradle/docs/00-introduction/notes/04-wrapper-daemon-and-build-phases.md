# 4. Wrapper, daemon và ba giai đoạn build

## Mục lục

1. [Gradle Wrapper](#41-gradle-wrapper)
2. [Tạo và nâng cấp wrapper](#42-tạo-và-nâng-cấp-wrapper)
3. [Gradle Daemon](#43-gradle-daemon)
4. [Ba giai đoạn build](#44-ba-giai-đoạn-build)
5. [Cấu hình lười của task](#45-cấu-hình-lười-của-task)
6. [Tham số dòng lệnh hay dùng](#46-tham-số-dòng-lệnh-hay-dùng)
7. [Câu hỏi ôn tập](#47-câu-hỏi-ôn-tập)

---

## 4.1 Gradle Wrapper

**Wrapper** là script đi kèm dự án, tự tải đúng phiên bản Gradle khi chạy. Ý tưởng giống Maven Wrapper, nhưng với Gradle thì wrapper là **cách dùng chuẩn**: gần như mọi dự án Gradle đều có.

| File | Commit vào Git | Vai trò |
|---|---|---|
| `gradlew` | Có | Script cho Linux, macOS, Git Bash |
| `gradlew.bat` | Có | Script cho Windows |
| `gradle/wrapper/gradle-wrapper.jar` | **Có** | Chương trình nhỏ tải và chạy Gradle |
| `gradle/wrapper/gradle-wrapper.properties` | Có | Phiên bản Gradle cần dùng |

Nội dung `gradle-wrapper.properties` thật:

```properties
distributionBase=GRADLE_USER_HOME
distributionPath=wrapper/dists
distributionUrl=https\://services.gradle.org/distributions/gradle-9.9.4-bin.zip
networkTimeout=10000
validateDistributionUrl=true
zipStoreBase=GRADLE_USER_HOME
zipStorePath=wrapper/dists
```

Lần đầu chạy `./gradlew`, bản Gradle được tải vào `~/.gradle/wrapper/dists/gradle-9.9.4-bin/`. Các dự án dùng cùng phiên bản dùng chung bản đã tải.

Lợi ích:

- Mọi máy, mọi người, CI dùng **cùng một phiên bản** Gradle.
- Người mới chỉ cần JDK, không cần cài Gradle.
- Nâng cấp Gradle bằng một commit sửa `distributionUrl`.

Trên Linux, macOS mà gặp `Permission denied` thì cấp quyền chạy: `chmod +x gradlew`, và commit quyền đó bằng `git update-index --chmod=+x gradlew`.

---

## 4.2 Tạo và nâng cấp wrapper

```text
gradle wrapper --gradle-version 9.9.4
./gradlew wrapper --gradle-version 9.9.5      nâng cấp bằng chính wrapper cũ
./gradlew --version
```

Nâng cấp nên chạy lệnh **hai lần**: lần đầu sửa `gradle-wrapper.properties`, lần hai chạy bằng phiên bản mới để cập nhật cả `gradle-wrapper.jar` và script.

Bảo mật: `gradle-wrapper.jar` là file nhị phân được commit vào repository. GitHub Action `gradle/actions/wrapper-validation` kiểm tra jar này khớp với bản chính thức, chống việc bị thay bằng jar độc hại.

---

## 4.3 Gradle Daemon

Khởi động JVM, nạp Gradle, biên dịch build script tốn vài giây. **Daemon** là tiến trình nền giữ sẵn mọi thứ đó trong bộ nhớ:

```text
Lần đầu:  Starting a Gradle Daemon
          ...
Lần sau:  dùng lại daemon đang chạy, nhanh hơn nhiều
```

Daemon tự tắt sau ba giờ không dùng.

| Lệnh | Tác dụng |
|---|---|
| `./gradlew --status` | Liệt kê daemon của phiên bản Gradle này |
| `./gradlew --stop` | Tắt mọi daemon của phiên bản này |
| `./gradlew --no-daemon build` | Chạy không dùng daemon |

Kết quả thật của `--status`:

```text
   PID STATUS   INFO
  3388 IDLE     9.9.4
 13932 STOPPED  (stop command received)
```

Khi nào tắt daemon: build báo lỗi lạ mà `clean` không hết, sau khi đổi JDK, hoặc máy thiếu RAM. Trong CI, daemon vẫn được dùng mặc định và tự dọn khi job kết thúc.

---

## 4.4 Ba giai đoạn build

Mỗi lần chạy, Gradle đi qua ba giai đoạn:

| Giai đoạn | Việc | Đọc file |
|---|---|---|
| **Initialization** | Xác định build gồm những project nào | `settings.gradle.kts` |
| **Configuration** | Chạy build script, tạo đối tượng task, xây đồ thị task | `build.gradle.kts` của các project |
| **Execution** | Chạy các task được yêu cầu và task chúng phụ thuộc | |

Thử nghiệm: thêm vào `app/build.gradle.kts`:

```kotlin
println("CONFIG: configuring project ${project.name}")

tasks.register("hello") {
    println("CONFIG: configuring task hello")
    doLast {
        println("EXEC: running task hello")
    }
}
```

Kết quả thật của `gradle hello`:

```text
CONFIG: configuring project app
CONFIG: configuring task hello
> Task :app:hello
EXEC: running task hello
```

- Dòng `println` ở ngoài chạy ở giai đoạn **cấu hình**, mỗi lần build.
- Code trong `doLast` chạy ở giai đoạn **thực thi**, chỉ khi task được chạy.

Lỗi người mới hay mắc: đặt việc nặng như đọc file lớn, gọi mạng trực tiếp trong khối cấu hình thay vì trong `doLast`. Việc đó chạy ở **mọi** lần build, kể cả `gradle tasks`, làm build chậm.

---

## 4.5 Cấu hình lười của task

Cũng với build script trên, chạy `gradle compileJava`. Kết quả thật:

```text
CONFIG: configuring project app
> Task :app:compileJava UP-TO-DATE
```

Không có dòng `configuring task hello`. Vì `tasks.register` là **lazy**: khối cấu hình của task chỉ chạy khi task thật sự cần dùng. Đây là lý do luôn dùng `register` thay cho `create`, học kỹ ở phần 02.

---

## 4.6 Tham số dòng lệnh hay dùng

| Tham số | Tác dụng |
|---|---|
| `-q`, `--quiet` | Chỉ in lỗi và output của task |
| `-i`, `--info` | Log chi tiết hơn |
| `-d`, `--debug` | Log debug, rất dài |
| `--stacktrace` | In stack trace khi lỗi |
| `--console=plain` | Log văn bản thường, không thanh tiến trình |
| `-x test` | Loại task `test` khỏi đồ thị, log không còn dòng `:app:test` |
| `--offline` | Không lên mạng |
| `--refresh-dependencies` | Kiểm tra lại mọi thư viện với kho |
| `--continue` | Lỗi ở một task vẫn chạy tiếp các task không liên quan |
| `--dry-run`, `-m` | In task sẽ chạy, không chạy thật |
| `-p app` | Chạy build từ thư mục khác |
| `--scan` | Tạo build scan trên web để phân tích build |

Viết tắt tên task: Gradle nhận **camelCase viết tắt**. Kết quả thật:

```text
gradle cJ
> Task :app:compileJava UP-TO-DATE

gradle c
Task 'c' is ambiguous in root project 'hello' and its subprojects. Candidates are: 'check', 'classes', 'clean'.

gradle biuld
Task 'biuld' not found in root project 'hello' and its subprojects. Some candidates are: 'build'.
```

---

## 4.7 Câu hỏi ôn tập

1. Wrapper gồm những file nào? File nào phải commit?
2. Nâng cấp phiên bản Gradle của dự án bằng lệnh nào? Vì sao chạy hai lần?
3. Vì sao phải kiểm tra `gradle-wrapper.jar`?
4. Daemon là gì? Kể ba lệnh làm việc với daemon.
5. Ba giai đoạn build là gì? Mỗi giai đoạn đọc file nào?
6. Code ngoài `doLast` và trong `doLast` chạy khi nào?
7. Vì sao `gradle compileJava` không in dòng cấu hình của task `hello`?
8. Kể năm tham số dòng lệnh hay dùng.
