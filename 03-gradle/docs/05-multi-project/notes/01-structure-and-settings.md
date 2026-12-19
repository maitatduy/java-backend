# 1. Cấu trúc và settings

## Mục lục

1. [Vì sao chia nhiều project](#11-vì-sao-chia-nhiều-project)
2. [Cấu trúc thư mục](#12-cấu-trúc-thư-mục)
3. [include và đường dẫn project](#13-include-và-đường-dẫn-project)
4. [Xem các project](#14-xem-các-project)
5. [Repository dùng chung](#15-repository-dùng-chung)
6. [So với multi-module của Maven](#16-so-với-multi-module-của-maven)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Vì sao chia nhiều project

Một ứng dụng lớn để trong một project sẽ gặp:

- Mọi class nhìn thấy nhau, ranh giới giữa các tầng dễ bị phá.
- Sửa một dòng là biên dịch lại cả dự án.
- Không tái sử dụng được phần chung cho ứng dụng khác.

Chia thành nhiều **project** trong cùng một **build**:

| Project | Chứa | Phụ thuộc |
|---|---|---|
| `shop-common` | Tiện ích, kiểu dữ liệu dùng chung | Không |
| `shop-api` | Ứng dụng, controller | `shop-common` |

Gradle chỉ biên dịch lại project bị đổi và các project phụ thuộc vào nó.

---

## 1.2 Cấu trúc thư mục

```text
shop/
├── settings.gradle.kts         khai báo các project
├── gradle.properties
├── gradle/libs.versions.toml   version catalog dùng chung
├── build-logic/                convention plugin, ghi chú 3
├── shop-common/
│   ├── build.gradle.kts
│   └── src/main/java/
└── shop-api/
    ├── build.gradle.kts
    └── src/main/java/
```

Thư mục gốc **không cần** `build.gradle.kts`. Gradle khuyên để trống thư mục gốc, cấu hình dùng chung đặt trong convention plugin.

Wrapper, `settings.gradle.kts`, `gradle.properties` chỉ có **một** bộ ở thư mục gốc, dùng cho cả build.

---

## 1.3 include và đường dẫn project

```kotlin
// settings.gradle.kts
rootProject.name = "shop"
include("shop-common", "shop-api")
```

Mỗi project có **đường dẫn** bắt đầu bằng dấu hai chấm:

| Đường dẫn | Thư mục |
|---|---|
| `:` | Thư mục gốc |
| `:shop-common` | `shop-common/` |
| `:services:order` | `services/order/`, khi `include("services:order")` |

Dấu hai chấm trong đường dẫn tương ứng dấu `/` của thư mục. Với `include("services:order")`, project `:services` cũng tự được tạo.

Thư mục không theo quy ước thì chỉ định riêng:

```kotlin
include("legacy")
project(":legacy").projectDir = file("old-code/legacy-module")
```

Thư mục có `build.gradle.kts` mà không được `include` thì Gradle **bỏ qua**, không báo lỗi. Thử nghiệm: tạo `orphan/build.gradle.kts`, kết quả thật `gradle projects` vẫn chỉ có `:shop-api` và `:shop-common`.

Kết quả thật với `include("shop-common", "shop-api", "services:order")`:

```text
Root project 'shop'
+--- Project ':services'
|    --- Project ':services:order'
+--- Project ':shop-api'
--- Project ':shop-common'
```

---

## 1.4 Xem các project

```text
gradle projects
```

Kết quả thật:

```text
Root project 'shop'
+--- Project ':shop-api'
\--- Project ':shop-common'

Project locations:

project ':shop-api' - \shop-api
project ':shop-common' - \shop-common

Included builds:

\--- Included build ':build-logic'
```

`Included build` là build độc lập được nhúng vào, dùng cho convention plugin ở ghi chú 3.

---

## 1.5 Repository dùng chung

Thay vì mỗi project tự khai báo `repositories`, khai báo một lần trong `settings.gradle.kts`:

```kotlin
dependencyResolutionManagement {
    repositoriesMode = RepositoriesMode.FAIL_ON_PROJECT_REPOS
    repositories {
        mavenCentral()
    }
}
```

| `repositoriesMode` | Hành vi khi project tự khai báo repository |
|---|---|
| `PREFER_PROJECT` | Dùng của project, bỏ của settings |
| `PREFER_SETTINGS` | Dùng của settings, bỏ của project kèm cảnh báo |
| `FAIL_ON_PROJECT_REPOS` | Build lỗi |

Với `FAIL_ON_PROJECT_REPOS`, thêm `repositories { mavenCentral() }` vào `shop-common`, kết quả thật:

```text
* What went wrong:
Build was configured to prefer settings repositories over project repositories
but repository 'MavenRepo' was added by build file 'shop-common\build.gradle.kts'
```

Nên dùng `FAIL_ON_PROJECT_REPOS`: mọi repository nằm một chỗ, dễ kiểm soát nguồn thư viện.

---

## 1.6 So với multi-module của Maven

| | Maven | Gradle |
|---|---|---|
| Khai báo module | `<modules>` trong POM cha | `include` trong `settings.gradle.kts` |
| Cấu hình dùng chung | Kế thừa từ POM cha | Convention plugin |
| Phiên bản dùng chung | `dependencyManagement` của cha | Version catalog, platform |
| Thư mục gốc | Bắt buộc có POM kiểu `pom` | Không cần `build.gradle.kts` |
| Thứ tự build | Reactor sắp theo phụ thuộc | Đồ thị task, có thể song song từng task |

Điểm khác cốt lõi: Maven dùng **kế thừa**, một module chỉ có một cha. Gradle dùng **ghép**, một project áp dụng bao nhiêu convention plugin cũng được.

---

## 1.7 Câu hỏi ôn tập

1. Chia dự án thành nhiều project được lợi gì?
2. Đường dẫn `:services:order` tương ứng thư mục nào?
3. Thư mục có `build.gradle.kts` mà không được `include` thì sao?
4. `gradle projects` cho biết những gì?
5. Khai báo repository dùng chung ở đâu? Ba giá trị của `repositoriesMode` khác nhau thế nào?
6. Kế thừa của Maven và ghép của Gradle khác nhau thế nào?
