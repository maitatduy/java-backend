# 1. Plugin java và source set

## Mục lục

1. [Ba plugin cho Java](#11-ba-plugin-cho-java)
2. [Task do plugin java tạo](#12-task-do-plugin-java-tạo)
3. [Source set](#13-source-set)
4. [Thư mục quy ước](#14-thư-mục-quy-ước)
5. [Thêm thư mục mã nguồn](#15-thêm-thư-mục-mã-nguồn)
6. [Plugin application](#16-plugin-application)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Ba plugin cho Java

| Plugin | Dùng cho | Thêm gì so với `java` |
|---|---|---|
| `java` | Mọi dự án Java | Biên dịch, test, jar |
| `java-library` | Thư viện cho project khác dùng | Configuration `api`, `compileOnlyApi` |
| `application` | Ứng dụng có `main` | Task `run`, `startScripts`, gói `distZip`, `distTar` |

`java-library` và `application` đều tự áp dụng `java`. Ứng dụng Spring Boot dùng `java` kèm plugin của Spring Boot, ghi chú 4.

```kotlin
plugins {
    application
}

application {
    mainClass = "demo.App"
}
```

---

## 1.2 Task do plugin java tạo

| Task | Việc | Giống Maven |
|---|---|---|
| `compileJava` | Biên dịch `src/main/java` | `compiler:compile` |
| `processResources` | Sao chép `src/main/resources` | `resources:resources` |
| `classes` | Vòng đời: `compileJava` và `processResources` | |
| `compileTestJava`, `processTestResources`, `testClasses` | Tương tự cho test | `compiler:testCompile` |
| `test` | Chạy test | `surefire:test` |
| `jar` | Đóng gói `build/libs/*.jar` | `jar:jar` |
| `javadoc` | Sinh tài liệu | `javadoc:javadoc` |
| `assemble`, `check`, `build` | Vòng đời | `package`, `verify` |
| `clean` | Xóa `build` | `clean` |

Kết quả thật của `gradle build` trên dự án có test tích hợp, trích:

```text
> Task :compileTestJava
> Task :processTestResources NO-SOURCE
> Task :testClasses
> Task :test
> Task :compileIntegrationTestJava
> Task :integrationTestClasses
> Task :integrationTest
> Task :build
```

---

## 1.3 Source set

**Source set** là một nhóm mã nguồn được biên dịch và dùng cùng nhau: mã nguồn Java, resource, classpath biên dịch, classpath chạy.

Plugin `java` tạo hai source set:

| Source set | Thư mục | Task biên dịch | Configuration |
|---|---|---|---|
| `main` | `src/main/java`, `src/main/resources` | `compileJava` | `implementation`, `runtimeOnly` |
| `test` | `src/test/java`, `src/test/resources` | `compileTestJava` | `testImplementation`, `testRuntimeOnly` |

Mỗi source set mới tự có task và configuration theo tên. Source set `integrationTest` có `compileIntegrationTestJava`, `integrationTestImplementation`. Cách tạo source set test tích hợp ở ghi chú 3.

Kết quả biên dịch nằm ở `build/classes/java/<tên source set>`. Kết quả thật:

```text
build/classes/java
├── integrationTest
├── main
└── test
```

---

## 1.4 Thư mục quy ước

```text
my-app/
├── settings.gradle.kts
├── build.gradle.kts
├── src/
│   ├── main/
│   │   ├── java/          mã nguồn
│   │   └── resources/     application.properties, file tĩnh
│   └── test/
│       ├── java/          test
│       └── resources/     dữ liệu test
└── build/                 kết quả, không commit
    ├── classes/java/main/
    ├── libs/
    ├── reports/tests/test/
    └── test-results/test/
```

Giống hệt Maven trừ thư mục kết quả `build` thay cho `target`. Nhờ vậy chuyển dự án giữa hai công cụ không phải dời file.

---

## 1.5 Thêm thư mục mã nguồn

Ví dụ mã nguồn sinh tự động nằm ở `src/generated/java`:

```kotlin
sourceSets {
    main {
        java.srcDir("src/generated/java")
    }
}
```

Kết quả thật: class trong `src/main/java` gọi được class `Gen` ở thư mục mới, `gradle run` in `java 17.0.20.1 gen`.

`srcDir` **thêm** thư mục, giữ `src/main/java`. Dùng `setSrcDirs(listOf(...))` để **thay** toàn bộ, ít khi cần.

Mã nguồn sinh bởi task, ví dụ từ OpenAPI, nên nối bằng output của task để Gradle tự chạy task sinh mã trước khi biên dịch:

```kotlin
sourceSets {
    main {
        java.srcDir(tasks.named("generateApi"))
    }
}
```

---

## 1.6 Plugin application

```kotlin
plugins { application }
application {
    mainClass = "demo.App"
    applicationDefaultJvmArgs = listOf("-Xmx256m")
}
```

| Task | Việc |
|---|---|
| `run` | Biên dịch rồi chạy `mainClass` |
| `startScripts` | Sinh script `bin/<tên>` và `bin/<tên>.bat` |
| `distZip`, `distTar` | Gói phân phối: script và mọi jar cần thiết |
| `installDist` | Giải nén gói vào `build/install` |

Truyền tham số cho chương trình: `gradle run --args="a b c"`.

Kết quả thật, nội dung `build/distributions/j1.zip`:

```text
j1/lib/j1.jar
j1/bin/j1
j1/bin/j1.bat
```

Dự án có thư viện thì `lib` chứa cả các jar thư viện. Người dùng giải nén và chạy `bin/j1` mà không cần Gradle.

---

## 1.7 Câu hỏi ôn tập

1. `java`, `java-library`, `application` khác nhau thế nào?
2. Kể các task do plugin `java` tạo và tương đương bên Maven.
3. Source set là gì? Mỗi source set mới có thêm task và configuration nào?
4. Thư mục quy ước của Gradle khác Maven ở điểm nào?
5. Thêm thư mục mã nguồn sinh tự động thế nào? Vì sao nên nối bằng output của task?
6. Plugin `application` tạo những task gì? Truyền tham số cho `run` thế nào?
