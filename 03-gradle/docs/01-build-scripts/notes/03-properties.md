# 3. Property

## Mục lục

1. [Tọa độ của project](#31-tọa-độ-của-project)
2. [Project property](#32-project-property)
3. [Các cách truyền giá trị](#33-các-cách-truyền-giá-trị)
4. [Thứ tự ưu tiên](#34-thứ-tự-ưu-tiên)
5. [Đọc property an toàn với providers](#35-đọc-property-an-toàn-với-providers)
6. [Extra property](#36-extra-property)
7. [Câu hỏi ôn tập](#37-câu-hỏi-ôn-tập)

---

## 3.1 Tọa độ của project

```kotlin
group = "com.backend"
version = "1.0.0"
```

| Gradle | Maven | Mặc định |
|---|---|---|
| `group` | `groupId` | Rỗng |
| Tên project | `artifactId` | Tên thư mục, hoặc `rootProject.name` |
| `version` | `version` | `unspecified` |

Tọa độ chỉ quan trọng khi **phát hành** artifact, phần 07. Với ứng dụng không phát hành, nhiều dự án bỏ trống. Quy ước `-SNAPSHOT` của Maven vẫn được dùng khi phát hành lên kho Maven.

Tên file jar lấy từ tên project và `version`: `build/libs/p1-1.0.0.jar`.

---

## 3.2 Project property

**Project property** là cặp `key=value` dạng chuỗi, truyền từ bên ngoài vào build script. Dùng để thay đổi build mà không sửa code: môi trường, phiên bản, mật khẩu kho.

Khai báo trong `gradle.properties`:

```properties
appEnv=dev
```

Đọc trong build script:

```kotlin
val appEnv: String by project
```

`by project` nghĩa là "lấy từ project property tên `appEnv`". Thiếu property này, kết quả thật:

```text
Cannot get non-null property 'appEnv' on root project 'p1' as it does not exist
```

---

## 3.3 Các cách truyền giá trị

| Cách | Ví dụ | Dùng khi |
|---|---|---|
| `gradle.properties` của dự án | `appEnv=dev` | Giá trị mặc định, commit vào Git |
| `~/.gradle/gradle.properties` | `nexusPassword=...` | Bí mật, cấu hình cá nhân |
| Dòng lệnh `-P` | `gradle build -PappEnv=prod` | Đổi tạm cho một lần chạy |
| Biến môi trường `ORG_GRADLE_PROJECT_` | `ORG_GRADLE_PROJECT_appEnv=ci` | CI, đưa secret vào mà không ghi file |
| System property `-D` | `gradle build -Dmode=fast` | Property của JVM, khác project property |
| Biến môi trường thường | `DB_PASSWORD=...` | Đọc trực tiếp bằng `providers.environmentVariable` |

Lưu ý tên biến môi trường: tránh trùng với biến mà script `gradle`, `gradlew` dùng nội bộ. Thử đọc biến `APP_HOME` cho kết quả thật là đường dẫn cài Gradle, vì script khởi động đã ghi đè biến này.

---

## 3.4 Thứ tự ưu tiên

Thử nghiệm với `appEnv`, kết quả thật:

| Nguồn đặt giá trị | Kết quả in ra |
|---|---|
| Chỉ `gradle.properties` của dự án | `env=dev` |
| Thêm `~/.gradle/gradle.properties` có `appEnv=user` | `env=user` |
| Thêm biến `ORG_GRADLE_PROJECT_appEnv=ci` | `env=ci` |
| Biến môi trường và `-PappEnv=cli` cùng lúc | `env=cli` |

Từ cao xuống thấp:

```text
-P trên dòng lệnh
  > biến môi trường ORG_GRADLE_PROJECT_x
    > ~/.gradle/gradle.properties
      > gradle.properties của dự án
```

Quy tắc dễ nhớ: nguồn **gần người chạy** thắng nguồn **gần mã nguồn**. Nhờ vậy giá trị mặc định nằm trong dự án, còn mỗi máy, mỗi lần chạy ghi đè được.

---

## 3.5 Đọc property an toàn với providers

`by project` báo lỗi khi thiếu. Khi property là tùy chọn, dùng `providers`:

```kotlin
val dbUrl = providers.gradleProperty("dbUrl").orElse("none")
val mode = providers.systemProperty("mode").orElse("-")
val password = providers.environmentVariable("DB_PASSWORD").orElse("-")

tasks.register("show") {
    doLast {
        println("db=${dbUrl.get()} mode=${mode.get()} password=${password.get()}")
    }
}
```

Kết quả thật:

```text
gradle -q show
db=none mode=- password=-

gradle -q show -PdbUrl=jdbc:x -Dmode=fast
db=jdbc:x mode=fast password=-

DB_PASSWORD=secret gradle -q show
db=none mode=- password=secret
```

| Hàm | Đọc từ |
|---|---|
| `providers.gradleProperty("x")` | Project property: `-P`, `gradle.properties`, `ORG_GRADLE_PROJECT_x` |
| `providers.systemProperty("x")` | `-Dx=...` |
| `providers.environmentVariable("X")` | Biến môi trường |

Lý do nên dùng `providers`: chúng là **lazy**. Giá trị chỉ được đọc khi task gọi `.get()` trong `doLast`, nên đổi giá trị không làm hỏng configuration cache. Thử nghiệm với configuration cache bật, kết quả thật:

| Cách đọc `DB_PASSWORD` | Đổi giá trị giữa hai lần chạy |
|---|---|
| `providers.environmentVariable(...)`, gọi `.get()` trong `doLast` | `Configuration cache entry reused.`, in giá trị mới |
| `.get()` ngay khi cấu hình, hoặc `System.getenv()` | `configuration cache cannot be reused because environment variable 'DB_PASSWORD' has changed.` |

Gradle 9 phát hiện được cả `System.getenv()` lúc cấu hình, nên kết quả vẫn đúng, chỉ là phải cấu hình lại. Cách lazy vừa đúng vừa nhanh.

---

## 3.6 Extra property

**Extra property** là biến tự đặt, gắn vào một đối tượng như project để dùng ở chỗ khác:

```kotlin
extra["buildBy"] = "team-a"

tasks.register("info") {
    val g = project.group
    val v = project.version
    val by = project.extra["buildBy"]
    doLast { println("group=$g version=$v by=$by") }
}
```

Kết quả thật: `group=com.backend version=1.0.0 by=team-a`.

Extra property là cách cũ, phổ biến trong Groovy DSL với `ext.springVersion = '...'`. Với Kotlin DSL, cách tốt hơn:

| Nhu cầu | Cách nên dùng |
|---|---|
| Phiên bản thư viện dùng chung | Version catalog, phần 03 |
| Giá trị dùng trong một file | `val` bình thường của Kotlin |
| Giá trị truyền từ ngoài vào | Project property |
| Logic dùng chung giữa các project | Convention plugin, phần 05 |

---

## 3.7 Câu hỏi ôn tập

1. `group`, `version` tương ứng với gì của Maven? Mặc định là gì?
2. Project property là gì? Đọc bằng `by project` khi thiếu thì sao?
3. Kể sáu cách truyền giá trị vào build.
4. Thứ tự ưu tiên giữa `-P`, `ORG_GRADLE_PROJECT_`, `~/.gradle/gradle.properties`, `gradle.properties` của dự án?
5. Vì sao đọc biến `APP_HOME` lại ra đường dẫn cài Gradle?
6. `providers.gradleProperty`, `systemProperty`, `environmentVariable` khác nhau thế nào? Đọc lazy trong `doLast` có lợi gì với configuration cache?
7. Extra property là gì? Với Kotlin DSL nên thay bằng gì?
