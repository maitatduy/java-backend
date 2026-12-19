# 2. Toolchain và biên dịch

## Mục lục

1. [Vấn đề phiên bản JDK](#21-vấn-đề-phiên-bản-jdk)
2. [Khai báo toolchain](#22-khai-báo-toolchain)
3. [Gradle tìm JDK ở đâu](#23-gradle-tìm-jdk-ở-đâu)
4. [Tự tải JDK](#24-tự-tải-jdk)
5. [Tùy chọn trình biên dịch](#25-tùy-chọn-trình-biên-dịch)
6. [Câu hỏi ôn tập](#26-câu-hỏi-ôn-tập)

---

## 2.1 Vấn đề phiên bản JDK

Có hai JDK khác nhau trong một lần build:

| JDK | Dùng để | Quyết định bởi |
|---|---|---|
| JDK chạy Gradle | Chạy daemon, build script | `JAVA_HOME`, phải từ 17 trở lên với Gradle 9 |
| JDK biên dịch dự án | `javac`, chạy test, `run` | **Toolchain** |

Không có toolchain, dự án được biên dịch bằng JDK đang chạy Gradle. Máy có JDK 21 và máy có JDK 17 sẽ cho kết quả khác nhau. Maven gặp cùng vấn đề, phải đặt `maven.compiler.release` và nhắc mọi người cài đúng JDK.

---

## 2.2 Khai báo toolchain

```kotlin
java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(17)
    }
}
```

Từ đây `compileJava`, `test`, `run`, `javadoc` đều dùng JDK 17, bất kể `JAVA_HOME` là gì.

Kiểm tra JDK chạy chương trình:

```java
System.out.println("java " + System.getProperty("java.version"));
```

Kết quả thật với toolchain 17: `java 17.0.20.1`.

Có thể chọn thêm hãng:

```kotlin
java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
        vendor = JvmVendorSpec.ADOPTIUM
    }
}
```

---

## 2.3 Gradle tìm JDK ở đâu

```text
gradle javaToolchains
```

Kết quả thật, trích:

```text
 + Options
     | Auto-detection:     Enabled
     | Auto-download:      Enabled

 + Eclipse Temurin JDK 17 (17.0.20.1+1)
     | Location:           C:\Program Files\Eclipse Adoptium\jdk-17.0.20.101-hotspot
     | Language Version:   17
     | Vendor:             Eclipse Temurin
     | Is JDK:             true
     | Detected by:        Current JVM
```

Gradle tự dò JDK ở các vị trí cài đặt phổ biến, biến môi trường, SDKMAN, thư mục JDK của IntelliJ, và `~/.gradle/jdks`.

Yêu cầu toolchain 21 trên máy chỉ có JDK 17, kết quả thật:

```text
> Cannot find a Java installation on your machine (Windows 10 10.0 amd64) matching:
  {languageVersion=21, vendor=any vendor, implementation=vendor-specific, nativeImageCapable=false}.
  Toolchain download repositories have not been configured.
```

---

## 2.4 Tự tải JDK

Thông báo trên gợi ý cấu hình **toolchain download repository**. Cách phổ biến là plugin Foojay trong `settings.gradle.kts`, `gradle init` đã thêm sẵn:

```kotlin
plugins {
    id("org.gradle.toolchains.foojay-resolver-convention") version "1.0.0"
}
```

Có plugin này, khi không tìm thấy JDK phù hợp, Gradle tự tải về `~/.gradle/jdks` rồi dùng. Người mới clone dự án chỉ cần một JDK bất kỳ từ 17 trở lên để chạy Gradle, JDK đúng cho dự án sẽ tự có.

Trên CI hoặc máy không có mạng ra ngoài, nên cài sẵn JDK và tắt tự tải trong `gradle.properties`:

```properties
org.gradle.java.installations.auto-download=false
```

---

## 2.5 Tùy chọn trình biên dịch

```kotlin
tasks.withType<JavaCompile>().configureEach {
    options.encoding = "UTF-8"
    options.compilerArgs.addAll(listOf("-parameters", "-Xlint:unchecked"))
}
```

| Tùy chọn | Tác dụng |
|---|---|
| `options.encoding` | Mã hóa file nguồn, nên đặt `UTF-8` khi có chú thích tiếng Việt |
| `-parameters` | Giữ tên tham số method, Spring cần cho `@PathVariable` không ghi tên |
| `-Xlint:...` | Bật cảnh báo |
| `-Werror` | Biến cảnh báo thành lỗi |
| `options.release` | Biên dịch cho phiên bản cũ hơn, như `--release` của `javac` |

Khi có toolchain, Gradle tự đặt phiên bản đích theo `languageVersion`. Chỉ đặt `options.release` khi cần chạy được trên JVM cũ hơn JDK biên dịch.

---

## 2.6 Câu hỏi ôn tập

1. Hai JDK trong một lần build Gradle là gì? Mỗi cái do đâu quyết định?
2. Khai báo toolchain thế nào? Ảnh hưởng đến những task nào?
3. `gradle javaToolchains` cho biết gì?
4. Yêu cầu JDK không có trên máy thì sao? Làm sao để Gradle tự tải?
5. Khi nào nên tắt tự tải JDK?
6. Kể các tùy chọn trình biên dịch hay dùng. `-parameters` cần cho việc gì?
