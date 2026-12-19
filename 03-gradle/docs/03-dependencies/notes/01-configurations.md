# 1. Configuration

## Mục lục

1. [Configuration là gì](#11-configuration-là-gì)
2. [Các configuration hay dùng](#12-các-configuration-hay-dùng)
3. [Configuration và classpath](#13-configuration-và-classpath)
4. [api và implementation](#14-api-và-implementation)
5. [compileOnly, runtimeOnly, annotationProcessor](#15-compileonly-runtimeonly-annotationprocessor)
6. [So với scope của Maven](#16-so-với-scope-của-maven)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Configuration là gì

Trong Gradle, mỗi phụ thuộc được khai báo vào một **configuration**: một nhóm phụ thuộc có tên, dùng cho một mục đích.

```kotlin
dependencies {
    implementation("com.google.guava:guava:33.7.2-jre")
    testImplementation("org.junit.jupiter:junit-jupiter:6.0.1")
}
```

`implementation`, `testImplementation` là tên configuration, do plugin `java` tạo ra. Thiếu plugin thì không có các hàm này, nhớ lỗi `Unresolved reference` ở phần 01.

Configuration tương đương **scope** của Maven nhưng chi tiết hơn: tách riêng "cần lúc biên dịch" và "cần lúc chạy".

---

## 1.2 Các configuration hay dùng

| Configuration | Biên dịch `main` | Chạy `main` | Lộ ra cho người dùng thư viện | Dùng cho |
|---|---|---|---|---|
| `implementation` | Có | Có | Không | Phần lớn phụ thuộc |
| `api` | Có | Có | **Có** | Kiểu xuất hiện trong API công khai, cần plugin `java-library` |
| `compileOnly` | Có | Không | Không | Lombok, API do server cung cấp |
| `runtimeOnly` | Không | Có | Không | JDBC driver, cài đặt của logging |
| `annotationProcessor` | Chạy processor | Không | Không | Lombok, MapStruct |
| `testImplementation` | Biên dịch test | Chạy test | Không | JUnit, AssertJ, Mockito |
| `testRuntimeOnly` | Không | Chạy test | Không | `junit-platform-launcher` |

Quy tắc chọn: mặc định dùng `implementation`. Chỉ đổi khi có lý do cụ thể ở bảng trên.

---

## 1.3 Configuration và classpath

Các configuration khai báo ở trên không tự dùng được. Gradle **gom** chúng thành các classpath:

```text
compileClasspath     = compileOnly + implementation + api
runtimeClasspath     = runtimeOnly + implementation + api
testCompileClasspath = compileClasspath của main + testImplementation + testCompileOnly
testRuntimeClasspath = runtimeClasspath của main + testImplementation + testRuntimeOnly
```

Đây là các configuration nên xem khi kiểm tra cây phụ thuộc:

```text
gradle dependencies --configuration compileClasspath
gradle dependencies --configuration runtimeClasspath
```

Không truyền `--configuration` thì Gradle in mọi configuration, rất dài.

---

## 1.4 api và implementation

Thử nghiệm với hai project: `lib` dùng plugin `java-library`, `app` phụ thuộc `lib`.

```kotlin
// lib/build.gradle.kts
plugins { `java-library` }
dependencies {
    api(libs.guava)
    implementation(libs.commons.lang3)
}

// app/build.gradle.kts
dependencies { implementation(project(":lib")) }
```

Kết quả thật, cây `compileClasspath` của `app`:

```text
\--- project ':lib'
     \--- com.google.guava:guava:33.7.2-jre
          +--- com.google.guava:failureaccess:1.0.3
          ...
```

`commons-lang3` **không** có trong classpath biên dịch của `app`. Dùng `StringUtils` trong `app`, kết quả thật:

```text
App.java:2: error: package org.apache.commons.lang3 does not exist
```

Nhưng `commons-lang3` vẫn có trong `runtimeClasspath` của `app`, vì `lib` cần nó khi chạy.

| | `api` | `implementation` |
|---|---|---|
| Người dùng thư viện biên dịch được với nó | Có | Không |
| Có lúc chạy | Có | Có |
| Đổi phiên bản thì người dùng phải biên dịch lại | Có | Không |

Lợi ích của `implementation`: phụ thuộc nội bộ không rò rỉ ra ngoài, người dùng không vô tình dùng, đổi phiên bản không làm build lại các project khác. Maven không có phân biệt này, scope `compile` luôn lộ ra.

Dùng `api` khi kiểu của thư viện đó xuất hiện trong **chữ ký public** của bạn. Ví dụ `Lib.names()` trả về `ImmutableList` của Guava, nên Guava phải là `api`.

`api` chỉ có với plugin `java-library`. Dùng với plugin `java`, kết quả thật:

```text
e: .../lib/build.gradle.kts:3:5: Unresolved reference 'api'.
```

---

## 1.5 compileOnly, runtimeOnly, annotationProcessor

```kotlin
dependencies {
    compileOnly("org.projectlombok:lombok:1.18.38")
    annotationProcessor("org.projectlombok:lombok:1.18.38")
    runtimeOnly("com.h2database:h2:2.3.232")
}
```

Kết quả thật:

| Classpath | Có `lombok` | Có `h2` |
|---|---|---|
| `compileClasspath` | Có | Không |
| `runtimeClasspath` | Không | Có |

- Lombok chỉ cần lúc biên dịch để sinh getter, setter. Chương trình chạy không cần nó.
- Driver H2 được nạp qua JDBC bằng chuỗi kết nối, code không `import` lớp của H2. Đặt `runtimeOnly` để không ai vô tình dùng lớp nội bộ của driver.

Annotation processor phải khai báo **riêng** ở `annotationProcessor`. Chỉ có `compileOnly` thì Lombok không chạy, constructor và getter không được sinh. Kết quả thật với class có `@lombok.Value`:

```text
Lib.java:3: error: constructor Lib in class Lib cannot be applied to given types;
```

Maven tự tìm processor trên classpath, Gradle thì không.

Với test cũng có `testCompileOnly`, `testAnnotationProcessor`.

---

## 1.6 So với scope của Maven

| Maven | Gradle |
|---|---|
| `compile` | `implementation`, hoặc `api` cho thư viện |
| `provided` | `compileOnly` |
| `runtime` | `runtimeOnly` |
| `test` | `testImplementation` |
| `optional` | Không có tương đương trực tiếp, thường dùng `compileOnly` |
| `import` trong `dependencyManagement` | `platform(...)`, ghi chú 4 |

Khi Gradle đọc POM của thư viện trên Maven Central, scope được đổi tương ứng. Thử nghiệm với thư viện `demo.lib:mid` có phụ thuộc đủ loại scope, kết quả thật:

| Phụ thuộc của `mid` | Scope trong POM | Có trong `compileClasspath` | Có trong `runtimeClasspath` |
|---|---|---|---|
| `log` | `compile` | Có | Có |
| `rt` | `runtime` | Không | Có |
| `prov` | `provided` | Không | Không |
| `tst` | `test` | Không | Không |
| `opt` | `optional` | Không | Không |

---

## 1.7 Câu hỏi ôn tập

1. Configuration là gì? Tương đương với gì của Maven?
2. Kể bảy configuration hay dùng và mục đích.
3. `compileClasspath` và `runtimeClasspath` được gom từ những configuration nào?
4. `api` và `implementation` khác nhau thế nào? Chứng minh bằng thử nghiệm.
5. Khi nào phải dùng `api`? Cần plugin nào?
6. Vì sao Lombok cần cả `compileOnly` và `annotationProcessor`?
7. Vì sao JDBC driver nên là `runtimeOnly`?
8. Scope `provided`, `runtime`, `test`, `optional` trong POM của thư viện được Gradle xử lý thế nào?
