# 2. Cài đặt Gradle

## Mục lục

1. [Có cần cài Gradle không](#21-có-cần-cài-gradle-không)
2. [Yêu cầu JDK](#22-yêu-cầu-jdk)
3. [Tải và giải nén](#23-tải-và-giải-nén)
4. [Biến môi trường](#24-biến-môi-trường)
5. [Kiểm tra cài đặt](#25-kiểm-tra-cài-đặt)
6. [Thư mục ~/.gradle](#26-thư-mục-gradle)
7. [Gradle trong IntelliJ](#27-gradle-trong-intellij)
8. [Câu hỏi ôn tập](#28-câu-hỏi-ôn-tập)

---

## 2.1 Có cần cài Gradle không

Hầu hết dự án Gradle đã có **wrapper** `gradlew`, tự tải đúng phiên bản Gradle về khi chạy lần đầu, xem ghi chú 4. Vì vậy:

| Tình huống | Cần cài Gradle? |
|---|---|
| Clone dự án có sẵn `gradlew` | **Không**, chạy `./gradlew build` |
| Tạo dự án mới bằng `gradle init` | Có, hoặc dùng Spring Initializr, IntelliJ để tạo |
| Thêm wrapper cho dự án chưa có | Có, chạy `gradle wrapper` một lần |

Cài Gradle toàn cục vẫn tiện cho việc học và tạo dự án, nhưng khi làm việc hằng ngày hãy luôn dùng `./gradlew`.

---

## 2.2 Yêu cầu JDK

Gradle chạy trên JVM nên cần JDK. Gradle 9 yêu cầu **Java 17 trở lên** để chạy chính Gradle.

Phân biệt hai JDK:

| JDK | Dùng để | Cấu hình |
|---|---|---|
| JDK chạy Gradle | Chạy daemon của Gradle | `JAVA_HOME` hoặc `PATH` |
| JDK biên dịch dự án | Biên dịch và test mã nguồn | **Toolchain** trong `build.gradle.kts`, xem phần 04 |

Hai JDK có thể khác nhau: Gradle chạy bằng Java 21 vẫn biên dịch được dự án nhắm Java 17.

---

## 2.3 Tải và giải nén

1. Vào trang `https://gradle.org/releases/`, tải bản **binary-only**, file `gradle-9.9.4-bin.zip`.
2. Kiểm tra checksum SHA-256 được công bố kèm file.
3. Giải nén vào thư mục không có dấu cách và tiếng Việt, ví dụ `C:/tools/gradle-9.9.4` hoặc `/opt/gradle/gradle-9.9.4`.

```text
gradle-9.9.4/
├── bin/
│   ├── gradle          script cho Linux, macOS, Git Bash
│   └── gradle.bat      script cho Windows
├── lib/                thư viện của Gradle
└── init.d/             init script dùng chung, thường để trống
```

Cách khác:

| Hệ điều hành | Lệnh |
|---|---|
| macOS | `brew install gradle` |
| Linux, macOS | `sdk install gradle 9.9.4` với SDKMAN |
| Windows | `scoop install gradle` hoặc `choco install gradle` |

---

## 2.4 Biến môi trường

| Biến | Giá trị | Bắt buộc |
|---|---|---|
| `JAVA_HOME` | Thư mục JDK | Nên có |
| `PATH` | Thêm `gradle-9.9.4/bin` | Có, nếu muốn gõ `gradle` ở mọi nơi |
| `GRADLE_USER_HOME` | Thư mục cache, mặc định `~/.gradle` | Không, chỉ đổi khi ổ đĩa đầy |
| `GRADLE_OPTS` | Tham số JVM cho tiến trình khởi động | Hiếm dùng |

Trên Windows: Settings, System, About, Advanced system settings, Environment Variables, sửa `Path`, thêm `C:/tools/gradle-9.9.4/bin`. Mở **terminal mới** sau khi sửa.

---

## 2.5 Kiểm tra cài đặt

```text
gradle --version
```

Kết quả thật:

```text
------------------------------------------------------------
Gradle 9.9.4
------------------------------------------------------------

Build time:    2026-12-10 13:31:58 UTC
Revision:      2ba2e7612d71111c28a471d1c68e0a7bf8605a7c

Kotlin:        2.4.21
Groovy:        4.0.33
Ant:           Apache Ant(TM) version 1.10.17 compiled on April 6 2026
Launcher JVM:  17.0.20.1 (Eclipse Adoptium 17.0.20.1+1)
Daemon JVM:    C:\Program Files\Eclipse Adoptium\jdk-17.0.20.101-hotspot (no Daemon JVM specified, using current Java home)
OS:            Windows 10 10.0 amd64
```

Đọc kết quả:

- `Kotlin`: phiên bản Kotlin dùng để biên dịch build script `.kts`.
- `Launcher JVM`: JVM chạy lệnh `gradle`.
- `Daemon JVM`: JVM chạy daemon, nơi build thật sự diễn ra.

Lỗi thường gặp:

| Thông báo | Nguyên nhân |
|---|---|
| `gradle: command not found`, `'gradle' is not recognized` | Chưa thêm `bin` vào `PATH`, chưa mở terminal mới |
| `ERROR: JAVA_HOME is set to an invalid directory` | `JAVA_HOME` trỏ sai thư mục |
| Báo cần JVM mới hơn | JDK chạy Gradle cũ hơn Java 17 |

---

## 2.6 Thư mục ~/.gradle

Gradle lưu mọi thứ dùng chung trong `~/.gradle`, tương tự `~/.m2` của Maven nhưng chứa nhiều thứ hơn:

```text
~/.gradle/
├── caches/
│   ├── modules-2/files-2.1/      thư viện đã tải, theo groupId
│   ├── 9.9.4/                    cache riêng của từng phiên bản Gradle
│   └── jars-9/                   build script đã biên dịch
├── wrapper/dists/                các bản Gradle do wrapper tải về
├── daemon/                       log của daemon
└── gradle.properties             cấu hình cá nhân, tùy chọn
```

Khác Maven: thư mục `modules-2` lưu theo cấu trúc riêng có mã băm, **không** dùng làm kho cho dự án khác được. Gradle cũng **không** đọc `~/.m2/repository` trừ khi khai báo `mavenLocal()`.

Thư mục này có thể lớn tới vài GB. Xóa `caches` an toàn, Gradle sẽ tải lại khi cần.

---

## 2.7 Gradle trong IntelliJ

IntelliJ IDEA hỗ trợ Gradle sẵn:

- Mở thư mục có `settings.gradle.kts`, IntelliJ tự nhận dự án Gradle và **import**.
- Cửa sổ **Gradle** bên phải: danh sách task, bấm đúp để chạy.
- Nút **Reload All Gradle Projects** sau khi sửa build script.
- Settings, Build Tools, Gradle: chọn **Gradle JVM**, chọn dùng wrapper.

Mặc định IntelliJ giao việc build và chạy test cho Gradle, nên kết quả trong IDE giống hệt dòng lệnh.

---

## 2.8 Câu hỏi ôn tập

1. Khi nào cần cài Gradle toàn cục, khi nào chỉ cần `gradlew`?
2. Gradle 9 cần JDK phiên bản nào? JDK chạy Gradle và JDK biên dịch dự án khác nhau thế nào?
3. Cài Gradle trên Windows gồm những bước nào?
4. `GRADLE_USER_HOME` là gì? Khi nào cần đổi?
5. Đọc kết quả `gradle --version`: `Launcher JVM` và `Daemon JVM` là gì?
6. `~/.gradle` chứa những gì? Khác `~/.m2` thế nào?
7. IntelliJ làm gì khi mở một dự án Gradle?
