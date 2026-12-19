# 4. Daemon, song song và tinh chỉnh

## Mục lục

1. [Daemon](#41-daemon)
2. [Bộ nhớ](#42-bộ-nhớ)
3. [Chạy song song](#43-chạy-song-song)
4. [Theo dõi hệ thống file](#44-theo-dõi-hệ-thống-file)
5. [Thói quen viết build nhanh](#45-thói-quen-viết-build-nhanh)
6. [Danh sách kiểm tra](#46-danh-sách-kiểm-tra)
7. [Câu hỏi ôn tập](#47-câu-hỏi-ôn-tập)

---

## 4.1 Daemon

Nhắc lại từ phần 00: daemon là JVM chạy nền, giữ Gradle đã nạp và mã đã được JIT tối ưu giữa các lần build.

| Lệnh | Tác dụng |
|---|---|
| `gradle --status` | Liệt kê daemon |
| `gradle --stop` | Dừng mọi daemon cùng phiên bản |
| `--no-daemon` | Chạy một lần không dùng daemon |

Daemon **không** được dùng lại khi khác phiên bản Gradle, khác JDK, hoặc khác `org.gradle.jvmargs`. Mỗi lần đổi những thứ này sinh daemon mới, máy có thể có nhiều daemon cùng lúc tốn bộ nhớ.

Trên CI chạy một lần rồi xóa máy, daemon không có lợi. Gradle vẫn dùng daemon nhưng có thể đặt `org.gradle.daemon=false` để tránh tiến trình nền thừa.

---

## 4.2 Bộ nhớ

```properties
# gradle.properties
org.gradle.jvmargs=-Xmx2g -XX:MaxMetaspaceSize=512m -Dfile.encoding=UTF-8
```

Dấu hiệu thiếu bộ nhớ:

- `java.lang.OutOfMemoryError: Java heap space` hoặc `Metaspace`.
- Build chậm dần theo thời gian vì GC chạy liên tục.
- Daemon bị dừng giữa chừng.

Bộ nhớ cho **test** cấu hình riêng, vì test chạy trong JVM riêng:

```kotlin
tasks.test {
    maxHeapSize = "1g"
}
```

---

## 4.3 Chạy song song

```properties
org.gradle.parallel=true
```

| Cờ | Song song cái gì |
|---|---|
| `org.gradle.parallel=true` | Task của các **project khác nhau** |
| Configuration cache | Thêm task trong **cùng project** |
| `maxParallelForks` của `Test` | Các **class test** trong nhiều JVM |
| `--max-workers=N` | Giới hạn tổng số luồng, mặc định bằng số nhân CPU |

```kotlin
tasks.test {
    maxParallelForks = (Runtime.getRuntime().availableProcessors() / 2).coerceAtLeast(1)
}
```

Test chạy song song phải độc lập: không dùng chung file, cổng mạng, bản ghi cơ sở dữ liệu. Test hỏng ngẫu nhiên sau khi bật song song là dấu hiệu chúng phụ thuộc nhau.

---

## 4.4 Theo dõi hệ thống file

Gradle theo dõi thay đổi file qua hệ điều hành, giữ trạng thái file trong bộ nhớ giữa các lần build, nên không phải quét lại toàn bộ thư mục. Tính năng bật mặc định trên Windows, macOS, Linux.

Tắt khi gặp lỗi với ổ mạng hoặc hệ thống file lạ: `--no-watch-fs` hoặc `org.gradle.vfs.watch=false`.

---

## 4.5 Thói quen viết build nhanh

| Nên | Tránh |
|---|---|
| `tasks.register`, `named`, `configureEach` | `tasks.create`, `getByName`, vòng lặp qua mọi task |
| Việc nặng trong `doLast` | Gọi mạng, đọc file lớn ở phần cấu hình |
| `providers` và đọc lazy | `.get()` ngay khi cấu hình |
| Convention plugin | `allprojects`, `subprojects` |
| Khai báo đủ `inputs`, `outputs` | Task không có đầu ra |
| Phiên bản cố định | Phiên bản động `+` buộc kiểm tra kho mạng |
| Lọc nội dung repository | Nhiều repository không lọc, mỗi thư viện hỏi mọi kho |

---

## 4.6 Danh sách kiểm tra

`gradle.properties` cho dự án mới:

```properties
org.gradle.jvmargs=-Xmx2g -Dfile.encoding=UTF-8
org.gradle.parallel=true
org.gradle.caching=true
org.gradle.configuration-cache=true
```

Thứ tự tối ưu một build chậm:

1. Đo bằng `--profile`, xác định chậm ở khởi động, cấu hình hay thực thi.
2. Chạy hai lần liên tiếp, sửa mọi task không `UP-TO-DATE` ở lần hai.
3. Bật build cache, sửa task không cache được mà nên cache.
4. Bật configuration cache, sửa lỗi tương thích.
5. Bật song song, kiểm tra test độc lập.
6. Tăng bộ nhớ nếu thấy GC nhiều.

---

## 4.7 Câu hỏi ôn tập

1. Khi nào daemon không được dùng lại? Hệ quả với bộ nhớ máy?
2. Cấu hình bộ nhớ cho daemon và cho test ở đâu? Vì sao tách riêng?
3. Kể bốn cơ chế chạy song song và mỗi cơ chế song song cái gì.
4. Test hỏng ngẫu nhiên sau khi bật song song nói lên điều gì?
5. Theo dõi hệ thống file giúp gì? Khi nào tắt?
6. Kể năm thói quen giúp build nhanh.
7. Thứ tự sáu bước tối ưu một build chậm?
