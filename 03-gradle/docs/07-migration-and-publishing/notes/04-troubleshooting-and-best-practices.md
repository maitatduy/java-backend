# 4. Xử lý sự cố và thực hành tốt

## Mục lục

1. [Đọc thông báo lỗi](#41-đọc-thông-báo-lỗi)
2. [Các cờ chẩn đoán](#42-các-cờ-chẩn-đoán)
3. [Lỗi phụ thuộc](#43-lỗi-phụ-thuộc)
4. [Khi mọi cách đều không được](#44-khi-mọi-cách-đều-không-được)
5. [Nâng phiên bản Gradle](#45-nâng-phiên-bản-gradle)
6. [Danh sách thực hành tốt](#46-danh-sách-thực-hành-tốt)
7. [Câu hỏi ôn tập](#47-câu-hỏi-ôn-tập)

---

## 4.1 Đọc thông báo lỗi

Lỗi của Gradle có cấu trúc cố định:

```text
* What went wrong:
Execution failed for task ':shop-common:compileJava' (registered by plugin class 'org.gradle.api.plugins.JavaBasePlugin').
> Could not resolve all files for configuration ':shop-common:compileClasspath'.
   > Could not resolve org.nothing:nope:9.9.
     Required by:
         project ':shop-common'
      > No cached version of org.nothing:nope:9.9 available for offline mode.
```

Đọc từ ngoài vào trong, mỗi tầng `>` là nguyên nhân của tầng trên. **Dòng trong cùng** thường là nguyên nhân thật. Ở đây: chạy `--offline` mà thư viện chưa từng tải.

Có configuration cache, lỗi giải quyết phụ thuộc có thể được bọc thêm một tầng, kết quả thật:

```text
Configuration cache state could not be cached: field `classpath` of task `:shop-common:compileJava` ...
> Could not resolve all files for configuration ':shop-common:compileClasspath'.
```

Dòng đầu dễ làm tưởng lỗi do configuration cache. Đọc tiếp vào trong mới thấy lỗi thật là phụ thuộc.

---

## 4.2 Các cờ chẩn đoán

| Cờ | Dùng khi |
|---|---|
| `--info` | Muốn biết vì sao task chạy lại, vì sao không cache |
| `--debug` | Rất chi tiết, hiếm khi cần |
| `--stacktrace` | Lỗi trong plugin hoặc build script, cần vị trí |
| `--warning-mode all` | Xem mọi cảnh báo API sắp bị bỏ trước khi nâng Gradle |
| `--dry-run` hoặc `-m` | Xem task nào sẽ chạy mà không chạy |
| `--offline` | Kiểm tra build không cần mạng |
| `--refresh-dependencies` | Nghi thư viện trong cache bị hỏng hoặc snapshot cũ |
| `--rerun-tasks` | Bỏ qua mọi kiểm tra UP-TO-DATE |
| `--no-configuration-cache` | Loại trừ configuration cache khỏi nghi vấn |

Kết quả thật của `./gradlew build -m`: mọi task in ra với `SKIPPED`, ví dụ `:shop-api:compileJava SKIPPED`, `:shop-api:test SKIPPED`, không task nào chạy thật.

---

## 4.3 Lỗi phụ thuộc

| Thông báo | Nguyên nhân |
|---|---|
| `Could not find org.nothing:nope:9.9. Searched in the following locations:` | Sai tọa độ, sai phiên bản, hoặc thiếu repository |
| `No cached version ... available for offline mode` | Chạy `--offline` khi chưa tải |
| `Conflict found for module` | Bật `failOnVersionConflict`, phần 03 |
| `The following Gradle properties are missing for 'company' credentials` | Thiếu thông tin đăng nhập kho |

Công cụ điều tra, đã học ở phần 03:

```text
gradle :shop-api:dependencies --configuration runtimeClasspath
gradle :shop-api:dependencyInsight --dependency log --configuration runtimeClasspath
```

---

## 4.4 Khi mọi cách đều không được

Theo thứ tự, từ nhẹ tới nặng:

1. `gradle --stop` để dừng daemon có trạng thái lạ.
2. Chạy lại với `--no-configuration-cache --rerun-tasks`.
3. Xóa thư mục `.gradle` và `build` **trong dự án**.
4. `--refresh-dependencies`.
5. Cuối cùng mới xóa một phần `~/.gradle/caches`. Thư mục này dùng chung cho mọi dự án trên máy, xóa sẽ phải tải lại tất cả.

---

## 4.5 Nâng phiên bản Gradle

```text
./gradlew wrapper --gradle-version 9.9.4
```

Kết quả thật trong `gradle/wrapper/gradle-wrapper.properties`:

```text
distributionUrl=https\://services.gradle.org/distributions/gradle-9.9.4-bin.zip
```

Kiểm tra bằng `./gradlew --version`, kết quả thật:

```text
Gradle 9.9.4
Launcher JVM:  17.0.20.1 (Eclipse Adoptium 17.0.20.1+1)
```

Quy trình nâng phiên bản lớn:

1. Ở phiên bản cũ, chạy `--warning-mode all`, sửa hết cảnh báo deprecated.
2. Nâng wrapper, commit cả `gradle-wrapper.properties` và `gradle-wrapper.jar`.
3. Nâng các plugin bên ngoài lên phiên bản hỗ trợ Gradle mới.
4. Chạy `build` đầy đủ trên CI.

---

## 4.6 Danh sách thực hành tốt

**Cấu trúc**

- Commit wrapper, không cần cài Gradle.
- Kotlin DSL, version catalog cho mọi phiên bản.
- Convention plugin thay `allprojects`, `subprojects`.
- `repositoriesMode = FAIL_ON_PROJECT_REPOS`, chỉ khai báo repository trong settings.

**Phụ thuộc**

- `implementation` mặc định, `api` khi thật sự cần.
- Không dùng phiên bản động `+` và `latest.release`, hoặc bật dependency locking.
- Không dùng `mavenLocal()` trong build chung.

**Task**

- `tasks.register`, không `tasks.create`.
- Khai báo đủ `inputs`, `outputs`. Task tự viết đáng cache thì thêm `@CacheableTask`.
- Không dùng `project` trong `doLast`.

**Java**

- Toolchain cố định phiên bản Java.
- `useJUnitPlatform()` và `testLogging` rõ ràng.

**Hiệu năng và an toàn**

- Bật build cache, configuration cache, song song trong `gradle.properties`.
- Mật khẩu chỉ ở `~/.gradle/gradle.properties` hoặc secret của CI.

---

## 4.7 Câu hỏi ôn tập

1. Đọc thông báo lỗi nhiều tầng `>` thế nào? Dòng nào thường là nguyên nhân thật?
2. Vì sao lỗi phụ thuộc đôi khi trông như lỗi configuration cache?
3. Khi nào dùng `--info`, `--stacktrace`, `--warning-mode all`?
4. Phân biệt `Could not find` và `No cached version ... available for offline mode`.
5. Năm bước xử lý khi build hỏng không rõ lý do? Vì sao xóa `~/.gradle/caches` để cuối?
6. Nâng phiên bản Gradle thế nào? Cần commit những file nào?
7. Kể mười thực hành tốt khi viết build Gradle.
