# 2. Phụ thuộc giữa các project

## Mục lục

1. [Khai báo phụ thuộc project](#21-khai-báo-phụ-thuộc-project)
2. [api và implementation giữa các project](#22-api-và-implementation-giữa-các-project)
3. [Thứ tự build](#23-thứ-tự-build)
4. [Phụ thuộc vòng](#24-phụ-thuộc-vòng)
5. [Gõ sai tên project](#25-gõ-sai-tên-project)
6. [Câu hỏi ôn tập](#26-câu-hỏi-ôn-tập)

---

## 2.1 Khai báo phụ thuộc project

```kotlin
// shop-api/build.gradle.kts
plugins {
    id("shop.java-conventions")
    application
}

dependencies {
    implementation(project(":shop-common"))
}

application {
    mainClass = "shop.api.Main"
}
```

```java
// shop-api/src/main/java/shop/api/Main.java
import shop.common.Money;

public class Main {
    public static void main(String[] args) {
        System.out.println(Money.fmt(1000));
    }
}
```

Kết quả thật của `gradle :shop-api:run`: `1000 VND`.

Khác Maven: không cần `mvn install` project `shop-common` vào `~/.m2` trước. Gradle dùng thẳng kết quả biên dịch của `shop-common` trong cùng build.

---

## 2.2 api và implementation giữa các project

Quy tắc ở phần 03 áp dụng nguyên vẹn:

```kotlin
// shop-common/build.gradle.kts
plugins {
    id("shop.java-conventions")
    `java-library`
}

dependencies {
    api(libs.guava)                    // shop-api thấy được
    implementation(libs.commons.lang3) // shop-api không thấy
}
```

| Khai báo trong `shop-common` | `shop-api` biên dịch với nó | `shop-api` chạy với nó |
|---|---|---|
| `api` | Có | Có |
| `implementation` | Không | Có |

Project dùng làm thư viện cho project khác nên áp dụng `java-library` để có `api`.

---

## 2.3 Thứ tự build

Gradle sắp thứ tự theo phụ thuộc. Kết quả thật của `gradle build`, trích:

```text
> Task :shop-common:compileJava
> Task :shop-common:jar
> Task :shop-common:build
> Task :shop-api:compileJava
> Task :shop-api:jar
> Task :shop-api:test
> Task :shop-api:build
```

`shop-common` biên dịch trước vì `shop-api` cần nó. Với `org.gradle.parallel=true`, các task không phụ thuộc nhau của các project khác nhau chạy song song.

Đổi code trong `shop-api` mà không đổi `shop-common`: các task của `shop-common` là `UP-TO-DATE`.

Gradle chỉ biên dịch lại project dùng thư viện khi **ABI** của thư viện đổi, tức các class, method, field public. Thử nghiệm, kết quả thật:

| Thay đổi trong `Money.java` | `shop-common:compileJava` | `shop-api:compileJava` |
|---|---|---|
| Sửa thân method `fmt` | Chạy | `UP-TO-DATE` |
| Thêm method public `fmt2` | Chạy | Chạy |

Đây là lợi thế lớn so với Maven với dự án nhiều module.

---

## 2.4 Phụ thuộc vòng

Thêm `implementation(project(":shop-api"))` vào `shop-common`, kết quả thật:

```text
Circular dependency between the following tasks:
:shop-api:classes
\--- :shop-api:compileJava
     \--- :shop-common:compileJava
...
```

Hai project phụ thuộc lẫn nhau thì không có thứ tự biên dịch hợp lệ. Cách sửa:

- Tách phần dùng chung ra một project thứ ba mà cả hai cùng phụ thuộc.
- Đảo phụ thuộc bằng interface: `common` khai báo interface, `api` cài đặt.

Phụ thuộc vòng thường là dấu hiệu ranh giới giữa các project sai.

---

## 2.5 Gõ sai tên project

```kotlin
implementation(project(":shop-commons"))
```

Kết quả thật:

```text
* What went wrong:
Project with path ':shop-commons' could not be found.
```

Đường dẫn trong `project(...)` phải khớp tên trong `include`, có dấu hai chấm ở đầu.

---

## 2.6 Câu hỏi ôn tập

1. Khai báo `shop-api` phụ thuộc `shop-common` thế nào? Có cần `install` như Maven không?
2. `api` và `implementation` trong project thư viện ảnh hưởng đến project dùng nó thế nào?
3. Gradle sắp thứ tự build các project dựa trên gì? Khi nào chạy song song?
4. ABI là gì? Vì sao đổi phần nội bộ của `shop-common` có thể không làm `shop-api` biên dịch lại?
5. Phụ thuộc vòng báo lỗi gì? Hai cách sửa?
6. Gõ sai tên project báo lỗi gì?
