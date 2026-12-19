# 2. Build cache

## Mục lục

1. [Build cache khác incremental build](#21-build-cache-khác-incremental-build)
2. [Bật build cache](#22-bật-build-cache)
3. [FROM-CACHE](#23-from-cache)
4. [Task nào được cache](#24-task-nào-được-cache)
5. [Cache từ xa](#25-cache-từ-xa)
6. [Câu hỏi ôn tập](#26-câu-hỏi-ôn-tập)

---

## 2.1 Build cache khác incremental build

| | Incremental build | Build cache |
|---|---|---|
| So với | Lần chạy **ngay trước** của task trong thư mục này | **Mọi** lần chạy đã lưu, kể cả nhánh khác, máy khác |
| Đầu ra phải còn | Có | Không, lấy lại từ cache |
| Trạng thái | `UP-TO-DATE` | `FROM-CACHE` |
| Bật sẵn | Có | Không |

Ví dụ incremental build không giúp được: chạy `clean`, chuyển sang nhánh khác rồi quay lại, CI build từ thư mục trống. Build cache giúp cả ba trường hợp.

Cách hoạt động: Gradle băm mọi đầu vào của task thành một **khóa cache**. Cùng khóa thì đầu ra giống nhau, nên lấy đầu ra đã lưu thay vì chạy lại.

---

## 2.2 Bật build cache

Từng lần:

```text
gradle build --build-cache
```

Mặc định cho dự án:

```properties
# gradle.properties
org.gradle.caching=true
```

Cache cục bộ nằm ở `~/.gradle/caches/build-cache-1`. Gradle tự dọn mục cũ không dùng sau một thời gian.

---

## 2.3 FROM-CACHE

Thử nghiệm trên build `shop`: chạy `clean build --build-cache` hai lần. Kết quả thật lần hai:

```text
> Task :shop-common:compileJava FROM-CACHE
> Task :shop-api:compileJava FROM-CACHE
> Task :shop-api:test FROM-CACHE
BUILD SUCCESSFUL in 4s
19 actionable tasks: 6 executed, 4 from cache, 9 up-to-date
```

Lần đầu mất 7 giây với `10 executed`. Kể cả `test` cũng lấy từ cache: cùng code, cùng thư viện thì kết quả test giống nhau, không cần chạy lại.

Chạy lại `clean build` **không** có `--build-cache`, kết quả thật: `10 executed, 9 up-to-date`, mọi task biên dịch chạy lại.

---

## 2.4 Task nào được cache

Không phải task nào cũng được cache. Task của plugin `java` như `compileJava`, `test`, `javadoc` đã đánh dấu cacheable. Task tự viết thì **không**, kể cả khi khai báo đủ đầu vào, đầu ra.

Task class `Greet` ở phần 02, chạy với `--build-cache --info`, kết quả thật:

```text
Caching disabled for task ':greet' because:
  Caching has not been enabled for the task
```

Thêm annotation `@CacheableTask`:

```kotlin
@CacheableTask
abstract class Greet : DefaultTask() {
    @get:Input abstract val who: Property<String>
    @get:OutputFile abstract val out: RegularFileProperty
    @TaskAction fun run() { ... }
}
```

Xóa file đầu ra rồi chạy lại, kết quả thật: `> Task :greet FROM-CACHE`.

Không nên cache:

| Loại task | Lý do |
|---|---|
| Sao chép, đóng gói như `Copy`, `Jar` | Chạy lại nhanh hơn tải từ cache. Kết quả thật với `--info`: `Caching disabled for task ':shop-common:jar' because: Not worth caching` |
| Task có tác dụng ra ngoài: deploy, gửi thông báo | Bỏ qua là sai |
| Task có đầu vào không khai báo đủ | Lấy kết quả sai từ cache |

Đầu vào thiếu với build cache còn nguy hiểm hơn với incremental build: kết quả sai có thể lan sang **máy khác**.

---

## 2.5 Cache từ xa

Đội nhiều người có thể dùng chung một **remote cache**:

```kotlin
// settings.gradle.kts
buildCache {
    local { isEnabled = true }
    remote<HttpBuildCache> {
        url = uri("https://cache.company.com/cache/")
        isPush = System.getenv("CI") != null
    }
}
```

Quy tắc thường dùng: **chỉ CI ghi** vào cache từ xa, máy lập trình viên chỉ đọc. Nhờ vậy cache chứa kết quả từ môi trường sạch, và lập trình viên kéo nhánh mới về có thể không phải biên dịch gì.

Máy chủ cache có thể là Develocity, hoặc image Docker `gradle/build-cache-node`.

---

## 2.6 Câu hỏi ôn tập

1. Build cache và incremental build khác nhau thế nào? Ba tình huống chỉ build cache giúp được?
2. Khóa cache được tạo từ đâu?
3. Bật build cache thế nào? Cache cục bộ nằm ở đâu?
4. Vì sao task `test` cũng lấy được từ cache?
5. Task tự viết có được cache không? Cần làm gì?
6. Loại task nào không nên cache?
7. Cache từ xa thường cấu hình ai được ghi? Vì sao?
