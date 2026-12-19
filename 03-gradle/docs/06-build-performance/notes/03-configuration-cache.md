# 3. Configuration cache

## Mục lục

1. [Configuration cache làm gì](#31-configuration-cache-làm-gì)
2. [Bật và đọc thông báo](#32-bật-và-đọc-thông-báo)
3. [Khi nào cache bị làm mới](#33-khi-nào-cache-bị-làm-mới)
4. [Đọc giá trị ngoài đúng cách](#34-đọc-giá-trị-ngoài-đúng-cách)
5. [Lỗi tương thích](#35-lỗi-tương-thích)
6. [Câu hỏi ôn tập](#36-câu-hỏi-ôn-tập)

---

## 3.1 Configuration cache làm gì

Build cache và incremental build tiết kiệm phần **thực thi**. Configuration cache tiết kiệm phần **cấu hình**:

```text
lần đầu: đọc settings, chạy mọi build script, tạo đồ thị task  ->  lưu đồ thị
lần sau: cùng lệnh, không đổi gì                              ->  nạp đồ thị đã lưu, chạy thẳng
```

Lợi ích tăng theo số project: build vài trăm project có thể mất hàng chục giây chỉ để cấu hình.

Thêm một lợi ích: khi dùng configuration cache, task trong **cùng một project** cũng được chạy song song.

---

## 3.2 Bật và đọc thông báo

```properties
# gradle.properties
org.gradle.configuration-cache=true
```

Dự án sinh bằng `gradle init` đã bật sẵn. Từng lần: `--configuration-cache`, tắt tạm: `--no-configuration-cache`.

Kết quả thật, chạy `gradle help` hai lần:

```text
lần 1:
Calculating task graph as no cached configuration is available for tasks: help
Configuration cache entry stored.

lần 2:
Reusing configuration cache.
Configuration cache entry reused.
```

Thời gian thật trên build `shop` nhỏ, lần thứ hai của mỗi chế độ:

| Chế độ | `gradle help` |
|---|---|
| Không configuration cache | 3 giây |
| Có configuration cache | 2 giây |

Build nhỏ chênh ít. Build lớn chênh đáng kể.

Mỗi tổ hợp lệnh, ví dụ `build` và `test`, có mục cache riêng.

---

## 3.3 Khi nào cache bị làm mới

Gradle ghi lại mọi thứ phần cấu hình đã đọc. Một trong số đó đổi thì cấu hình lại. Kết quả thật khi sửa một build script:

```text
Calculating task graph as configuration cache cannot be reused because file 'shop-api\build.gradle.kts' has changed.
Configuration cache entry stored.
```

Những thứ được theo dõi:

- Mọi build script, settings, `gradle.properties`, convention plugin.
- File được đọc lúc cấu hình.
- Biến môi trường, system property, project property được đọc lúc cấu hình.

Không bị theo dõi: mã nguồn Java. Đổi code Java không làm mới configuration cache, chỉ làm task biên dịch chạy lại. Kết quả thật khi thêm một dòng vào `Money.java`:

```text
Reusing configuration cache.
> Task :shop-common:compileJava
Configuration cache entry reused.
```

---

## 3.4 Đọc giá trị ngoài đúng cách

Ba cách đọc biến môi trường `DB_PASSWORD`, đổi giá trị giữa các lần chạy, kết quả thật:

```kotlin
// cách 1: lazy, đọc trong doLast
tasks.register("show") {
    val pw = providers.environmentVariable("DB_PASSWORD").orElse("-")
    doLast { println("pw=${pw.get()}") }
}

// cách 2: đọc ngay lúc cấu hình
val pwNow = providers.environmentVariable("DB_PASSWORD").orElse("-").get()

// cách 3: Java thuần, lúc cấu hình
val sysNow = System.getenv("DB_PASSWORD") ?: "-"
```

| Cách | `DB_PASSWORD` đổi từ `a` sang `b` |
|---|---|
| 1 | `Configuration cache entry reused.`, in `pw=b` |
| 2 | `configuration cache cannot be reused because environment variable 'DB_PASSWORD' has changed.` |
| 3 | Như cách 2 |

Cả ba đều cho **kết quả đúng**. Cách 1 nhanh nhất vì không phải cấu hình lại. Gradle 9 phát hiện cả `System.getenv()` lúc cấu hình, nhưng vẫn nên dùng `providers` và đọc giá trị muộn nhất có thể.

---

## 3.5 Lỗi tương thích

Một số cách viết không lưu được vào cache. Hai lỗi đã gặp ở phần 01 và 02:

```text
Invocation of 'Task.project' by task ':bad' at execution time is unsupported with the configuration cache.
```

```text
Task `:maybe` of type `org.gradle.api.DefaultTask`: cannot serialize Gradle script object references
as these are not supported with the configuration cache.
```

Khi có lỗi, Gradle tạo báo cáo HTML:

```text
See the complete report at file:///.../build/reports/configuration-cache/.../configuration-cache-report.html
```

| Cách viết sai | Cách đúng |
|---|---|
| `project.version` trong `doLast` | Đọc ra `val` ở phần cấu hình |
| Lambda dùng biến cấp script | Gán sang `val` cục bộ trong khối task |
| `tasks.getByName("x")` trong `doLast` | Truyền giá trị cần qua property của task |
| Plugin cũ chưa hỗ trợ | Nâng phiên bản plugin, hoặc tắt cache cho dự án đó |

Chuyển dự án cũ sang configuration cache: bật thử với `org.gradle.configuration-cache.problems=warn`, đọc báo cáo, sửa từng lỗi rồi mới bật hẳn.

---

## 3.6 Câu hỏi ôn tập

1. Configuration cache tiết kiệm phần nào của build? Khác build cache thế nào?
2. Đọc hai thông báo `entry stored` và `entry reused`.
3. Những thứ gì làm configuration cache bị làm mới? Đổi code Java thì sao?
4. Ba cách đọc biến môi trường cho kết quả gì với configuration cache? Cách nào tốt nhất?
5. Kể hai lỗi tương thích hay gặp và cách sửa.
6. Chuyển dự án cũ sang configuration cache theo quy trình nào?
