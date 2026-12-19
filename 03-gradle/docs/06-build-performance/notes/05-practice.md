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
├── 02-tasks/
├── 03-dependencies/
├── 04-java-and-testing/
├── 05-multi-project/
└── 06-build-performance/
    ├── theory/
    │   ├── shop-perf/               bản sao của shop ở phần 05, bật mọi tính năng
    │   │   ├── gradle.properties
    │   │   └── measurements.md      bảng thời gian trước và sau từng bước
    │   └── cache-tasks/             task class có và không có @CacheableTask
    └── exercises/
        ├── ex01-profile/
        ├── ex02-up-to-date-audit/
        ├── ex03-build-cache/
        ├── ex04-cacheable-task/
        ├── ex05-volatile-input/
        ├── ex06-config-cache/
        ├── ex07-env-lazy/
        ├── ex08-parallel-tests/
        ├── ex09-memory/
        └── ex10-find-bug/
```

---

## 5.2 Nội dung từng dự án

| Dự án | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `shop-perf` | Ghi chú 1 đến 4 | Bảng đo thời gian `clean build` và `help` qua từng bước bật tính năng |
| `cache-tasks` | Ghi chú 2 | `Caching has not been enabled for the task` rồi `FROM-CACHE` sau khi thêm annotation |

Bảng đo gợi ý cho `measurements.md`, ghi kết quả thật trên máy của bạn:

```text
| Bước                              | clean build | build lần 2 | help lần 2 |
|-----------------------------------|-------------|-------------|------------|
| Không bật gì                      |             |             |            |
| org.gradle.caching=true           |             |             |            |
| org.gradle.configuration-cache    |             |             |            |
| org.gradle.parallel=true          |             |             |            |
```

Kết quả tham khảo trên build `shop` nhỏ: `clean build` từ 7 giây xuống 4 giây khi có build cache, `help` từ 3 giây xuống 2 giây khi có configuration cache.

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| Không thấy `FROM-CACHE` sau `clean` | Chưa bật build cache | `--build-cache` hoặc `org.gradle.caching=true` |
| `Caching has not been enabled for the task` | Task tự viết thiếu `@CacheableTask` | Thêm annotation nếu task đáng cache |
| `Not worth caching` | Task như `jar` chạy lại nhanh hơn tải cache | Bình thường |
| Task không bao giờ `UP-TO-DATE` | Đầu vào chứa thời gian, số ngẫu nhiên, hoặc thiếu đầu ra | Đọc `--info`, bỏ đầu vào biến động |
| `configuration cache cannot be reused because ... has changed` | Script, property hoặc biến môi trường đọc lúc cấu hình đã đổi | Bình thường nếu thật sự đổi, đọc lazy để tránh |
| `Invocation of 'Task.project' ... unsupported` | Dùng `project` lúc thực thi | Đọc ra biến lúc cấu hình |
| `cannot serialize Gradle script object references` | Lambda dùng biến cấp script | Gán sang biến cục bộ |
| `The Gradle Terms of Use have not been agreed to` | Dùng `--scan` chưa đồng ý điều khoản | Dùng `--profile`, hoặc hỏi công ty trước |
| `OutOfMemoryError: Metaspace` | Daemon thiếu bộ nhớ | Tăng `org.gradle.jvmargs` |
| Test hỏng ngẫu nhiên khi bật song song | Test phụ thuộc nhau | Cô lập dữ liệu, cổng, file của từng test |

---

## 5.4 Thử nhanh với dòng lệnh

```text
gradle build --profile
gradle build --build-cache
gradle clean build --build-cache
gradle help --configuration-cache
gradle help --no-configuration-cache
gradle build --parallel --max-workers=4
gradle compileJava --info
gradle --status
gradle --stop
```

---

## 5.5 Bài tập

1. **Profile**: chạy `gradle clean build --profile` trên dự án phần 05. Mở báo cáo, ghi thời gian cấu hình, thời gian từng task, task chậm nhất.

2. **Kiểm tra UP-TO-DATE**: chạy `gradle build` hai lần. Liệt kê mọi task không `UP-TO-DATE` ở lần hai, đọc lý do bằng `--info` và sửa.

3. **Build cache**: bật build cache, chạy `clean build` hai lần, ghi dòng `actionable tasks` mỗi lần. Chuyển sang một nhánh Git khác rồi quay lại, chạy `clean build` lần nữa và giải thích.

4. **Task cache được**: viết task class đếm số dòng mã nguồn, khai báo đủ đầu vào và đầu ra. Chứng minh trước khi thêm `@CacheableTask` không có `FROM-CACHE`, sau khi thêm thì có.

5. **Đầu vào biến động**: thêm `inputs.property("time", System.currentTimeMillis())` vào task ở bài 4. Quan sát task không bao giờ `UP-TO-DATE` và không bao giờ `FROM-CACHE`. Sửa lại.

6. **Configuration cache**: bật configuration cache cho một build cũ có `project` trong `doLast` và biến cấp script trong lambda. Đọc báo cáo HTML, sửa từng lỗi.

7. **Đọc biến môi trường**: cài ba cách đọc `DB_PASSWORD` như ghi chú 3, đổi giá trị giữa các lần chạy, ghi lại dòng thông báo của configuration cache với mỗi cách.

8. **Test song song**: viết 20 class test mỗi class ngủ 500 ms. Đo thời gian `test` với `maxParallelForks` là 1, 2, 4.

9. **Bộ nhớ**: đặt `org.gradle.jvmargs=-Xmx64m` và chạy build, đọc lỗi. Tìm mức bộ nhớ nhỏ nhất build vẫn chạy ổn. Kiểm tra `gradle --status` sau mỗi lần đổi.

10. **Tìm bug**: build sau có năm vấn đề về hiệu năng, hãy tìm và sửa:

```kotlin
val gitHash = ProcessBuilder("git", "rev-parse", "HEAD").start()
    .inputStream.bufferedReader().readText().trim()

tasks.create("stamp") {
    inputs.property("time", System.currentTimeMillis())
    doLast {
        file("build/stamp.txt").writeText("$gitHash ${project.version}")
    }
}

dependencies {
    implementation("com.google.guava:guava:33.+")
}
```

```properties
# gradle.properties
org.gradle.caching=false
```

Biết rằng dự án bật configuration cache, đội muốn `stamp` chỉ chạy lại khi commit đổi, và build mất vài giây ở phần cấu hình dù chỉ gọi `gradle help`.

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Ba phần của thời gian build, đọc dòng `actionable tasks`, `--profile`, lưu ý về build scan.
- Build cache khác incremental build, `FROM-CACHE`, `@CacheableTask`, cache từ xa.
- Configuration cache: lưu, dùng lại, làm mới, đọc giá trị lazy, lỗi tương thích.
- Daemon, bộ nhớ, bốn cơ chế song song, theo dõi hệ thống file.
- Danh sách kiểm tra và thứ tự tối ưu một build chậm.
